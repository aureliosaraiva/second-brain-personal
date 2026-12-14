---
type: resposta
canal: slack
idioma: pt-BR
contexto: aviso ao time de engenharia
created: 2026-12-09
---

:rotating_light: Aviso: Classificação de Risco vai liberar merge sem revisão humana do CODEOWNER

Oi, time! :wave:

Vamos ligar em modo enabled o Pull Request Risk Classification, o classificador de risco do pull-request-analyzer. A partir disso, PRs de baixo risco passam a precisar de uma única aprovação para o merge, e essa aprovação pode ser a do creditas-qi. Não vai mais ser obrigatória a revisão humana do CODEOWNER.

:test_tube: Já estamos testando há algumas semanas
O classificador está rodando em modo observacional (dry-run) há algumas semanas, comparando o veredito dele com a revisão humana. Os resultados são bem promissores, com pouquíssimos falsos positivos.

:warning: Ele não é perfeito
O classificador ainda pode errar. Por isso é fundamental que cada aplicação tenha um bom monitoramento e alertas configurados, para que um problema em produção seja detectado e tratado rápido. Vale revisar agora os monitores, dashboards e notificações dos seus serviços.

:mag: Como o classificador decide
Cada PR recebe um de dois vereditos, que também aparecem como label:
• creditas:risk:auto-merge: o merge sai com uma única aprovação (por exemplo, a do creditas-qi).
• creditas:risk:requires-codeowner: o check só fica verde quando um owner de cada arquivo alterado aprovar.

A análise tem duas etapas:
1. Regras determinísticas pelos caminhos dos arquivos (a regra que bloqueia sempre vence). Basta um arquivo sensível no PR para exigir CODEOWNER. Entram aqui configs de aplicação (application*.yml), CI/CD (.github/**), CODEOWNERS, Dockerfile, deploy/IaC (helm, k8s, terraform), migrations/SQL, scripts .sh, contratos de API/Avro/Proto, bump major de dependência, toolchain de build, catalog-info.yaml, arquivos de credencial, .claude/** e outros.
2. Análise por LLM. Só roda quando a etapa 1 liberaria o PR, e só consegue mandar para revisão humana, nunca liberar. Ela procura quatro sinais: mudança em segurança, autenticação ou autorização; quebra de contrato de API ou Avro; upgrade de framework ou runtime; regra de negócio com impacto financeiro (juros, taxa, limite, parcela, saldo).

O que é liberado sem CODEOWNER: PR só de testes, só de docs, bump de dependência patch/minor, ou código de aplicação comum com até 20 arquivos alterados. Se o classificador não conseguir decidir (timeout, erro, config inválida), o PR vai para revisão humana. Ele nunca libera por padrão.

:busts_in_silhouette: InnerSource continua com revisão humana
Se o autor do PR não é CODEOWNER dos arquivos alterados, como acontece quando alguém de outro time contribui no seu projeto, o PR continua exigindo aprovação humana do CODEOWNER, mesmo que o risco seja baixo.

:broom: Exceção: Zelador em correções de segurança
Os PRs do Zelador que corrigem vulnerabilidades de segurança também dispensam a revisão humana do CODEOWNER.

:lock: O que não muda
• Repositórios regulados (GMUD restrita / Bacen) nunca recebem auto-merge.
• O .github/CODEOWNERS continua obrigatório, porque é ele que diz quem é dono de cada arquivo.
• Cada repositório pode declarar paths críticos próprios em .github/pull-request-analyzer.yaml (riskClassification.criticalPaths). Esse arquivo só pode aumentar a exigência de revisão, nunca diminuir.
• O check não aprova nem faz merge. Ele só diz se o PR precisa ou não de revisão do CODEOWNER.

A lista de repositórios que serão habilitados está aqui na thread. Dúvidas? Respondam na thread :thread:
