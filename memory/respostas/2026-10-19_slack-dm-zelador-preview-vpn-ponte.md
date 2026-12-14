---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: responder sobre alcance de rede e aprovação de environment no rollout do Zelador
created: 2026-10-19
---

> O runner do Zelador (`runner-ai-agent`) alcança `*.stg.creditas.io`? As URLs de preview são privadas, só via VPN?

Somente via vpn, não habilitamos capacidade para acessar ainda, vai precisar do time de network para criar uma ponte

> O environment `deploy-to-preview` só aceita pessoas ou times como aprovadores. A App do Zelador pode aprovar via custom deployment protection rule, ou o gate muda nos PRs do agente?

Sim, não tem como adicionar hoje. Vamos precisar pensar em alternativas
