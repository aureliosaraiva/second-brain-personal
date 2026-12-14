---
name: "Trocar de ferramenta foi a parte fácil: como a Creditas escalou IA na engenharia"
tipo: artigo
plataforma: [linkedin, medium, site-pessoal]
pilar: creditas
pergunta: "O que de fato muda quando uma empresa passa de dar ferramenta de IA para o dev a mudar a forma de trabalhar com agentes?"
fonte: "reuniões Gemini e Notion de 2026-01 a 2026-10, Slack (#tech-ia-code-assist, #ai-factory-sd, #product-technology, #harness-ambassadors), [[fonte-metricas-ai-creditas]], [[2026-10-13_o-zelador]]"
data_alvo: ""
status: rascunho
aval: "RP Creditas — obrigatório (pilar Creditas, números internos no corpo)"
tarefa: ""
documento: ""
gates: "1 pendente (decisões dele, ver notas) · 2 pendente (3 números a conferir) · 3 rascunho · 4 rascunho"
---

> **Rascunho no cofre, não no Doc.** Escrito numa sessão na nuvem sem credencial do
> `gh` nem da conta Google pessoal, então a tarefa `area:conteudo` e o Google Doc não
> puderam ser criados. Ver *Notas de produção*.

Em março de 2025 a Creditas abriu um piloto de GitHub Copilot com 100 licenças em rodízio. Um ano depois, o Copilot estava liberado para a engenharia inteira, já dava acesso aos modelos da Anthropic, e mesmo assim muita gente ainda não tinha usado.

Em setembro de 2026, mais de 90% dos pull requests mergeados na Creditas tinham participação de IA.

A distância entre esses dois momentos não se explica por uma ferramenta melhor. Ferramenta melhor ajudou, e muito. Mas a mudança que importou foi outra: **paramos de tratar IA como um recurso que cada pessoa usa do seu jeito e passamos a tratá-la como o modelo de operação da engenharia.**

Essa é a minha tese, e ela tem uma consequência desconfortável que vale dizer logo no começo. Quando a IA vira o modelo de operação, escrever código deixa de ser o gargalo. O gargalo vai para o que vem antes do código, que é especificar bem, e para o que vem depois, que é revisar e colocar em produção. Quem escala IA e não mexe nessas duas pontas só transfere a fila de lugar.

Abaixo está como isso aconteceu aqui, o que funcionou, o que ainda não funciona e o que os números mostram e não mostram.

## 2025: um ano de Copilot, e o que ele não mudou

O ponto de partida não foi zero. Depois de testar o Gemini Code Assist, a Creditas começou em março de 2025 uma rodada de testes com o GitHub Copilot, com licenças rotativas e pesquisa de feedback obrigatória para manter a licença. Ao longo do ano vieram o modo agente no VS Code, o Copilot Agent abrindo PR na organização e, em dezembro, o Copilot CLI.

Era uma adoção razoável para os padrões de 2025. E tinha um formato bem definido: **IA como ferramenta individual e opcional.** Cada pessoa decidia se usava, quanto usava e como usava. O que a empresa media era o que o Code Climate conseguia enxergar, que era pouco: frequência de PR, dias de código ativo, alguma noção de consumo.

Esse formato tem um teto, e ele apareceu em três lugares.

**O primeiro era a cota.** O plano do Copilot dava 300 premium requests por pessoa por mês. Para quem usava o modo agente de verdade, isso acabava em cerca de quinze dias, e depois a pessoa ficava travada até o próximo ciclo de cobrança. Uma ferramenta que você precisa racionar não vira hábito.

**O segundo era o contexto.** No Copilot, a janela de contexto dos modelos ainda era bem menor do que a disponível usando os mesmos modelos direto pelo fornecedor. Em domínio de negócio denso, com regras espalhadas por vários serviços, isso fazia diferença. Um colega resumiu bem no fim de 2025: quando o assunto era o domínio específico da empresa, o Copilot normalmente não era eficaz.

**O terceiro era o mais importante: nada no processo mudava.** A IA acelerava a digitação de quem já sabia o que fazer. O card, a estimativa, o refinamento, o review, o deploy, tudo continuava igual. Ganho individual sem mudança de processo dilui rápido.

Em março de 2026, numa reunião em que discutíamos por que a adoção não avançava, ouvi que a IA tinha sido "imposta" sem tempo de adaptação. A resposta que dei na hora foi que o Copilot estava liberado havia meses e boa parte das pessoas ainda não o tinha usado. Era verdade, mas era a resposta errada. **O problema não era falta de acesso. Era falta de um motivo para mudar a forma de trabalhar.**

## Março: a pergunta mudou de "qual ferramenta" para "qual modelo operacional"

No começo de 2026, IA entrou nas prioridades da empresa de um jeito diferente. A Creditas declarou a meta de se tornar uma empresa AI first e criou uma AI Factory, uma estrutura interna com cara de startup, com uma frente dedicada a desenvolvimento de software.

Em fevereiro, a pergunta que guiou a frente de software foi formulada assim: **o ganho é dois desenvolvedores trabalhando como se fossem três, ou como se fossem seis?** São duas ambições muito diferentes. A primeira cabe em ferramenta. A segunda exige mudar o modelo de trabalho.

A reunião que marcou a virada foi no início de março. Três decisões saíram dela, e eu acho que as três envelheceram bem.

| Decisão | O que significou |
|---|---|
| **Foco em agente e modelo, não em IDE** | A discussão entre editores deixou de importar. O que importava era o agente que executa e o modelo por trás dele |
| **Começar pelo extremo, depois generalizar** | Um time pequeno trabalharia do jeito mais radical possível antes de qualquer rollout |
| **Medir desde o primeiro dia** | Linha de base antes de ligar qualquer coisa, para não depender de impressão |

A parte curiosa é que, naquele momento, a Creditas já tinha acesso aos modelos da Anthropic pelo próprio Copilot. A diferença de contratar direto, como estava claro na conversa, era o cliente de linha de comando, a janela de contexto e a ausência do racionamento por requisição. Parecia pouco no papel. Na prática, era a diferença entre uma ferramenta que você consulta e um agente que você deixa trabalhar.

O piloto do Claude Code começou pequeno. Em abril vieram cerca de 200 licenças numa primeira rodada, com inscrição por formulário. Em 13 de abril toda a engenharia recebeu o convite para solicitar acesso. Pouco tempo depois, em uma das dailies do meu time, alguém disse que raramente usava o Copilot. Ele não foi desligado: continua disponível, recebeu novos modelos e hoje até serve de alternativa para quem estoura a cota do outro lado.

**Não houve uma troca de ferramenta. Houve uma troca de premissa.** O Copilot era uma ferramenta que cada pessoa podia usar. O Claude Code entrou como a base de um jeito de trabalhar que a empresa ia desenhar.

## O squad que foi ao extremo primeiro

O desenho não saiu de um documento de estratégia. Saiu de um squad.

Um time de produto da vertical de Auto passou cerca de dois meses trabalhando do jeito mais radical que conseguimos imaginar: a pessoa desenvolvedora não escreve código diretamente, salvo exceção. Ela orquestra agentes. No fim do piloto, **o time tinha saído de praticamente zero para cerca de 85% do código gerado por IA**, usando uma dezena de artefatos encadeados ao longo do ciclo de desenvolvimento.

Mais interessante que o número foram as quatro lições que o time trouxe, porque nenhuma delas é sobre o modelo:

1. **A investigação importa mais que a construção.** O tempo gasto entendendo o problema antes do código é o que decide a qualidade do que o agente produz.
2. **Quem entrega o contexto manda no resultado.** O mesmo agente, com contexto ruim, produz código ruim com muita confiança.
3. **O gargalo saiu do código e foi para o pós-código.** Teste, validação e revisão humana passaram a ser a parte lenta.
4. **Recomeçar é mais barato que insistir.** Uma sessão longa que desandou custa mais para consertar do que uma sessão nova com contexto limpo.

Foi desse time que nasceu o que depois virou o harness.

## O harness: transformar o jeito de um squad no jeito da empresa

Chamamos de harness o conjunto que padroniza como a engenharia da Creditas trabalha com agentes de código. Na prática, é um plugin para o Claude Code distribuído junto com um kit de instalação, e ele faz três coisas.

**Ele padroniza o fluxo.** Em vez de cada pessoa improvisar o próprio prompt, há uma sequência de comandos que espelha o ciclo de desenvolvimento:

| Etapa | O que o comando faz |
|---|---|
| Contexto | Gera os arquivos canônicos que descrevem o repositório para o agente (`CLAUDE.md`, `AGENTS.md`) |
| Investigação | O agente estuda o problema e o código antes de propor qualquer coisa |
| Plano | Escreve a especificação: arquivos afetados, passos, critérios de aceite, fora de escopo |
| Execução | Implementa o plano, roda o build e os testes do próprio repositório, corrige |
| Pull request | Abre o PR, quebra em PRs empilhados quando a mudança é grande, reage a CI vermelho e a comentário de review |

A primeira versão tinha 14 comandos. Em maio foram consolidados em quatro, porque ninguém decora 14 comandos e o que ninguém decora ninguém usa. Depois vieram comandos para o lado de produto, como um que transforma conversa em card do Jira já no formato de especificação, com critérios de aceite e cenários de teste, e um fluxo que vai do card até o PR pronto para revisão, com o merge ainda humano.

**Ele torna o trabalho rastreável.** Todo commit feito pelo fluxo carrega trailers que declaram a assistência de IA e a ferramenta usada. Um serviço que já existia antes, o `pull-request-analyzer`, lê esses sinais no merge e classifica o PR de forma determinística como assistido, gerado ou autônomo. É isso que permite medir adoção sem depender de pesquisa ou de autodeclaração. Escrevi sobre esse lado em detalhe [no post sobre como medimos IA em engenharia](LINK_POST_MEDIR_AI).

**Ele muda o que é revisado.** Como o trabalho parte de um card com critérios de aceite e cenários, a pergunta do review muda. Deixa de ser "esse código está bom?" e passa a ser "esse PR cumpre o contrato que foi especificado?". É uma pergunta que uma pessoa consegue responder com muito mais segurança diante de um diff gerado por máquina.

A distribuição foi pensada para escala desde o início. O kit instala o plugin e as configurações por receitas, com herança entre perfis, e cada squad tinha uma ou duas pessoas embaixadoras, normalmente staff engineers e engineering leads, que instalaram ao vivo num workshop antes do rollout. **O harness ficou disponível para toda a engenharia em 1º de junho.**

## Opcional primeiro, obrigatório depois

Quando o harness foi lançado, ele era opcional. Isso foi deliberado, e sustento a decisão: naquele momento o objetivo era fazer as pessoas usarem IA, de qualquer forma. Exigir um fluxo específico de quem ainda nem tinha começado teria criado resistência sem ganho.

E funcionou para o que se propunha. O percentual de PRs com participação de IA subiu rápido:

| Momento | PRs mergeados com IA |
|---|---|
| Meados de junho, janela de 30 dias | ~65% |
| Última semana de junho | 86% |
| Agosto e setembro | 90% a 92% |

O detalhe que esses números escondem é que **usar IA e usar o harness são coisas diferentes.** Em setembro, enquanto mais de 90% dos PRs tinham IA, o uso das skills do harness estava entre 20% e 33%, dependendo da fonte e da semana. A maior parte da engenharia tinha adotado IA do seu próprio jeito.

Isso cria um problema que só aparece depois. Cada pessoa usando IA de um jeito diferente significa contexto diferente, especificação diferente, tamanho de PR diferente e nenhuma forma de comparar o que funciona. A adoção estava resolvida; a forma de trabalhar, não.

Por isso, em setembro, o discurso inverteu. Escrevi na época, num canal interno, que a gente sabia desde o começo que o harness ia ser impositivo, que deixá-lo opcional no primeiro momento tinha sido uma escolha consciente, e que agora era hora de inverter: **o harness passa a ser o formato de uso para a grande maioria dos casos da Creditas. Não é mudança de rota, é a segunda fase do mesmo plano.** A partir de 28 de setembro, ele passou a ser obrigatório para todo PR novo.

## O que os números mostram, e o que eles não mostram

Aqui é onde a maior parte dos relatos de adoção de IA fica otimista demais, então vou separar o que é medido do que é sugerido.

**O que é medido:**

- **Mais de 90% dos PRs mergeados têm participação de IA** desde agosto. A classificação é determinística e vem do merge, não de autodeclaração.
- **No piloto de refinamento de um time, preparar um card saiu de quatro a cinco horas para 20 a 30 minutos**, usando a investigação, o plano e o criador de issues.
- **Em times que adotaram o fluxo completo, entre 90% e 100% do trabalho, de card a PR, passou a ser feito com IA.**

**O que é sugerido, mas não provado:**

- Quem usa o harness tem cerca de **duas vezes mais PRs**, e a proporção de PRs de correção é de **21% com harness contra 28% sem**. São dois meses de dado e uma correlação: os times que adotaram primeiro são times de produto, que já entregam mais PRs. Apresentamos assim internamente, e é assim que vale ler.
- O lead time médio da empresa caiu de 39,1 para 30,8 horas comparando o ano até novembro de 2025 com o semestre seguinte. Uma queda de 21%. Mas essa janela é anterior ao harness, mistura Copilot e o começo do Claude Code, e não isola a causa. **Em julho, olhando de perto, o impacto do harness no lead time dos times ainda não era expressivo**, e em agosto e setembro o número de PRs por pessoa estabilizou.

**E duas armadilhas que cometemos:**

A primeira: por um tempo, o próprio harness aplicava o rótulo de IA nos PRs por conta própria, quase sempre e errando. Isso inflava o percentual de adoção, e nada acusava. Não dava erro, dava um número maior. Corrigimos para que haja uma fonte só para cada rótulo.

A segunda: a primeira versão da métrica de retrabalho estava errada. Em squash e rebase, o PR acabava comparado com ele mesmo, e o que ele acabara de escrever aparecia como retrabalho. Corrigimos o cálculo, renomeamos para code churn, que é o nome do que o cálculo de fato mede, e não plotamos a série antiga junto com a nova.

**Velocidade sozinha não é resultado.** Toda métrica de velocidade precisa de uma de qualidade andando ao lado dela, e a de qualidade precisa estar certa antes de alguém comemorar.

## O gargalo saiu do código

Se eu tivesse que escolher uma frase para resumir 2026 na engenharia da Creditas, seria uma que eu disse numa reunião em julho: **a IA cria o código em duas horas, e o PR leva dois dias para chegar em produção.** Código parado é código que está se deteriorando.

Esse é o efeito de segunda ordem que quase ninguém antecipa. Quando escrever fica barato, todo o resto vira gargalo:

- **A revisão.** Um time contou, num evento interno, que no segundo dia de uso intenso cada pessoa tinha aberto dezenas de PRs com milhares de linhas e dezenas de arquivos. O review virou carimbo. Uma pessoa revisando um PR de duas mil linhas não está revisando, está aprovando.
- **O teste em ambiente de stage**, que continuava manual em muitos times.
- **O rollback**, que sem automação faz todo mundo ter medo de colocar mais coisa em produção.

A resposta a isso não é pedir para a IA produzir menos. É mudar o formato do que ela produz e de como se revisa. Daí os PRs empilhados, que quebram uma implementação grande em cinco ou seis PRs revisáveis. Daí a especificação feita antes, que dá ao revisor um contrato para conferir. E daí os agentes que reagem sozinhos a comentário de review e a CI vermelho, para que a pessoa revise decisão e não formatação.

Vi o mesmo padrão no agente de manutenção que roda fora da máquina das pessoas, o [Zelador](LINK_ARTIGO_ZELADOR). O tempo entre a revisão e o merge dos PRs dele ficou seis vezes acima do de um PR comum. **A geração deixou de ser o limite; a revisão virou o limite.** É por isso que a expansão dele é decidida por squad, junto com quem vai revisar, e não por repositório.

## A mudança de paradigma: de executar para especificar e revisar

Tudo isso converge numa mudança de papel que é o centro do que estamos impulsionando.

**Antes, a pessoa desenvolvedora era principalmente quem executa.** Recebia um card, estimava, escrevia o código, abria o PR. A IA, quando existia, era um autocomplete mais esperto.

**Agora, o trabalho que mais importa está nas duas pontas.** Na ponta de entrada, entender o problema e escrevê-lo como especificação, com critérios de aceite e cenários claros o bastante para que um agente execute sem adivinhar. Na ponta de saída, julgar se o que foi entregue cumpre o contrato, se é seguro, se a arquitetura faz sentido. No meio, orquestrar os agentes que executam.

Isso parece abstrato até mexer em coisas muito concretas do processo. Duas perguntas começaram a aparecer em reuniões que antes não apareciam:

> Faz sentido estimar o tamanho do esforço pensando na capacidade humana, se quem vai fazer é o agente?

E a outra, que eu levei a um comitê de liderança em setembro: se a especificação passou a ser o artefato central, **a user story como camada intermediária continua fazendo sentido?** Minha posição é que ela virou uma camada burocrática que a IA tornou dispensável, e que vale repensarmos a forma de trabalhar a partir disso, não só a ferramenta.

O passo seguinte já está acontecendo: agentes autônomos que não rodam no notebook de ninguém. No modelo atual, o fluxo do harness roda na máquina da pessoa e precisa ser iniciado por ela. Os agentes autônomos rodam fora, a partir de sinais que já existem na empresa, e entregam o PR pronto para revisão. São formas complementares, e a segunda só funciona porque a primeira ensinou a engenharia a especificar e a revisar trabalho de máquina.

## O que ainda não funciona

Seria desonesto terminar sem a lista do que está ruim, e ela não é curta.

**O andaime tem custo.** Orquestração tem preço em token e em tempo. Numa mudança de duas linhas, uma pessoa mediu cerca de uma hora e meia passando pelo fluxo completo contra dez a quinze minutos à mão. Em troca, o fluxo encontrou um teste ausente e um risco de rollback, então a conta não é trivial. Mas com modelos de fronteira cada vez mais capazes, **parte da orquestração que ajudava há seis meses passa a atrapalhar**, e isso precisa ser medido e podado continuamente, não defendido por inércia. Estamos comparando o harness com alternativas mais enxutas justamente por isso.

**A obrigatoriedade tem custo humano.** Parte das pessoas sente que o fluxo foi imposto, e algumas descrevem a sensação de só apertar botões. Isso não se resolve com mais comunicação. Resolve-se com o fluxo de fato economizando tempo de quem o usa, e com canal de feedback que alguém leia e responda.

**A rastreabilidade é frágil.** Um PR aberto à mão, fora do fluxo, sai sem os trailers e sem rótulo, e a adoção real fica subdimensionada. Hoje um hook bloqueia esse caminho, mas a lição é que medição que depende de todo mundo seguir o caminho feliz mede o caminho feliz.

**E o valor de negócio ainda não está provado.** Mais PRs não é resultado. A pergunta que um colega fez em julho continua sendo a certa: estamos usando IA, e daí? Qual valor isso gera? Medir isso é trimestral, agregado e difícil, e é a próxima parte do trabalho.

## Conclusão

A Creditas não escalou IA na engenharia porque trocou o Copilot pelo Claude Code. As duas ferramentas continuam convivendo. Escalou porque, em março, a pergunta deixou de ser qual ferramenta dar para as pessoas e passou a ser como a engenharia trabalha quando o agente escreve a maior parte do código.

As respostas que encontramos até aqui são estas: começar por um time que vai ao extremo, transformar o jeito dele num fluxo padronizado e rastreável, deixar opcional enquanto o objetivo é adoção e tornar obrigatório quando o objetivo passa a ser consistência, medir com uma fonte só e corrigir a métrica quando ela estiver errada.

E, principalmente, aceitar que o gargalo vai mudar de lugar. Quem escala geração sem escalar especificação e revisão só aumenta a fila.

O código ficou barato. O julgamento continua caro.

---

## Notas de produção

### O que é decisão dele (gate 1)

O artigo nomeia empresa, ferramentas, serviços internos e números internos. Nada está
mascarado, seguindo a decisão de 16/09. O que precisa de decisão dele, peça por peça:

| Item | Custo de manter | Onde está |
|---|---|---|
| **Percentuais de adoção** (65% → 86% → 90–92%) | Número interno de dashboard. Já saiu em All Hands, mas não em público | § Opcional primeiro |
| **Uso do harness em 20–33%** e a obrigatoriedade desde 28/09 | Expõe que a ferramenta da empresa teve adoção baixa e virou obrigatória. É o ponto mais sensível para a RP | § Opcional primeiro |
| **Lead time 39,1h → 30,8h (−21%)** | Saiu de análise dele, citada pelo Ricardo no comitê em 13/05 | § Números |
| **2x PRs e 21% × 28% de correção** | Apresentado pelo Daniel no All Hands de 23/09 com a ressalva de correlação, mantida no texto | § Números |
| **§ O que ainda não funciona**: andaime caro e obrigatoriedade com custo humano | **É a posição dele contra o harness**, até 21/09 só em DM (*"evito comentar muito na direção contrária"*). Em 21/09 ele já disse no AF-SD Planning que *"o excesso de orquestração… está gerando mais problemas do que benefício"*. Publicar isso é tornar pública uma crítica à ferramenta oficial. Escrevi no tom mais construtivo possível. Cortar ou manter é dele | § O que ainda não funciona |
| **"sensação de só apertar botões"** | Vem de conversa 1:1 com o Daniel (25/09). Sem nome, mas reconhecível internamente | idem |
| **Custo**: US$ 49 mil/mês, 715 licenças, 16 bi de tokens (maio) | **Deixado de fora de propósito.** É o número que a RP mais provavelmente cortaria, e o artigo fica de pé sem ele | — |

**Nenhum nome de pessoa no corpo.** As citações de colegas viraram "um colega", "uma
pessoa", "um time". Nome próprio exige autorização individual.

### Números a conferir antes de publicar (gate 2)

1. **Lead time −21%** (39,1h → 30,8h, nov/24–nov/25 contra dez/25–mai/26) — confirmar
   que o recorte e a fonte estão certos. Veio do Slack, na leitura do Ricardo sobre a análise dele.
2. **"cerca de 200 licenças na primeira rodada"** — na transcrição de 07/04 a frase sai
   cortada ("200 licenças para rodar essa po…"). Pode ser POC.
3. **~85% de código por IA no squad C2C** — vem de ata do Notion traduzida para o
   espanhol, sem identificar quem fala.
4. **"Copilot liberado havia meses"** — em 17/03 ele disse "mais de seis meses" numa
   reunião e "um ano" em outra, as duas só em resumo do Gemini. O texto evita o número.
5. **Datas do Copilot em 2025** (piloto em 07/03/2025 com 100 licenças em rodízio,
   Copilot Agent em 07/2025, CLI em 12/2025) — Slack `#tech-ia-code-assist` e
   `#benefits-engineering`.

### Links a preencher

- `LINK_POST_MEDIR_AI` — o post #3 de métricas ainda está como rascunho no cofre
  (`2026-10-06_medir-ai-em-engenharia.md`). Se ele não sair antes, a frase do link sai inteira.
- `LINK_ARTIGO_ZELADOR` — `https://www.linkedin.com/pulse/o-zelador-como-creditas-colocou-um-agente-de-ia-para-cuidar-saraiva-8bxrf/`

### Sobreposição com peças existentes

- **O post #3 (medir IA)** conta a correção do code churn e a label contaminada em
  detalhe. Aqui as duas aparecem em um parágrafo cada, como armadilha. Se o post sair
  antes, o artigo cita e encurta; se sair depois, o post vira o aprofundamento.
- **O Zelador** aparece só como evidência do gargalo de revisão, com link.

### O que ficou de fora de propósito

- A disputa sobre o OpenCode e a postura da Anthropic (19/02) — opinião sobre fornecedor.
- A negociação com outro fornecedor de modelo como alternativa ao Claude (set/26) — comercial, não é dele.
- O harness de design (Figma → PR) — é outra frente, e abriria um segundo artigo.
- Shadow AI corporativo (~2.000 pessoas) — fora do escopo de engenharia.

### Calibração

~3.300 palavras, 10 H2, abaixo do corpus de referência (~4.200) e acima do Zelador
(~2.600), que é o modelo de registro: "para", primeira pessoa, sem "você" imperativo.
Travessão evitado no corpo. Faltam os links externos que o corpus pede (~22); este
artigo é de experiência interna, então a maior parte dos recibos é interna e não linkável.

### Próximos passos no fluxo

1. Criar a tarefa `area:conteudo --formato artigo` e o Google Doc na máquina dele
   (`tarefas.py add … --formato artigo`), colar este corpo no Doc e apagar o rascunho
   daqui quando a cópia publicada entrar no estágio 8.
2. Gates 3 e 4 com ele, depois aval da RP.
3. Post de LinkedIn derivado, com a tarefa ligada a esta.
