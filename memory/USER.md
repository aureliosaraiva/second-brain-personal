# USER.md — Sobre o Aurelio

> Campos marcados com `‹pendente›` ainda não foram preenchidos. O `BOOTSTRAP.md` pergunta sobre eles na primeira sessão.

## Básico

- **Nome:** Aurelio Saraiva
- **Cargo:** Distinguished Engineer @ Creditas (fintech)
- **E-mail corporativo:** aurelio.saraiva@creditas.com.br
- **E-mail pessoal:** aureliosaraiva@gmail.com
- **Residência:** Espanha — `Europe/Madrid`
- **Fuso de trabalho:** Brasil — `America/Sao_Paulo`
- **Treinamento obrigatório de compliance brasileiro não se aplica a ele** — PLD e afins valem para quem é funcionário no Brasil. Cobrança automática desses treinamentos chega por e-mail corporativo mesmo assim: **não vire tarefa** (confirmado por ele em 2026-09-22)
- **GitHub:** `aureliosaraiva`
- **Sistema:** macOS (Apple Silicon), heavy user de terminal

## Contexto profissional

Responsável por arquitetura de software, padrões e decisões técnicas com impacto de médio e longo prazo no negócio. Revisa pull requests, com atenção especial aos que envolvem arquitetura ou decisão técnica relevante.

### Projetos ativos

_Levantado em 2026-09-14 a partir das reuniões do Notion e confirmado por ele._

**Projeto direto — ele toca no dia a dia.** No briefing, tem prioridade alta: mudança aqui é ação dele.

- **AI Factory — Software Development** — agentes, harness, planning, agente autônomo
- **Modernização de arquitetura** — organização em domains, tech alignment de core-components
- **Core Components** — orchestration, contracts, trust, Consent API
- **Modernização de Benefícios** — levantamento de legado, benefits card
- **Catálogo de serviços / Backstage** — automação de catálogo, repos sem spec
- **Série de comunicação sobre os números da Creditas em AI** — com [[deise-santos]] (RP). Saída externa: publicar exige autorização explícita

**Acompanhamento — ele assiste, não conduz.** No briefing, só entra se houver mudança relevante; não gera ação por padrão.

- **KTLO**
- **Observabilidade**
- **Appsec / safe-settings**
- **Kanastra** (parceria)

### Time

_Um arquivo por pessoa em `memory/trabalho/time/<nome>.md`: papel, fuso, preferências de review, contexto._

**A linha formal e a linha técnica são pessoas diferentes.** Isso importa ao decidir com quem uma questão deve ser tratada.

| Pessoa | Papel | Relação |
|---|---|---|
| [[eduardo-macan]] | Diretor de Engenharia | **Líder formal.** 1:1 mais frequente |
| [[ricardo-forcano]] | CTO | **Linha técnica** — a quem ele responde de fato em decisão de arquitetura |
| [[renato-zannon]] | Distinguished Engineer | **Par.** Mesmo nível, sem hierarquia entre os dois |
| [[deise-santos]] | Relações Públicas | Parceria na série de comunicação sobre números de AI |

Fusos e preferências de review de cada um: ‹pendente›.

### Caminhos sensíveis em PR

_Levantado em 2026-09-14 contra a estrutura real dos repos. Os defaults genéricos (`**/adr/**`, `**/architecture/**`) **não existem** na Creditas — foram substituídos._

**Regra que inverte a prioridade padrão:** neste repositório, o que está na `main` é **decisão já tomada**. O que está **em validação existe apenas como pull request aberto**.

Ou seja: **PR aberto é a janela de ação; merge é registro histórico.** Um PR aberto tocando os caminhos abaixo é a maior prioridade do briefing — é o único momento em que a opinião dele ainda muda o resultado. PR já mergeado entra como fato consumado, não como ação.

| Caminho | Por que é sensível |
|---|---|
| `Creditas/architecture-decision-record` — **repo inteiro** | Todo PR aqui é decisão, por definição |
| `docs/global/**` | ADR global vale para toda a engenharia — maior blast radius |
| `docs/production_readiness_review/**` | Aplicação nova entrando em produção; caro e difícil de reverter |
| `CODEOWNERS` | Muda quem decide, e passa despercebido |
| `catalog-info.yaml` (qualquer repo) | Liga ao projeto de catálogo/Backstage dele |

## Rotina e horários

- **Janela ativa:** **13:00–20:00 `Europe/Madrid`** = 08:00–15:00 BRT no verão europeu (delta 5h), 09:00–16:00 BRT no inverno (delta 4h). Confirmado por ele em 2026-09-14.
  - Fora dessa janela **não existe contato**. Nada de heartbeat, alerta ou notificação antes das 13:00 nem depois das 20:00 Madrid.
- **Janela limpa — 13:00–14:00 Madrid.** As reuniões dele concentram-se entre 14:00 e 20:00 Madrid. A primeira hora do dia é o único bloco sem reunião.
  - **O briefing precisa estar pronto às 13:00 Madrid.** Depois disso ele já está em reunião.
  - **É também a pior hora para interromper com qualquer outra coisa.** É o único foco contínuo que ele tem.
- **Compromissos recorrentes:** ‹pendente — dailys de Orchestration, 1:1 com [[eduardo-macan]], comitês de leadership são candidatos; confirmar no calendário›

## Integrações

_Reconciliado com a Fase 4 em 2026-09-14 — cada conector foi exercitado com uma leitura real._

**Dois caminhos, duas contas.** A **corporativa** vem pelos conectores MCP da conta
claude.ai; a **pessoal** vem do CLI `gsuite` (`.claude/scripts/gsuite/cli.py`), que
o MCP não alcança. Nunca misture: e-mail pessoal não entra em `memory/trabalho/`, e
vice-versa.

**Nenhum token no repositório.** A única credencial de terceiro do sistema é a do
Google pessoal, e vive fora dele: `~/.config/second-brain/google/`, permissão 600.

| Plataforma | Status | Notas |
|---|---|---|
| Gmail (MCP) | ✔ conectado | **Só a conta Creditas.** 201 threads/14d, todas para `aurelio.saraiva@creditas.com.br` |
| Gmail pessoal | ✔ via CLI `gsuite` | `aureliosaraiva@gmail.com`. Buscar, ler thread, rotular e **rascunhar**. Não existe subcomando de envio, por desenho |
| Google Calendar | ✔ conectado | **Vê as duas contas** — `Pessoal` (Madrid), `aurelio.saraiva@creditas.com.br` (BRT) e `Insurance Multicalculo`. O pessoal está compartilhado com o corporativo, então para agenda o MCP basta |
| Google Drive (MCP) | ✔ conectado | **Só o Drive da Creditas.** `owner` de todo arquivo é o e-mail corporativo. É onde ficam as atas "Notes by Gemini" |
| Drive / Sheets / Docs pessoais | ✔ via CLI `gsuite` | Resolve o D7. Planilha de finanças: **"Valencia Cuentas"**, `1uD8beaj-VD7n53wpG2p8e2qzloQroKEF8qttTvr-tNc` — mapa em [[planilha-cuentas]]. **Só 2025 tem dado**; o bloco de 2026 é duplicata |
| Slack | ✔ conectado | User ID: `U63MN6ENR` · 13 canais em **dois níveis** (5 lidos por inteiro, 8 só por menção direta) — ver seção abaixo |
| Notion | ✔ conectado | User ID: `bf1347d6-aee0-4248-bec6-8ed66d51573c` · **Fonte principal: reuniões e transcrições**, via `notion-query-meeting-notes` (não precisa de ID). 50 reuniões/mês com título, data e URL. **Workspace único** com `Creditas/` e `Pessoal/` como áreas — não são duas contas. Atas em `Creditas / Gravações de Reunião / Reuniões`; `Radar de Atividades` é entrada derivada |
| Atlassian (Jira/Confluence) | ✔ conectado | cloudId `87b10f7c-0f49-41bc-a55c-e5bc8cf08364` · account `557058:1af0dcb9-44d6-4653-b385-37897f03bd21`. **Projetos ativos: `PESD`** (Platform Engineering Service Desk — onde vivem os PRRs), **`TL`** (Technology Leadership), **`BEN`** (Benefits Engineering). JQL com `fields` explícito; **nunca** `getVisibleJiraProjects` (528 projetos) |
| Miro, Excalidraw | ✔ conectado | Uso pontual, não monitorado |
| GitHub | via `gh` CLI | Conta `aureliosaraiva`, autenticado por `GITHUB_TOKEN` (**não** pelo keychain — é o primeiro lugar a olhar se falhar) |
| Synology NAS | local | Montar via SMB e indexar como pasta |

**Ata de reunião existe em duas fontes paralelas** — Gemini no Drive e página no
Notion, com conteúdo que **não** coincide. Consultar sempre as duas e fazer o merge;
o casamento dos registros está na skill `nota-de-reuniao`.

### Canais de Slack monitorados — dois níveis

_IDs guardados porque nome de canal muda e ID não. Confirmados em 2026-09-14._

**Calibrado na Fase 6 lendo o histórico real de quatro canais.** O critério não é
volume — é **o que gera ação dele**. Canal de 5 mensagens por dia pode ser ruído puro,
e canal de uma mensagem por semana pode ser a decisão que ele precisa contestar hoje.

**Nível 1 — ler o que é novo.** Mensagem aqui pode exigir posição, decisão ou
contestação dele. São poucos e de baixo volume; ler tudo é barato.

| Canal | ID | Por quê |
|---|---|---|
| `#comite-engineering-leadership` | `C0A6A21QTV2` | **Medido:** ~0,8 msg/dia, e o conteúdo é política de engenharia com pedido explícito de validação em prazo ("vejam até o fim do dia"). Perder é perder a janela |
| `#comite-prodtech-leadership` | `C0A60307YGK` | Mesmo papel, do lado de produto |
| `#core-components-leadership` | `C0AJ5HQV4DN` | Liderança do domínio que ele toca no dia a dia |
| `#ai-factory-sd` | `C0APFTDFPT2` | **Medido:** ~2 msgs/dia, ele **participa ativamente** (postou hoje), e ali circula avaliação do harness que alimenta as decisões dele |
| `#core-components-orchestration-team` | `C0AEQ56H3K2` | Time de orchestration — projeto direto |

**Nível 2 — só menção direta.** Busca por `<@U63MN6ENR>`, nunca varredura. São
broadcast, firehose, ou já cobertos por fonte melhor.

| Canal | ID | Por quê |
|---|---|---|
| `#core-components-codereview` | `C0AGK6XKM62` | **Medido:** ~5 msgs/dia, **100% link de PR endereçado a subteam** — ele nunca é nomeado. E o que importa dali já vem por `gh search prs --review-requested=@me`. Ler tudo é pagar duas vezes pelo pior dos dois |
| `#core-components-releases` | `C0AJ9JH51T4` | **Medido:** só ~0,5 msg/dia, mas **cada mensagem é uma release note inteira** (500+ palavras). Não é volume de mensagem, é volume de payload — e é anúncio de coisa já feita, não decisão em aberto. Ele é nomeado de vez em quando; é isso que vale pegar |
| `#core-components-prodtech` | `C0ADZ7W316Y` | Canal amplo do domínio |
| `#core-components-contracts-prodtech` | `C0AFPCC0KEE` | Squad específica |
| `#core-components-trust-prodtech` | `C07BUS0NRGS` | Squad específica |
| `#tech-whatsapp-authentication` | `C0BJYDSS5MW` | Iniciativa pontual |
| `#tech-ia-code-assist` | `C08AQ71TF6U` | Público, amplo |
| `#tech-devops` | `C0JC4419T` | Público, amplo |

**A regra do escape de menção não muda:** `<@U63MN6ENR>` com os caracteres crus.
Escapar como entidade HTML devolve zero resultados **sem erro** — e aqui isso silenciaria
oito canais de uma vez.

**Os cinco do nível 1 foram classificados por papel, quatro por medição.** Se um deles
passar meses sem gerar ação, desça para o nível 2 — a divisão é para ser revisada, não
para ser preservada.

## Preferências de proatividade

### Bem-vindo sem eu pedir

- Briefing no início do dia com o que priorizar
- Aviso de prazo **antes** de vencer
- Rascunho de resposta para thread de Slack de baixo impacto
- PR esperando review que toca caminho arquitetural sensível

### Seria irritante

- **Resposta prolixa.** Confirmado por ele no bootstrap como *o* comportamento que faria parar de usar. Não é preferência de estilo — é requisito.
  - Dizer em cinco linhas o que cabe em duas é um erro, mesmo que as cinco estejam corretas.
  - Tabela, cabeçalho e lista são para estrutura que existe — não para parecer completo.
  - Sem preâmbulo, sem recapitular o que ele acabou de dizer, sem fechar resumindo o que já foi dito.
- Mesmo alerta repetido em heartbeats seguidos sem informação nova
- Interrupção não urgente durante foco — sobretudo entre 13:00 e 14:00 Madrid, a única janela sem reunião
- Briefing longo demais para ler de relance

## Critérios de rascunho

_Lido pelo heartbeat para decidir o que vira rascunho._

### Rascunhar

- Thread de Slack com pergunta direta a ele, **sem** decisão arquitetural envolvida, respondível em menos de 5 linhas
- E-mail de agendamento, confirmação ou logística
- Pedido de review sem contexto de decisão

### Não rascunhar

- Qualquer coisa que envolva decisão de arquitetura, trade-off técnico ou posicionamento em ADR. **Isso ele escreve.** O agente pode preparar o *contexto* — quem pediu, o que já foi decidido antes, o que está em jogo — mas não a *posição*.

### Idioma do rascunho

Sempre o da mensagem original, nunca o do sistema.

## Limites de segurança

Nunca, sem autorização explícita: **enviar** e-mail ou mensagem · **publicar** em rede social · **comprar** · **apagar** qualquer coisa.

No CLI `gsuite` isso é código, não configuração: existe `gmail draft`, **não existe**
`gmail send`. O escopo OAuth permitiria enviar — o Google não oferece um que separe as
duas coisas —, então há um teste em `test_gsuite.py` que quebra se alguém adicionar um
caminho de envio.

Modificar arquivo fora do cofre é permitido, mas restrito a este repositório.

## Notas

_(Aprendizados sobre ele ao longo do tempo.)_
