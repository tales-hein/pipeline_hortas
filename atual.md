
# **Descrição do Pipeline de Dados Atual**

O pipeline atual de telemetria funciona de forma extremamente simples e sem persistência de histórico. Cada coletor envia periodicamente um pacote JSON contendo medições de temperatura, umidade, chuva, pressão, nível e irrigação diretamente para o **broker MQTT**.

O Streamlit, atuando como consumidor MQTT, apenas lê os **últimos dados recebidos em memória**, exibindo-os na interface para visualização em tempo real. Não existe um componente intermediário realizando ingestão, validação ou armazenamento.

Como consequência, **nenhuma telemetria é salva**: quando o Streamlit reinicia ou quando novas leituras chegam, todos os valores antigos são perdidos. O sistema não mantém histórico, não gera relatórios e não permite análise temporal das hortas.

Em resumo, o pipeline atual é:

1. **Coletor → MQTT:** envia apenas o último estado.
2. **Streamlit:** lê esse estado e exibe.
3. **Fim do fluxo:** os dados não são armazenados e “morrem” logo após serem exibidos.

### Diagrama:

![Pipeline sugerido II](arch_macro_horta_atual.jpg)