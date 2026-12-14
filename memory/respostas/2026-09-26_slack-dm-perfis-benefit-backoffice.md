---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: explicação técnica a público não técnico
created: 2026-09-26
---

Oi pessoal! Levantei no código do Benefit (backoffice) o que cada perfil libera de fato. Resumo sem tecnês 👇

Hoje existem 4 perfis, e cada usuário tem só um: DEVELOPER, OPERATIONS, KYC e FINANCIAL.

O que cada perfil dá acesso

Pontos que valem a atenção de vocês

1. FINANCIAL tem mais poder do que o menu mostra. Na tela ele só enxerga "Update Amount in Pismo", mas a permissão liberada por trás é o módulo de depósitos inteiro — inclui lançar depósito, destruir valor e zerar o saldo de uma conta.
2. A tela de debug do parceiro (Orbitall) está liberada para qualquer perfil logado — inclusive KYC e FINANCIAL — mesmo o link só aparecendo para DEVELOPER. São dados de conta e cartão do cliente.
3. KYC é o perfil mais restrito que existe hoje. Sobre a dúvida do time: dev com perfil KYC fica sem acesso a qualquer operação de conta/saldo — só à fila de análise. Se a pessoa precisa operar, KYC não atende; se não precisa, DEVELOPER é acesso total e é excessivo. Não existe hoje um meio-termo entre os dois.
4. Não existe troca de perfil. A plataforma só permite criar o usuário já com um perfil e revogar o acesso depois. Para mudar alguém de perfil é preciso revogar e criar de novo — e, como o sistema não aceita e-mail repetido, o mesmo e-mail não pode ser reaproveitado.
5. Não existe reset de senha (respondendo a @Daniela): o usuário nasce com senha temporária e é obrigado a trocá-la no primeiro acesso, mas a troca exige a senha atual. Se a temporária se perdeu ou expirou, não há fluxo de recuperação — hoje a única saída é um DEVELOPER criar um usuário novo (com outro e-mail) e revogar o antigo.
6. Revogar acesso não derruba quem já está logado. A revogação impede novos logins, mas a sessão ativa continua funcionando até o token expirar.

Se ajudar, consigo montar a mesma visão em formato de tabela tela-a-tela (quem enxerga o quê no menu) ou detalhar qualquer um dos pontos acima. 🙂
