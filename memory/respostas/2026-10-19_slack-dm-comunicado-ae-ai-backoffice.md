---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: comunicar decisão de fases e o gate de arquitetura depois de um alinhamento
created: 2026-10-19
---

*Alinhamento Modernização AutoEquity <> AI Backoffice*

Pessoal, segue o que fechamos hoje (19/10) no alinhamento das fases:

*O que está autorizado*
• *Primeiro use case: endereço.* Ele vai ser implementado primeiro.
• *Integração direta, sem o DES por enquanto.* O use case de endereço vai ligar o `auto-equity-loans` direto à análise engine, sem passar pelo `decision-engine` (DES). Assim o time não fica bloqueado.
• *Em paralelo:* o DES vai evoluir para suportar serviços assíncronos, junto com o time de RiskPlatform. Hoje ele só conecta com serviços síncronos, e os modelos de IA são assíncronos.

*Condições e trade-offs*
• A conexão direta no `auto-equity-loans` é *temporária*. É um resíduo técnico que vamos corrigir quando o DES estiver pronto.
• *Gate:* nenhum use case novo (ex: CNH) começa antes de a integração com o DES estar finalizada.

*Por que não seguimos com novos use cases antes do DES*
Hoje toda decisão na Creditas passa pelo DES. É por ele que todas as BUs e produtos pedem análise e recebem o resultado, e é nele que fica todo o histórico de auditoria.

Se o agente se conectar direto em cada produto, vamos espalhar contratos, integrações e detalhes de implementação por vários pontos da Creditas. No curto prazo isso parece acelerar. No médio e longo prazo traz:
• mais complexidade de manutenção
• falta de governança e de rastreabilidade
• lentidão sempre que precisarmos mudar alguma coisa, porque a mudança se repete em cada integração

O AutoFin foi a fase de teste e validação, com vários use cases já entregues nesse modelo. Agora estamos expandindo para o Auto Equity justamente para escalar, e o use case de endereço é o primeiro passo. Liberamos a integração direta só para ele, para não bloquear o time. Daqui para frente a solução precisa estar estruturada: um atalho replicado não escala, só vira débito técnico.
