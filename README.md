# Engenharia de Dados | KetlenGeo

Engenheira de dados com foco em pipelines, processamento distribuído e transformação de requisitos de negócio em soluções de dados confiáveis.

## Competências

Python · SQL · PySpark · AWS · Git · Pandas · Power BI

Ingestão incremental, modelagem dimensional, transformação, qualidade, otimização, auditoria, observabilidade e avaliação de arquitetura de dados.

## Portfólio de engenharia de dados

| Projeto | Competências demonstradas |
| --- | --- |
| [Synthetic Data Generator](https://github.com/KetlenGeo/synthetic-data-generator) | Modelagem dimensional, geração reproduzível e integridade referencial. |
| [Data Ingestion Framework](https://github.com/KetlenGeo/data-ingestion-framework) | Watermark, idempotência, staging, estratégias de carga e recuperação transacional. |
| [PySpark Transformation Framework](https://github.com/KetlenGeo/pyspark-transformation-framework) | Deduplicação determinística, SCD 1 e 2, evolução de schema e eventos atrasados. |
| [Data Quality Framework](https://github.com/KetlenGeo/data-quality-framework) | Regras declarativas, integridade referencial, quarentena e criticidade. |
| [Data Pipeline Observability](https://github.com/KetlenGeo/data-pipeline-observability) | Auditoria persistente, métricas, SLA, classificação de falhas e logs estruturados. |
| [End-to-End Data Pipeline](https://github.com/KetlenGeo/end-to-end-data-pipeline) | Integração dos cinco componentes, arquitetura Medallion, publicação por snapshots e testes ponta a ponta. |
| [AWS Data Architecture Portfolio](https://github.com/KetlenGeo/aws-data-architecture-portfolio) | Estudos de arquitetura AWS, decisões técnicas, governança, alternativas e FinOps. |
| [Data Platform Architecture & Strategy](https://github.com/KetlenGeo/data-platform-architecture-and-strategy) | Arquiteturas completas, trade-offs, escalabilidade, FinOps, modelagem e viabilidade operacional. |

## Resultados técnicos

| Cenário sintético | Resultado observado |
| --- | --- |
| Qualidade: 1 milhão de registros, oito regras | 72,6% de redução do tempo mediano com agregação consolidada em relação às contagens separadas. |
| Transformação: 1.099.990 eventos integrados | 32,0% de redução do tempo mediano com row_number frente a max_by; 300 mil versões históricas reconstruídas. |
| Ingestão: 1 milhão de entradas | 54,5 a 65 mil entradas/s, conforme a estratégia de escrita SQLite. |
| Observabilidade: 1 milhão de registros | 91 ms adicionais na mediana (4,28%) com instrumentação por lote. |
| Pipeline integrado: 100 mil entidades | Carga inicial em 2,980 s e incremental em 2,429 s, com persistência local. |

Os resultados são medições locais verificadas no GitHub Actions, em cenários e condições distintos. Os projetos executáveis apresentam metodologia, testes e amostras originais dos benchmarks aplicáveis; os estudos de arquitetura e estratégia são documentais.

Os cinco componentes independentes também são integrados no projeto End-to-End Data Pipeline, validado em ambiente local. Utilizam dados fictícios ou públicos, sem informações corporativas ou de clientes.
