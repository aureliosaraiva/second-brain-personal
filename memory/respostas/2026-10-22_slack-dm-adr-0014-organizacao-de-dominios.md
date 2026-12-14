---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: explicação de modelo de arquitetura a um par de liderança
interlocutor: "[[eduardo-macan]]"
created: 2026-10-22
---

@Eduardo Maçan a organização de domínios da arquitetura está em creditas.dev/architecture.

Quem governa esse modelo é a *ADR 0014 – Padrão de Organização e Classificação do Ecossistema*. Na prática:

• *Domain → System → Component/API*, com o Backstage como fonte de verdade
• Cada Domain tem uma classe (core / supporting / generic), e o componente herda domínio e classe

Quando falamos de domínio, a referência é essa. O modelo pode mudar, mas qualquer ajuste passa por revisão da ADR. Ele foi feito para ser estável e não deve mudar com frequência.
