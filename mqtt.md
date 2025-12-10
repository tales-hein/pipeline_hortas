
# **Fluxo MQTT da Telemetria das Hortas — Documentação Resumida**

Este documento descreve como os coletores de telemetria das hortas podem interagir com serviços através de MQTT, considerando os pipelines diagramados abaixo. (OBS.: a diferença entre um e outro é apenas a camada de persistência)

### Diagrama pipeline sugerido I

![Pipeline sugerido II](arch_macro_horta_pipe_1.jpg)

### Diagrama pipeline sugerido II

![Pipeline sugerido II](arch_macro_horta_pipe_2.jpg)

---

## **1. Visão Geral do Fluxo MQTT**

Os coletores enviam leituras de sensores via MQTT para o *broker* (Mosquitto).
A aplicação **horta_mqtt_connector** consome esses dados, processa e grava no banco de série temporal Apache IoTDB ou TimescaleDB.
Quando necessário, essa mesma aplicação publica mensagens de volta para os dispositivos, como parâmetros de configuração que estarão armazenados em um banco relacional (SQLite ou TimescaleDB).

---

## **2. Tópicos MQTT utilizados**

### **2.1 Tópicos publicados pelos coletores**

| Tópico                          | Função                                                                                              |
| ------------------------------- | --------------------------------------------------------------------------------------------------- |
| **horta/<device_id>/connect**   | Enviado na inicialização do coletor. Permite registrar primeiro contato, envio de metadata preliminar e disparar o envio de configurações do horta_mqtt_connector. |
| **horta/<device_id>/telemetry** | Envia pacotes de telemetria contendo os dados de coleta dos sensores.    |
| **horta/<device_id>/heartbeat** | Envia pacotes para manter status de conexão mais metadata sobre como o dispositivo está caso necessário.    |

Esses tópicos representam a entrada principal do pipeline de dados.

---

### **2.2 Tópicos aos quais os coletores se inscrevem**

| Tópico                       | Função                                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **horta/<device_id>/config** | Recebe configs enviadas pelo servidor. |

Esse canal permite controle remoto e atualização dinâmica dos coletores.

---

### **2.3 Tópicos aos quais o horta_mqtt_connector se inscreve**

A aplicação **horta_mqtt_connector** é responsável por toda a ingestão de dados e comunicação com os coletores.

Ela **SUBSCREVE**:

| Tópico                | Finalidade                                                                     |
| --------------------- | ------------------------------------------------------------------------------ |
| **horta/+/connect**   | Detecta novos coletores, registra no banco e atualiza estado de conexão dos dispositivos, caso seja necessário enviar configurações também serve como indicador de que o coletor está pronto para receber dados. |
| **horta/+/telemetry** | Consome toda telemetria recebida e salva no TSDB (Time Series Database).                       |
| **horta/+/heartbeat** | Consome pacotes de status dos coletores para atualizar algum acompanhamento.                       |

O uso de **+** permite escalar para milhares de dispositivos sem reconfiguração manual.

---

### **2.4 Tópicos publicados pelo horta_mqtt_connector**

A aplicação publica:

| Tópico                       | Função                                                              |
| ---------------------------- | ------------------------------------------------------------------- |
| **horta/<device_id>/config** | Envia parâmetros de configuração e metadados sempre que necessário. |


---

## **3. QoS (Quality of service)**

Um tópico importante de conversamos sobre é que, em geral, para garantir o recebimento de mensagens via protocolo MQTT é necessário QoS 1 ou 2. QoS 2 seria o ideal, porém inviável para microcontroladores como o ESP32 em redes não necessariamente estáveis. O QoS 2 adiciona trocas de pacote a mais que (em ambientes com conexão ruim ou em momentos nos quais os recursos computacionais do MCU fiquem mais limitados que o normal) podem acarretar em falhas de comunicação. Dessa forma, o QoS 1 acaba sendo a opção mais viável, com a desvantagem de poder acabar enviando dados duplicados, porém nada que não possa ser controlado na aplicação de ingestão das telemetrias. De toda forma, fica aqui registrada a necessidade de nos atentarmos para esse detalhe e cuidarmos tanto com não perder coletas quanto com não gravar duplicatas.  

---

## **4. Resumo do Pipeline**

1. **Coletor → MQTT:** envia `connect` e `telemetry`.
2. **Broker MQTT:** roteia mensagens.
3. **horta_mqtt_connector:**

   * Processa telemetria
   * Salva no banco
   * Publica `config` quando necessário
4. **horta_control:** consulta o banco e gera relatórios, dashboards e CRUDs de coletores.
