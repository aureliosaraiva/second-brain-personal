# MEMORY.md — Memória de longo prazo, a parte comum

_Os daily logs capturam tudo. Este arquivo captura o que importa._

> **Este arquivo entra em todo contexto — mantenha abaixo de 300 linhas.**
> Quando crescer, **consolide**: junte itens relacionados, apague o que virou obsoleto. Não acrescente indefinidamente.

**Três arquivos, uma memória** (F3 do plano cloud, 2026-10-31). A memória é uma só, e
as duas contas leem tudo; o que se divide é quem **escreve** cada parte, para duas
contas escrevendo ao mesmo tempo não colidirem.

| Arquivo | O que guarda | Quem escreve |
|---|---|---|
| `memory/MEMORY.md` (este) | lições do sistema, preferências confirmadas, próximos eventos | reflexão da **conta T** |
| [[MEMORY-trabalho]] (`memory/trabalho/MEMORY-trabalho.md`) | decisões, projetos e time do trabalho | reflexão da **conta T** |
| `memory/pessoal/MEMORY-pessoal.md` | fatos pessoais e finanças | reflexão da **conta P** |

## Lições aprendidas

_(Erro cometido e o que aprender com ele, para a próxima sessão não repetir.)_

- **Desligar recurso legado sem mapear quem chama quebra em outro time, um dia depois.** As lambdas da conta creditas-ph desligadas em 08/12 derrubaram a mesa de crédito em 09/12 (Retool chamando um API Gateway que caiu, BOPE-10365) e uma query do Redash; o aviso foi a dois colegas, não aos consumidores. Antes de desligar, procure chamadas em Retool, Redash e API Gateway (tarefa #227). (2026-12-10)
- **Antes de chamar silêncio de falha, confira o dia da semana: heartbeat e reuniões são `1-5`, e sábado sem ciclo é o desenho.** O fechamento de 05/12 quase virou tarefa de investigação. O que separa "não rodou" de "rodou e não deu push" é o self-DM, não o git. (2026-12-06)
- **Procurar a página do fechamento antes de criar responde "existe página?", não "a outra ponta rodou?".** A cloud fechou 05/12 como `FECHAMENTO_VAZIO` e avançou `last_fechamento` sem publicar; a sessão local leu a ausência como "não rodou" e publicou. Dia declarado vazio fica indistinguível de dia fechado: tarefa #217, decisão dele. (2026-12-06)
- **O `%G?` do git diz `N` em commit assinado quando não há `gpg.ssh.allowedSignersFile`: ele não consegue verificar, o que não é ausência de assinatura.** Para diagnosticar a #210, leia o header do objeto de commit. (2026-12-05)

- **Prompt injection não é hipótese: uma ADR foi lida como ordem e apagou dez teams da org
  Creditas.** Ele pediu um workflow para sincronizar team com catálogo e passou a ADR de
  reorganização junto; **o agente executou local antes de abrir o PR**, porque o texto *"dizia que
  team não mapeado no catalog seria removido"*. Caíram `technology-leadership` (com ele dentro),
  `customer-journey-tools-tribe`, `Benefits Payments` e mais sete, e **a recuperação pelo audit log
  do GitHub é incompleta, com falta de eventos aleatória**. Palavras dele: *"prompt inject é de
  verdade, posso afirmar que funciona"*. É o argumento inteiro da Fase 7 provado pelo caso
  contrário — **o controle é sobre a ação, não sobre o texto que entra** —, e custou três dias de
  readmissão manual e CI quebrado. (2026-10-13)
- **Remover e recriar um team troca o ID, e a ruleset guarda o ID antigo.** Por isso o conserto de
  13/10 funcionou às 17:02 UTC e a regra voltou a recusar 75 min depois — e **a leitura natural
  ("o conserto não pegou") é a errada**, levando a mexer na ruleset de novo. O que precisava ser
  achado era *o que reverte*, não *o que conserta*. Mesma causa em três voltas, sempre pelo usuário
  de serviço `robobankfacil`, que ficou **sem team nenhum** e é quem faz release. Correção
  estrutural: trocá-lo por um GitHub App. (2026-10-15)
- **"`tarefas.py` não roda de dentro de uma sessão Claude Code, por construção" era falso, e o custo
  de acreditar nisso foi perder ciclos de captura.** Medido em 2026-10-20: `gh api graphql` responde,
  e `pendente`, `hoje`, `listar`, `add`, `comentar` e `resumo` funcionaram todos na mesma sessão. O
  que de fato quebra é **ambiente de processo sem `GITHUB_TOKEN`** (o launchd, em 19/10) e
  **instabilidade do lado do GitHub** — não política de sessão. `gh auth status` continua sendo o
  lugar errado de olhar: ele acusa token inválido com token que funciona. **Regra de método: claim de
  impossibilidade se remede, não se herda** — três ciclos herdaram este e declararam lacuna sem
  tentar. **Na cloud o bloqueio é real e é de outra natureza** — o proxy do environment nega GraphQL
  e `--paginate`, e é para isso que existe o modo `issues` do `tarefas.py` (F6).
  (2026-10-05, **corrigido 2026-10-20**, delimitado 2026-11-01)
- **`tarefas.py add` não é atômico, e o código de saída não serve de prova.** O fluxo é issue por
  REST → item no projeto por GraphQL → campos por GraphQL; quando o GraphQL cai, a issue já existe.
  Dois modos medidos: item **dentro** do projeto e sem campo nenhum, e `#N criada` com **código 0**
  e o item **fora** do projeto. A dedup por `(origem, título)` não segura a retentativa — uma
  captura virou três issues —, e o sintoma que delata é **número de issue pulado**. Reincidiu em
  21/10 na `#138` e nas **três** capturas de 22/10.
  **E em 22/10 caiu a última testemunha: o `doctor` também mente.** Sete leituras seguidas do
  mesmo board deram `107, 3, 3, 107, 3, 107, 35` divergências — e a de `107` é o board inteiro
  marcado como `fora-do-projeto`, porque a consulta de itens do projeto voltou curta. **`--reparar`
  sobre uma leitura dessas reinsere ~104 itens que já estão lá**, e uma leitura de `3` *depois* de
  um reparo bem-sucedido também apareceu. Nem o `doctor`, nem o `--reparar`: quem responde é
  `gh api graphql` perguntando a **cada issue** a que projeto ela pertence (`issue.projectItems`),
  que não pagina lista nenhuma. **Regra: leitura que varia entre chamadas não autoriza escrita —
  repita até duas concordarem, e confirme por caminho que não seja o mesmo.**
  (2026-10-20 → 2026-10-22)
- **Caminho bloqueado não é pergunta sem resposta.** Três ciclos herdaram "prazo é campo do
  Projects, Projects é GraphQL, logo não dá para saber o que venceu" — verdade sobre o campo, falso
  sobre a pergunta: peça de conteúdo carrega `Publicação prevista:` no **corpo da issue**, que o
  REST entrega, e o cronograma está em [[plano-linkedin]], que não precisa de rede. Mesma forma do
  "não está entre as não lidas" lido como "não está na caixa". Reconferir se a conclusão cobre a
  pergunta ou só o caminho. (2026-10-04)
- **Conferência que não separa "confirmei" de "não tive como confirmar" reporta cobertura que não
  tem.** Duas medições do mesmo erro: o `report` do [[ledger]] recusava `delta ≠ 0` mas gerava sem
  reclamar quando **não havia linha de conferência**; e a auditoria das reuniões declarou 223/223
  fiéis **somando 33 arquivos sem testemunha aos aprovados**, quando a taxa real era 5 divergentes
  em 191 auditáveis. Ao escrever uma verificação, pergunte o que acontece quando **não há o que
  verificar** — e conte o não auditável em linha separada. (2026-09-14, fundido 2026-09-19)
- **A allowlist de permissão casa a string do comando, e o ciclo headless não tem quem aprove.**
  `uv run --project .claude/scripts …` passa, mas **o mesmo comando em caminho absoluto é negado**;
  e uma palavra do argumento derrubou um `tarefas.py add` que, reescrito sem ela, passou. Nada
  disso aparece em `security.log` — a negação vem do sistema de permissão, não do hook. **E não é
  só o conteúdo: é a forma.** O `guard-bash.sh` nega `tarefas.py add` escrito em várias linhas com
  atribuição de variável, e aceita o mesmo texto numa linha só vindo de `"$(cat arquivo)"`; a flag
  `--link` foi negada duas vezes em 22/09 e o link entrou por `comentar`. Em sessão viva custa uma
  tentativa; em heartbeat headless é **perda de cobertura silenciosa**, que foi como as 14
  pendências de 19/09 ficaram fora do board. Comando de ciclo se escreve **em caminho relativo,
  numa linha, sempre igual**, e falha de permissão vai para `falhas` no state.
  (2026-09-21, atual. 2026-09-22)
- **Busca vazia não é "nada aconteceu" — é sinal que não está ali.** *Jira:* **zero de 14 issues
  abertas têm `duedate`, e o campo nunca é preenchido neste workflow** — `duedate <= 2d` devolveria
  vazio mesmo com tudo atrasado. **A consulta certa é por `updated`**, com o gotcha de que o JQL
  usa o fuso da instância (`America/Sao_Paulo`): filtrar pensando em Madrid consulta o futuro e
  devolve zero sem erro. O que a cegueira escondia: **quatro PRRs parados com ele**, o mais antigo
  desde 02/07 (`PESD-13625`, `13491`, `13433`, `13402`) — e o conector **não enxerga o projeto
  `SGI`**, onde a única janela é o e-mail. *Datadog:* os alertas do `bsp-contracts` (P1 desde
  26/09, DLQ desde 15/09) vão para `@slack-core-components-contracts-radar`, fora dos níveis 1 e 2
  do [[USER]] — e o digest de 18/10 mostra o **DLQ ainda re-triggering**, um mês depois.
  (2026-09-15, fundido 2026-10-19)
- **Valor que entra no state tem de ter voltado de uma chamada, nunca de aritmética sobre algo
  exibido.** Três ocorrências num ciclo só, em 21/10, e nas três **o comando respondeu com
  sucesso**: `slack_read_channel` em `response_format: "concise"` **não devolve `Message_ts`**, só
  a hora formatada, e os ts reconstruídos dali não casam com nada; a mesma hora formatada,
  convertida como se `05:12 CEST` fosse UTC, adiantou o `slack_cb` em **10 horas** e teria feito o
  próximo ciclo ler o canal de comando **a partir do futuro**, emudecendo a Fase 8 em silêncio; e
  `notify.sh … | tail; echo $?` devolve o status do `tail`, não do hook — mesma forma do
  `git push … | tail` já registrado aqui. O `concise` já era conhecido por omitir mensagem na
  busca de DM; agora também por omitir a chave que o state inteiro usa. (2026-10-21)
- **O caso ausente é onde mora o defeito, não o caso ruim.** Duas falhas diárias e silenciosas
  saíram assim: `slack_search_public` devolvendo zero para `from:<@U63MN6ENR>` (o corpus de voz
  dependia disso, porque ele **escreve no Slack, não por e-mail**) e `git commit -- <caminho>`
  falhando em arquivo untracked. Corrigidas. (2026-09-15, consolidado 2026-09-30)
- **O `colher` do Gemini recolhe todo retorno de Drive do transcript, não só nota de reunião**, e
  os "documentos parados no staging sem catálogo" são isso: artigo e planilha lidos em outras
  sessões. Não falta catalogar, **sobra coleta** — e o `ingerir` recusá-los está certo, porque o
  catálogo é a fronteira. Contrato detalhado no [[CLAUDE]]. (2026-10-20)
- **Copiar por geração de texto não é cópia — e o `sha256` não denuncia.** Quando o conteúdo passa
  pela janela do modelo para ser gravado, entra ruído: **5 divergências em 191 arquivos** (frase
  pulada, `&amp;` "consertado", newline). Extraindo o mesmo retorno do transcript com `json.load`:
  **1.153 de 1.153 fiéis**, e custa menos contexto. O `sha256` prova imutabilidade **depois** de
  gravado, nunca fidelidade à origem. (2026-09-16)
- **Corrigir log append-only é compensar, nunca apagar.** Remover a linha errada do
  `manifest.ndjson` fez o log negar um evento que aconteceu; o certo é o estorno — evento
  `anulacao` que tira o id do estado e deixa as duas linhas em disco. (2026-09-16)
- **Proibição que vive no hook não cobre ferramenta que varre o vault inteiro.** O `graph.py crase
  --aplicar` reescreveu o [[SOUL]], intocável por design, e o `protect-soul.sh` não pegou: ele lê o
  **comando**, e o comando era `graph.py crase`. Quem varre milhares de arquivos precisa carregar a
  proibição **dentro de si**. (2026-09-17)
- **Frontmatter YAML quebra em silêncio, e o Obsidian não reclama.** `title: [Trust] Daily` sem
  aspas é YAML inválido — e metade dos títulos de reunião começa com colchete; 145 arquivos
  perderam **todas** as propriedades. Mesmo efeito com wikilink cru (`fonte: [[x]]`). A nota
  continua abrindo: some o metadado, que é justamente o que se filtra depois. (2026-09-17)
- **Identificador ambíguo que "resolve" é pior que o que não resolve.** Seis `README.md` em pastas
  diferentes colapsavam num nó só, e o grafo desenhava uma estrela de seis pontas que não existe. E
  **referência em crase renderiza como link e não liga nada** — eram 1.472 no cofre, das quais 24
  apontavam para nota real. Nos dois casos a tela mostra estrutura onde não há. (2026-09-17)
- **Pergunta de terceiro sobre direção que só existe na cabeça dele é lacuna do cofre, não do
  interlocutor — e o DM dele é onde a lacuna fecha.** Três vezes em dois dias; a mais clara foi
  "vamos centralizar os self-healing num repositório único?", que o cofre não sabia responder
  porque a decisão não estava em ata, ADR nem canal público — ela apareceu **18 minutos depois**,
  em DM. Não rascunhe posição que ele nunca escreveu, e **colha a decisão do DM no ciclo seguinte**.
  (2026-09-17)
- **Ler um documento e generalizar inverteu a conclusão de uma fase inteira.** Concluiu-se que o
  Gemini não guarda transcrição; ele guarda, em segunda seção do próprio documento — o primeiro
  aberto era um dos que não têm. E **medir presença por busca de texto subconta em seis vezes**,
  porque a frase que marca o fim muda de idioma conforme a UI do **dono** do documento.
  (2026-09-16)
- **O processo agendado não é a sessão interativa, e falha por três caminhos independentes.**
  *Fuso:* o launchd dispara no fuso do **sistema**, que nesta máquina muda; com hora fixa no plist,
  7 das 8 execuções caíam fora da janela e encerravam com `HEARTBEAT_OK` — **sucesso, não erro**.
  Resolvido tirando as horas do template; **o delta cai de 5h para 4h no fim de outubro**.
  *Ambiente:* o processo **não herda** o da sessão — houve ciclo sem `gh` e sem nenhuma ferramenta
  `mcp__*`, embora `claude mcp list` dissesse ✔, e sem `gh` o ciclo não consegue nem registrar que
  falhou. Medido em 20/10, o recorte exato sob launchd é: **`gh` e MCP funcionam; assinatura de
  commit não** — `commit.gpgsign=true` com a chave no 1Password, e o `SSH_AUTH_SOCK` não alcança o
  agente, então o fechamento lê, publica e não commita. *Nuvem:* container efêmero em **HEAD
  destacado** com `main` local atrasada — `git push -u origin main` dá `non-fast-forward`, que
  aponta para o lugar errado; o que grava é `git push origin HEAD:main`. E `git push … | tail`
  dentro de um `if` **sempre dá sucesso**, porque o status é o do `tail`.
  (2026-09-16 → 2026-10-20)
- **A janela ativa descreve quando ele quer ser interrompido, não quando ele trabalha.** Em
  29/09 ele pediu request change num PR por risco de PII às **23:59**, seguiu no `#tech-devops`
  às 00:03 e reabriu o tema do harness às 00:17 — tudo depois das 20:00 Madrid, e o último ciclo
  do dia foi 19:07. Nada disso é visto pelo heartbeat, e é por isso que o `HABITS.md` arquiva dia
  após dia com os cinco pilares em branco: o pilar de review de 29/09 foi cumprido, só que fora
  do alcance. O primeiro ciclo do dia seguinte é a única chance de enxergar a noite anterior. (2026-09-30)
- **O OAuth da conta Google pessoal está publicado — a expiração de 7 dias do modo `Testing` não
  se aplica**, medido 31 dias depois da autorização. Se um dia voltar `invalid_grant` de madrugada
  sem nada ter mudado, é esta a causa; `gsuite/cli.py auth ajuda` imprime a correção, que é dele.
  (2026-09-14, resolvido 2026-10-15)
- **Numa sessão agendada, um comando por passo: a allowlist casa o comando inteiro.** Composto (`git fetch && checkout && sync.sh start`) cai em aprovação mesmo com cada peça liberada, e trava em silêncio; o encadeamento mora no script (`sync.sh start --agendado`). (2026-11-22)
- **`Gmail__search_threads` não devolve `nextPageToken`: pagine por janela de data, com sobreposição.** A primeira varredura sem sobreposição deixou tickets numa fresta. (2026-11-22, da conta P)
- **`notion-calendar-list-events` recusa janela maior que um mês, e uma semana corporativa passa de 80 KB**: filtre o retorno desviado para disco com `jq`, nunca leia inteiro. (2026-11-23, da conta P)
- **No conector do Slack, menção vai em `keywords:["<@U63MN6ENR>"]`, sem aspas, e o resto em `filters`.** O conector trocou `query` por `keywords` + `filters`; a forma antiga devolvia zero sem erro, e o heartbeat ficou semanas sem ver menção (três pedidos de 18–20/11 sem resposta). (2026-11-23)
- **Tarefa agendada criada pelo agente nasce sem repositório e sem conector**: os dois se selecionam na UI de rotinas antes de ligar, e o `add_repo` não existe na sessão disparada. (2026-11-23)
- **`sync.sh start` saindo 1 com conflito em centenas de arquivos, logo no início do disparo agendado, é falso positivo: o container nasce com checkout antigo e raso.** Sem histórico, não há merge-base, e o sync escala o checkout velho para `conflito/trabalho/<ts>`; a `main` local já fica igual à remota, e rodar `start --agendado` de novo sai 0. Confira com `git fetch --deepen` e `merge-base` antes de tratar como conflito real. Medido no fechamento e no heartbeat de 27/11. (2026-11-27)
- **No `slack_search_public_and_private`, use só `after:<data>` dentro de `filters`; o parâmetro `after` (unix) junto zera a busca sem erro.** (2026-11-26)
- **Nenhum hook `PreToolUse` viaja para fora do Claude Code: cliente externo (Cowork, Claude Desktop) entra no cofre só por MCP, nunca pela pasta.** Apontado para a raiz, ele escreve no [[SOUL]], cruza os perfis e lê os 184 MB de `_raw/` sem nada no caminho; daí o `mcp-cofre` com uma única ferramenta que escreve, em `00-Inbox/cowork/`. (2026-11-24)
- **Hook que guarda convidado precisa enxergar toda chave que adiciona gente, não só `attendees`.** O `update_event` adiciona por `addedAttendees`, e o guard só olhava `attendees`: update com convidado passaria sem aprovação. Corrigido para qualquer chave terminada em `attendees`/`attendeeEmails`/`resources`. (2026-11-23, recuperado de `conflito/trabalho/20261123-104228` em 02/12)
- **Tarefa agendada que falha na cloud não deixa rastro no repositório; ausência de linha em `runs.ndjson` é o sinal.** Até ciclo vazio grava a linha, então falta de linha é sessão que morreu ou nem disparou; heartbeat, fechamento e reuniões falharam nos mesmos dias (27 e 30/11), o que aponta para o disparo, não para o prompt. Quem pergunta é o `execucoes.py faltas`, no fechamento e no `doctor`. (2026-12-07)
- **`slack_read_channel` se lê por janela de `oldest`/`latest`, nunca pelo cursor, e com `response_format` detalhado.** O cursor repete, sobrepõe e pula: perdeu ~233 releases; o formato conciso não traz o timestamp. (2026-12-07)

## Preferências confirmadas

_(Só o que ele confirmou explicitamente — não o que eu inferi.)_

- **Prolixidade é o que o faria parar de usar o sistema.** Resposta direta dele no bootstrap. Concisão é requisito, não estilo. (2026-09-14)
- **Janela de trabalho do heartbeat: 10:00–20:00 `Europe/Madrid`, dias úteis** — ampliada por ele em 2026-11-23 (era 13:00–20:00). Fora dela não há contato. (2026-09-14, revisto 2026-11-23)
- **13:00–14:00 Madrid é a única hora sem reunião.** Briefing pronto às 13:00; nada mais interrompe nessa faixa. (2026-09-14)
- **O heartbeat da conta T roda na cloud às :37, 10:37–19:37 Madrid, dias úteis** (tarefa agendada desde 2026-11-22; janela ampliada em 2026-11-23). (2026-09-16, revisto 2026-11-23)
- **Travessão está proibido em conteúdo autoral dele** — desabilitado à mão em
  `artigo-tecnico-opinativo`, `post-curto-linkedin` e no `checar_post.py` (commit `aff585e`),
  contra o que os bundles de terceiro instruem. (2026-10-16)
- **Rascunho sai pronto para enviar, ou não sai.** Nada de `[decidir: …]` no texto: o que o cofre não sabe se pergunta antes (Telegram, no ciclo agendado). Group DM só entra na caixa de respostas com menção explícita a ele. (2026-11-23)
- **Na ingestão de reuniões do Gemini, escopo completo** — 1.190 entradas, daily de squad incluído. O custo de excluí-los foi levantado e ele escolheu incluir. (2026-09-16)
- **Na cloud, commit e push vão direto na `main`** — nada de PR por registro. (2026-11-22)
- **Telegram (`@SecondbrainAurelioBot`) é o canal de notificação** — briefing, item *agora*, fechamento, reuniões e falha de tarefa agendada. Ele aceitou conteúdo da Creditas saindo por esse serviço; segredo, link com senha, conta, cartão e transação individual nunca vão. (2026-11-22)
- **Resposta automática em DM 1:1 do Slack** (`agenda`, `factual`, `agradecimento`), com as travas no `guard-mcp-action.sh`; nasceu em `sombra`, e **passar para `ativo` é decisão dele**, depois de ler o `autoresposta.py relatorio`. (2026-11-22)

## Próximos eventos

_(Compromisso que precisa de preparo ou atenção antecipada.)_

- **Agenda de rituais 2027 — 9 viagens ao Brasil**, todas em São Paulo, segunda a quinta
  (setembro é terça a sexta): In Person 01–04/02, 12–15/04, 10–13/05, 07–10/06, 14–17/09,
  08–11/11 e 13–16/12; Offsite Sozo 01–04/03 e 18–21/10; Offsite do time executivo em junho,
  **data a confirmar**. Regra dele: **ida Madrid → SP no dia anterior, volta no último dia**;
  no último dia, reunião só até **11:00 BRT** e Uber às **11:15 BRT**, com lembrete na véspera
  às 17:00 BRT para agendar. Os eventos "✈️ Brasil", "🚕 Saída" e "🚕 Agendar Uber" estão na
  agenda corporativa, e os dois bloqueios de *Out of office* (07–10 e 12–13 Madrid) têm exceção
  nos dias de Brasil. **As passagens ainda não foram compradas**, e a confirmação pode chegar no
  e-mail pessoal ou no da Creditas: quem a vir anota localizador e horários no evento
  "✈️ Brasil" e fecha a viagem na tarefa. (2026-11-22)
- **Eventos "✈️ Brasil" de 2027 existem nas duas agendas** (corporativa e Pessoal, esta com a [[camila-ferreira]] convidada): passagem anotada numa tem de ser anotada na outra. (2026-11-23)
- **1:1 quinzenal com o [[manoel-jose-de-freitas-neto]], segundas às 15:00 Madrid** (convite de 04/12); ele quer falar de uma discussão com o Felipe Dias sobre memória. (2026-12-04)
- **15/12 19:00–22:00 Madrid / 15:00–18:00 BRT — PI Planning Prodtech Q1/27** (convite por e-mail). (2026-11-23)
- **07–10/12/2026 — Creditas In Person em São Paulo** (hotel pela Onfly, `#04S4MF`). (2026-10-06)
- **23/12/2026 12:12 Madrid — cita na polícia em Valência para DNI espanhol** (registrada como "Cita para DNIe", só no nome dele). Confirmar se o passaporte espanhol e a cita da Camila estão reservados. (2026-11-23)
- **Passaportes brasileiros dele e da Camila vencem em 01/03/2027** — renovar até **26/02**, porque o Offsite Sozo sai em 28/02. Tarefa `#151`. (2026-11-23)

---

_Curado a partir dos daily logs pela reflexão diária._
