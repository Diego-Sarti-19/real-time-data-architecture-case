###### Visão Geral

Este repositório apresenta uma proposta de arquitetura de dados real time para eventos de pedidos, utilizando Databricks na Azure e Delta Lake como camada central de armazenamento.

O objetivo do case é desenhar uma solução técnica que oriente engenheiros de dados e engenheiros de software no desenvolvimento de uma plataforma de dados preparada para ingestão em tempo real, transformação, persistência e consumo analítico.

###### Contexto do Case

O enunciado solicita a criação de um desenho de solução real time, acompanhado de um exemplo de código que sirva como referência para o time de dados e para a squad de software responsável pelo sistema transacional.

O dataset fornecido (Kaggle – Online Shop Business) possui características históricas, com dados em CSV e sem timestamp de evento ou chegada incremental.
Por esse motivo, a implementação prática do pipeline foi realizada em batch, mantendo o desenho arquitetural preparado para evolução futura para real time.

Sistema de Pedidos (Squad)
        ↓
Eventos (JSON/CSV)
        ↓
Event Hub / Kafka
        ↓
Databricks (Structured Streaming)
        ↓
Bronze (Delta Lake)
        ↓
Silver (Delta Lake)
        ↓
Gold (KPIs e métricas)
        ↓
Consumo (BI / Analytics / APIs)

###### Tecnologias Utilizadas

Databricks (Azure)

Apache Spark / PySpark

Delta Lake

Python

Draw.io