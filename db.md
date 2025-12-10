# **Schema Design para a telemetria dos coletores das hortas — Comparativo entre Apache IoTDB & TimescaleDB**

Neste documento vamos discutir o design de schemas possíveis para persistir os dados de telemetria das hortas. De modo geral, nosso caso de uso se enquadra no uso de bancos de dados de série temporal (bancos optimizados para análise com base no tempo), dessa forma, os bancos pesquisados para a escrita desse relatório foram apenas aqueles que se enquadram nessa categoria.

Após pesquisa inicial, Apache IoTDB e TimescaleDB se mostram como opções ótimas. Dada a popularidade e a performance de ambos (comparativos: [Artigo acadêmico](https://sxsong.github.io/doc/23sigmod-iotdb.pdf), [benchANT](https://benchant.com/blog/apache-iotdb-performance) e [Apache IoTDB](https://iotdb.apache.org/UserGuide/V0.13.x/Reference/TSDB-Comparison.html)). O Apache IoTDB é open source com licença Apache já o TimescaleDB, por mais que seja disponibilizado gratuitamente e tenha código fonte aberto no GitHub, tem licença própria e é desenvolvido por uma equipe que monetiza serviços de nuvem associados ao plugin, o que de forma geral deve elevar a atenção da equipe de desenvolvimento sobre a longevidade do suporte e possíveis mudanças de licença.

Como destaque positivo o Apache IoTDB se mostra especialmente capaz com recursos limitados, o que implica em custos muito mais baixos de deploy sem perda de performance. Já o TimescaleDB se destaca positivamente sendo muito mais amigável para o desenvolvedor pois é baseado no PostgreSQL oferecendo assim todo o suporte SQL habitual, outra vantagem é que é um banco relacional comum ao mesmo tempo que é um TSDB (Time Series Database) simplificando, assim, a arquitetura.

Como destaque negativo o Apache IoTDB é especializado como TSDB, logo para a organização de metadata e outras informações seria necessário ter um segundo banco relacional comum, o que não seria problema para o TimescaleDB. Já o TimescaleDB se destaca negativamente por consumir muito mais recursos se comparado com o Apache IoTDB, por mais que o PostgreSQL embutido gere vantagens isso acaba fazendo com que seu consumo seja muito mais elevado encarecendo o projeto.

Agora vamos passar para uma documentação geral sobre como ambos funcionam. Nas tabelas de exemplo à seguir levaremos em consideração o seguinte json de telemetria, qualquer alteração leva à diferenças na criação das colunas dos schemas, mas nada demais, a base será praticamente a mesma:

```json
{
  "timestamp": 1764985596697,
  "air_temperature": 25.1,
  "air_humidity": 58.0,
  "soil_humidity": 2275,
  "soil_humidity_percentage": 43,
  "is_raining": 0,
  "rain_value": 3480,
  "pressure": 1013.8,
  "level": 67,
  "distance": 14.2,
  "irrigation_state": 0
}
```

---

## **1. Apache IoTDB Schema**

Apache IoTDB organiza dados usando **paths** ao invés de tabelas.
Logo é necessário organizar um esquema de pathing. Para nosso caso faz sentido o seguinte:

```
root.<namespace>.<regiao>.<device_id>
```

Usar um diferenciador de região pode ser útil no futuro para, por exemplo, fazer as análises de acordo com territórios específicos ou fazer queries de contagem de quantos coletores temos no estado de São Paulo ou no Paraná etc. 

### **1.1 Storage Group**

No Apache IoTDB os dados são seccionados em **storage groups** para nosso caso não precisamos de algo muito complexo, basta um único grupo. Criar mais de um gera metadata que pesa a performance do banco.

```sql
SET STORAGE GROUP TO root.horta;
```

### **1.2 Aligned Timeseries para cada coletor**

A abstração padrão do Apache IoTDB para uma "tabela" das telemetrias de um coletor é o uso das "aligned timeseries" com elas conseguimos guardar todos os valores de uma telemetria em uma única linha:

**Exemplo para coletor `abcde`:**

```sql
CREATE ALIGNED TIMESERIES root.horta.sao_paulo.abcde (
    air_temperature FLOAT,
    air_humidity FLOAT,
    soil_humidity INT32,
    soil_humidity_percentage INT32,
    is_raining BOOLEAN,
    rain_value INT32,
    pressure FLOAT,
    level INT32,
    distance FLOAT,
    irrigation_state INT32
);
```

### **1.3 Exemplo insert**

```sql
INSERT INTO root.horta.sao_paulo.abcde (
    timestamp,
    air_temperature,
    air_humidity,
    soil_humidity,
    soil_humidity_percentage,
    is_raining,
    rain_value,
    pressure,
    level,
    distance,
    irrigation_state
) VALUES (
    1764985596697,
    25.1,
    58,
    2275,
    43,
    false,
    3480,
    1013.8,
    67,
    14.2,
    0
);
```

---

## **2. TimescaleDB Schema**

TimescaleDB opera com o PostgreSQL o seu esquema é baseado em tabelas, na prática é quase idêntico a usar um banco relacional comum.
Abaixo descrevemos o uso sugerido de hypertables para a horta:

* Uma **hypertable** geral para guardar todas as telemetrias.
* Cada row é uma leitura de algum coletor.
* Usar `collector_id` como FK (foreign key) para agrupar telemetrias depois.

---

### **2.1 Criação da tabela de telemetria**

```sql
CREATE TABLE telemetry (
    collector_id           INTEGER NOT NULL REFERENCES collectors(id),
    ts                     TIMESTAMPTZ NOT NULL,
    air_temperature        DOUBLE PRECISION,
    air_humidity           DOUBLE PRECISION,
    soil_humidity          INTEGER,
    soil_humidity_pct      INTEGER,
    is_raining             BOOLEAN,
    rain_value             INTEGER,
    pressure               DOUBLE PRECISION,
    level                  INTEGER,
    distance               DOUBLE PRECISION,
    irrigation_state       INTEGER
);
```

- Opcional: é possível usar BIGINT representando epoch direto ao invés do TIMESTAMP pra melhorar performance:

```sql
ts BIGINT
```

---

### **2.2 Converter para uma hypertable e criar indexação**

```sql
SELECT create_hypertable(
    'telemetry',
    'ts',
    chunk_time_interval => INTERVAL '1 week'
);
```
É possível adaptar o `chunk_time_interval` dependendo do time frame mais comum pro nosso caso de uso.

Indexação:

```sql
CREATE INDEX ON telemetry (collector_id, ts DESC);
```

---

### **2.3 Exemplo insert**

```sql
INSERT INTO telemetry (
    collector_id,
    ts,
    air_temperature,
    air_humidity,
    soil_humidity,
    soil_humidity_pct,
    is_raining,
    rain_value,
    pressure,
    level,
    distance,
    irrigation_state
) VALUES (
    1,
    to_timestamp(1764985596697 / 1000.0),
    25.1,
    58,
    2275,
    43,
    false,
    3480,
    1013.8,
    67,
    14.2,
    0
);
```

---

## **3. Comparativo**

| Feature           | Apache IoTDB           | TimescaleDB                               |
| ----------------- | ---------------------- | ----------------------------------------- |
| Modelo de Dados        | Hierarquico      | Tabelas relacionais                          |
| Best schema       | "aligned timeseries"     | "hypertable"                                |
| Identificação de coletores   | Path component         | `collector_id` column                        |
| Tipagem de timestamp    | INT64 epoch            | TIMESTAMPTZ or BIGINT                     |
| Tempo de ingestão      | Muito Alto              | Alto                                      |
| Flexibilidade para consultas | Boa para séries temporais | SQL completo + joins, aggregates etc.                          |

---

## **4. Vantagens**

* **Apache IoTDB**:

  * escritas extremamente rápidas.
  * baixo consumo de recursos.
  * banco especializado.

* **TimescaleDB**:

  * operações SQL complexas por ter o poer do PostgreSQL por trás.
  * relacional + time-series em um único DB.
  * uso mais fácil por ser baseado no PostgreSQL que é bem popular.

## **5. Desvantagens**

* **Apache IoTDB**:

  * Menos flexível para consultas complexas (falta de JOINs e SQL completo).
  * Necessidade de um segundo banco relacional para metadata e operações não-temporal.
  * Ecossistema menor e menos familiar para a maioria dos desenvolvedores.

* **TimescaleDB**:

  * Consumo de recursos significativamente maior (CPU, RAM e disco).
  * Performance de escrita menor em cargas muito intensas.
  * Dependência da extensão Timescale, que possui licença própria e evolução controlada pela empresa.

