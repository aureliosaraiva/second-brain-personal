---
type: resposta
canal: slack
idioma: pt-BR
contexto: opinião sobre abstração de Kafka no microservice-toolkit e DLQ
created: 2026-11-30
---

Ainda faz sentido na minha visão ter uma abstração  que padronize o minimo de estrutura no toolkit, assim como fizemos com sqs, etc. Deixar aberto de mais ajuda a criar diferentes implementação para mesma coisa.

Sobre dlq não deveríamos usar no Kafka, isso deveria ir para sqs. Não vejo nenhum sentido de manter no Kafka além de aumentar custo e complexidade.
