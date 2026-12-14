---
name: "PullRequestAnalyzer: dois anos padronizando pull request, e o que isso devolveu em métrica"
tipo: artigo
plataforma: [linkedin, medium, site-pessoal]
pilar: creditas
pergunta: "Por que construímos uma aplicação para validar pull request, como ela funciona, e o que dois anos de dado padronizado devolveram?"
fonte: "repo do PullRequestAnalyzer (metadados, docs e histórico de commits lidos em 16/10/2026), [[fonte-metricas-ai-creditas]], memory/trabalho/carreira/performance-pessoal.md, reuniões Gemini de 2026-05 a 2026-09"
data_alvo: ""
status: rascunho
aval: "RP Creditas — obrigatório (pilar Creditas, números internos no corpo)"
tarefa: "#113"
documento: "https://docs.google.com/document/d/1vh1IHw5EgvvA--W0QLq-g-dl1Q3ia2VYIQoWS88oKMs/edit"
documento_conta: "corporativa (aurelio.saraiva@creditas.com.br) — decisão dele em 16/10, contra o default da Fase 13.1"
gates: "1 pendente (decisões dele, ver notas) · 2 pendente (números a conferir) · 3 rascunho · 4 rascunho"
ponte_para: "[[2026-10-15_ia-na-engenharia-creditas]]"
---

> **O rascunho de trabalho é o [Google Doc na conta Creditas](https://docs.google.com/document/d/1vh1IHw5EgvvA--W0QLq-g-dl1Q3ia2VYIQoWS88oKMs/edit), tarefa `#113`.** Esta cópia
> no cofre tem o corpo mais as *Notas de produção*, que ficaram fora do Doc de propósito:
> as decisões pendentes vivem no corpo da issue. Edição feita no Doc precisa voltar para cá
> antes de fechar a tarefa.
>
> **O Doc agora é editado no lugar.** Até 16/10 cada revisão nascia um documento novo,
> porque o conector do Drive cria arquivo e só mexe em metadado. Com o conector do Google
> Docs autenticado na conta Creditas, `update_doc` dá acesso ao `documents.batchUpdate`
> inteiro. Os quatro documentos anteriores estão renomeados com `[descartar]` e são dele
> para apagar.

Em maio de 2024 criamos na Creditas uma aplicação chamada PullRequestAnalyzer. A descrição escrita naquele dia continua valendo: uma ferramenta que analisa pull requests e estabelece um padrão mínimo.

Os PRs chegavam sem descrição, sem ticket vinculado e sem critério de quem precisava aprovar, então eram revisados por quem estivesse online. Cada time tinha o próprio combinado, e o combinado vivia numa página de Confluence que ninguém relia. Quando era preciso reconstruir quem autorizou determinada mudança em produção, a resposta estava espalhada entre a memória de quem participou e uma conversa de Slack que ninguém acha.

Dois anos e meio depois, essa aplicação é a fonte de praticamente tudo que a empresa sabe sobre o próprio fluxo de engenharia: volume, tempo de ciclo, cobertura de revisão, natureza do trabalho, proveniência do código.

**Padronizar o pull request era um objetivo de governança, e o que ele produziu de mais útil foi dado.** As duas coisas acabaram sendo a mesma peça porque acontecem no mesmo instante, e isso não estava no plano.

## Por que o pull request, e não o ticket

A primeira tentativa de resolver esse tipo de problema costuma ser no Jira: criar um formulário, exigir campo, aprovar por fluxo. Foi a proposta que circulou aqui também, e ela tem a vantagem de não exigir código nenhum.

Descartamos por dois motivos.

O primeiro é adesão. No formulário a pessoa declara o que fez; no pull request ela faz. Preencher o formulário depois do trabalho pronto é trabalho duplicado, então ele chega vazio ou desatualizado.

O segundo é que **o pull request é o único ponto do fluxo pelo qual tudo passa obrigatoriamente**. Um ruleset de organização impede commit direto na branch default. Se a validação mora ali, não existe caminho alternativo. Qualquer outro lugar exigiria confiar que as pessoas também vão passar por ele.

Isso também definiu o escopo: o PullRequestAnalyzer só olha para o PR que entra na branch default. Times com fluxos diferentes continuam cabendo, cada um medido no momento em que integra o código que vai para produção.

## Como funciona

Não é plataforma de dados. É um webhook com regras.

Uma aplicação em TypeScript roda como GitHub App instalada nas organizações. Quando um pull request é aberto ou atualizado, o evento cai numa fila interna, e um conjunto de validadores roda em cima daquele PR. Cada validador publica um check run no GitHub com o próprio resultado, e a aplicação deixa um comentário único no PR dizendo o que passou e o que falta.

**Nenhum validador impede um merge.** A aplicação só reporta. Quem bloqueia é o GitHub, através de rulesets de organização que promovem determinados checks a obrigatórios.

Separar as duas peças permite ligar a régua muito antes de ligar a tranca.

Quando passamos a exigir o `CODEOWNERS` em todo repositório, por exemplo, a validação já apontava a ausência do arquivo sem travar nada, porque o ruleset não estava ativo. Os times viam a falha, entendiam o que faltava, e sabiam a data em que aquilo passaria a bloquear. Sem esse período, a regra chega como bloqueio inesperado, e quem descobre no PR pronto tem razão em reclamar.

## O que ele verifica, em três grupos

São mais de vinte validações hoje.

**Template.** Título em formato conhecido, seguindo Conventional Commits, o que dá de graça a classificação por tipo de mudança. Descrição com as seções obrigatórias do template preenchidas. Ticket vinculado, quando se aplica. Tamanho classificado por faixas de linhas alteradas.

A validação da descrição é a que exigiu mais cuidado. As seções do template são delimitadas por marcadores em comentário de markdown, e o conteúdo precisa existir entre eles. Se alguém apaga os marcadores para escapar da exigência, o PR continua bloqueado, porque a obrigatoriedade é verificada contra o template que está na branch default, não contra o que sobrou no corpo do PR. **Se dá para escapar apagando o marcador, a validação é decorativa.**

**Natureza do trabalho.** Uma classificação que a aplicação não consegue inferir e por isso é declarada por quem abre o PR: planejado, não planejado ou emergencial. Cada uma puxa exigências diferentes. Planejado cobra o vínculo com um item de board. Não planejado cobra aprovação da liderança técnica da tribo. Emergencial dispensa as duas e cobra outras, entre elas um registro de incidente e um prefixo de título que declare a natureza da mudança.

A exceção, aqui, troca um conjunto de exigências por outro em vez de suspender todas. E porque exceção sem fricção vira hábito, existe uma validação que remove a categoria emergencial quando o PR não cumpre os critérios, restaura a categoria anterior e comenta explicando o que faltou.

**Saúde do repositório.** Com o tempo, o conjunto deixou de ser só sobre o PR e passou a ser sobre o repositório que o recebe: `CODEOWNERS` presente, `catalog-info.yaml` válido e com dono resolvido, as dependências que esse arquivo declara batendo com os componentes que o serviço de fato chama, pipeline de CI/CD no padrão, configurações de observabilidade dentro do teto de custo acordado.

Nem toda validação bloqueia: algumas só comentam, outras falham sem travar, e um subconjunto virou check obrigatório.

O `catalog-info.yaml`, que é o arquivo de catálogo do Backstage, é o que resolve o dono: o campo de ownership dele vira a tribo no registro de métricas. **Sem ownership resolvido, nenhum número pode ser cortado por time**, e é o corte por time que torna a métrica acionável.

## A segunda função, que ninguém pediu

Dois meses depois do primeiro commit, em julho de 2024, entrou um módulo pequeno que faz uma coisa só: quando um PR é mergeado, ele monta um registro com o ciclo de vida daquele pull request e publica num tópico de Kafka, que desemboca no data lake.

O registro carrega identificação (organização, repositório, número, ticket, tribo), classificação (tamanho, tipo, categoria do trabalho, labels), seis marcos de tempo em minutos (do primeiro commit até a abertura, até a primeira revisão e até o merge, e as combinações entre eles), as pessoas envolvidas como autor, revisor e quem mergeou, e o tamanho do diff.

A intenção original era rastreabilidade: responder quem aprovou o quê, quando, e com qual alçada.

O que tornou isso valioso não foi o schema. Foi a posição. **A aplicação que valida o pull request é a única peça do sistema que, no instante do merge, conhece tudo sobre ele ao mesmo tempo:** o diff, o template preenchido, as labels, os aprovadores, o ticket e o dono resolvido pelo catálogo. Um coletor construído depois, por fora, reconstruiria parte desse contexto e inventaria o resto, porque alguns desses pedaços não são recuperáveis retroativamente.

O consumo veio bem depois da coleta. O evento é publicado desde 2024, e foi no começo de 2026 que ele passou a ser usado de forma massiva, como fonte primária das métricas de engenharia. Montar essa camada levou semanas, e só foi rápido assim porque o dado bruto já estava padronizado na origem.

## O que dois anos devolveram

Com a série de pé, a engenharia passou a responder com dado perguntas que antes eram respondidas por impressão.

**Cobertura de revisão.** Saiu de cerca de 85% para cerca de 95% dos PRs mergeados com pelo menos uma aprovação. É a métrica mais direta de governança, e a mais barata de acompanhar.

**Profundidade da revisão.** Comentários por pull request foram de 1,4 para 4,25. Não dá para ler isso como qualidade maior sem mais evidência, mas dá para afirmar que a revisão deixou de ser carimbo.

**Onde o tempo é gasto.** O tempo entre abertura e merge subiu, e quebrando a fase em duas o quadro se inverte: abertura até a primeira revisão piorou, revisão até merge melhorou. **Não é a revisão que está lenta. É a fila.** Sem a quebra por fase, a conclusão natural seria cobrar velocidade de quem revisa, que é exatamente a pessoa errada.

**Natureza do trabalho.** A classificação declarada virou série. Trabalho não planejado se mantém estável em torno de 15% do volume, e as interrupções se concentram: no último trimestre, quatro tribos responderam por 63% delas com menos de 25% do volume total de PRs. Isso é uma conversa de alocação que não existia antes, e que não teria como existir, porque ninguém tinha como separar interrupção de trabalho planejado sem perguntar time a time.

**Proveniência do código.** Desde 2026 o mesmo registro carrega labels que indicam se houve participação de IA no pull request, aplicadas por regra a partir dos sinais nos commits. É o que permite dizer hoje que mais de 90% dos PRs mergeados têm alguma participação de IA, e comparar tempo de ciclo e tamanho de PR entre trabalho assistido e trabalho autônomo. **Essa comparação só existe porque o fluxo já estava instrumentado quando os agentes chegaram.** Quem instrumentar agora não tem com o que comparar.

## A métrica que estava errada

Nossa medida de retrabalho comparava as linhas do PR contra os commits recentes da branch default, excluindo os commits do próprio PR. Em squash e em rebase, o commit que entra na default recebe um identificador novo, que não estava na lista de exclusão. O PR acabava comparado consigo mesmo, e o que ele tinha acabado de escrever aparecia como retrabalho.

O número dizia mais sobre a estratégia de merge do repositório do que sobre o código.

A correção ancorou a idade de cada linha em blame contra o merge base real do PR, com janela fixa contada a partir da data de merge, e o denominador virou o total de linhas tocadas. Arquivos gerados saíram dos dois lados da conta. Os valores de antes e de depois não são comparáveis, e optamos por não plotar as duas séries no mesmo gráfico.

**Um número errado é pior que número nenhum, porque alguém decide com ele.**

## Conclusão

O PullRequestAnalyzer não nasceu como projeto de dados. Nasceu para resolver um problema de padronização, num lugar específico do fluxo, com uma regra de cada vez.

A série de métricas apareceu como efeito colateral de validar no instante certo. Dois anos depois, é ela que sustenta quase toda conversa sobre engenharia aqui, incluindo a de produtividade com agentes de IA, que é o assunto do próximo texto.

Para quem está no começo disso: escolha o ponto obrigatório do fluxo e instrumente ali, antes de precisar do número. Depois que alguém já está esperando o gráfico, instrumentar vira projeto.

Governança chata, feita cedo, é o que permite fazer pergunta difícil depois.

---

*Este é o primeiro de dois textos. O segundo conta o que a Creditas fez depois que esses números passaram a existir: [LINK_ARTIGO_IA_ENGENHARIA].*

---

## Notas de produção

### O que mudou na revisão de 16/10 (pedido dele)

| Pedido | O que foi feito |
|---|---|
| Não expor como damos bypass | Seção do bypass removida. Sobrou um parágrafo sobre a categoria emergencial trocar exigências, sem mecanismo, sem matriz de aprovação, sem nome de projeto de incidente, sem menção ao regulador |
| Remover `skipped` e merge queue | Removidos. Eram detalhe de implementação sem leitor |
| Não ser catálogo de regras | As sete linhas de tabela viraram três grupos em prosa: forma do PR, natureza do trabalho, saúde do repositório |
| Reorientar para como e por que implementamos, funcionamento básico e o que colhemos | Novo eixo. Entraram as seções *Por que o pull request*, *Como funciona* e *O que dois anos devolveram* |
| **Cortar *O que faríamos diferente*** (16/10) | *"irrelevante, itens sem impacto para público externo"*. Os três itens eram redundantes com o corpo (a régua antes da tranca já está em *Como funciona*; a definição de métrica como código já está em *Dois números*) e o do catálogo de serviços era detalhe de plataforma interna. A recomendação prática sobrevive na conclusão |
| IA citada, não explicada | Reduzida a um bloco dentro das métricas, sem o algoritmo de classificação. O detalhe fica para o post #3 |
| Nome do projeto | **PullRequestAnalyzer** em todo o texto. O slug do repositório não aparece |
| Sem "merecem ser ditas em voz alta" | Removida, junto de outras aberturas que anunciam o que vem: *"agora o ponto da tese"*, *"esta é a parte que mais me interessa"*, *"se eu tivesse que reduzir a três recomendações"*, *"minha tese:"*. A tese segue explícita, sem rótulo |
| **Terceira passada**, sobre *"…onde a informação se perde, e ela não se perde por má vontade: se perde porque…"* | Repetição de termo para criar ritmo. Virou item em `voz.md`, com a fronteira contra o *"não é X, é Y"* que ele usa e aprova. Saíram seis frases construídas por simetria, entre elas *"vira fila no suporte, e vira a sensação"*, *"sem ownership não existe número, e sem número não existe conversa"* e *"barata quando ninguém depende dela e cara quando alguém já espera o gráfico"* |
| **Segunda passada no mesmo padrão**, sobre *"O problema era banal."* | A regra é maior do que parecia e virou três itens em `voz.md`: não anunciar, **não qualificar antes de mostrar** e **não comentar o próprio texto**. Saíram nesta rodada: *"O problema era banal"*, *"a arquitetura é modesta de propósito"*, *"a parte que mais gera engano é a seguinte"*, *"esta é a que mudou decisão"*, *"vale a ressalva de honestidade"*, *"a que mais importa para o resto deste texto"*, *"não vou entrar no mecanismo aqui, porque merece um texto próprio"*, *"este texto conta como…"*, *"três coisas, com o benefício de dois anos"*, *"se há uma recomendação"* |

### A rodada de 15 comentários no Doc (16/10)

Primeira revisão feita por ele no documento, lida com `includeComments`. O que cada
comentário mudou:

| Comentário | O que foi feito |
|---|---|
| *"rever tudo, quase tudo é irrelevante"*, na seção **Dois números que estavam errados** | Virou **A métrica que estava errada**, com um erro só, em 4 parágrafos. O caso da label aplicada por duas fontes saiu inteiro |
| *"irrelevante e confuso"*, no parágrafo da label contaminada | idem acima |
| *"não conversamos com outras empresas"* | Saiu a frase *"É o que outras organizações entendem errado quando contamos como funciona"* |
| *"dono sempre tem, já que é o autor do PR"* | O problema de abertura virou *"sem critério de quem precisava aprovar"* |
| *"pode trazer outro exemplo melhor"*, no rollout de workflows de CI/CD | Trocado pelo `CODEOWNERS`, que qualquer leitor entende sem contexto Creditas |
| *"não fale do backfill, não faz parte"* | Saíram as duas menções: os 251.503 PRs e a ressalva de 2016 na cobertura de revisão |
| *"citar catalog-info.yaml já que usamos backstage.io"* e *"pode citar levemente que o catálogo é backstage.io"* | Os dois pontos agora nomeiam `catalog-info.yaml` e o Backstage |
| *"não gosto dessa expressão"*, em *a diferença é deliberada* | Reescrito sem a expressão |
| *"já existia há algum tempo; este ano passou a ser massivamente usado como fonte primária"* | Corrigido o fato: o evento é de 2024, o uso massivo como fonte primária começou em 2026. A frase anterior dizia que a camada analítica *começa* em 2026 |
| *"deixar mais claro"*, nas dependências | Agora diz que são as dependências declaradas no `catalog-info.yaml` contra os componentes que o serviço de fato chama |
| *"trocar em todo local por branch default"* | 4 ocorrências de *branch padrão* / *branch principal* trocadas |
| *"Template"*, no grupo **Forma do pull request** | Grupo renomeado |
| *"CODEOWNERS"*, em *arquivo de donos de código* | Usa o nome do arquivo |
| *"me parece confuso"*, em trunk-based × branch de staging | Encurtado para *"cada um medido no momento em que integra o código que vai para produção"* |

**Uma decisão minha dentro do pedido dele:** em *"rever tudo, quase tudo é irrelevante"*,
mantive o erro do cálculo de retrabalho em vez de cortar a seção toda. A armadilha é
concreta e transferível (squash e rebase mudam o identificador do commit, e o PR passa a
ser comparado consigo mesmo), e é a única parte do artigo que mostra o sistema errando.
**Se ainda parecer irrelevante, a seção sai e o artigo fecha em 6 H2.**

### O que é decisão dele (gate 1)

| Item | Custo de manter | Onde está |
|---|---|---|
| **Nome do projeto e descrição do que ele valida** | Descreve controle interno com precisão. Decidido por ele: mantém | Todo o texto |
| **Cobertura de revisão 85% → 95%, comentários 1,4 → 4,25** | Números internos de dashboard | § O que dois anos devolveram |
| **Backfill de 251.503 PRs** | Revela o volume de engenharia da empresa desde 2017 | idem |
| **Não planejado em ~15%, e as 4 tribos com 63% das interrupções** | Expõe distribuição interna de interrupção. Sem nomear tribo | idem |
| **"mais de 90% dos PRs com participação de IA"** | Mesmo número do artigo de 15/10 | idem |
| **As duas correções de métrica** | Admite em público que um número esteve inflado por um período | § Dois números |
| **§ O que faríamos diferente** | Crítica à própria execução. É o tipo de coisa que dá credibilidade ao texto e desconforta quem prefere release note | § O que faríamos |

Nenhum nome de pessoa no corpo.

### Números a conferir antes de publicar (gate 2)

1. **Cobertura de revisão (85% → 95%) e comentários por PR (1,4 → 4,25)** — vêm da análise de performance pessoal, que cita o artefato `pull-request-metrics-timeline.html`. Confirmar a janela exata de cada ponta.
2. **Abertura→review piorou, review→merge melhorou** — os valores medidos eram 26,2h → 35,4h e 13,1h → 10,6h. O texto não cita os números, só a direção. **Decidir se entram**, porque a frase fica mais forte com eles.
3. **Não planejado em ~15,3% e as 4 tribos com 63% das interrupções** — trimestre jul–set/26.
4. **Backfill de 251.503 PRs, jan/2017 a set/2026.**
5. **Datas** (criação em maio/2024, módulo de métricas em julho/2024) — lidas da API do GitHub em 16/10/2026. O texto usa só mês e ano, de propósito.
6. **"mais de vinte validações"** — conservador contra o que existe no repositório hoje.

### A ponte com o outro artigo

Escrito como primeira metade de [[2026-10-15_ia-na-engenharia-creditas]].

| | Este artigo | O seguinte |
|---|---|---|
| Assunto | Como padronizamos o PR, e o que a série devolveu | O que mudou no modelo de operação com agentes |
| Período | maio/2024 → 2026 | março/2026 → setembro/2026 |
| Termina em | "não é a revisão que está lenta, é a fila" | o gargalo pós-código, e o que fizemos com ele |

**Duas edições pendentes no artigo de 15/10, se este sair primeiro:** o placeholder
`LINK_POST_MEDIR_AI` passa a apontar para cá, e o parágrafo das duas armadilhas pode
encurtar para uma linha com link.

### O que ficou de fora de propósito

- **O mecanismo de bypass de merge durante incidente** e tudo que o cerca. Decisão dele em
  16/10. **Não reintroduzir numa revisão futura**: descrever em público como se contorna o
  próprio controle de mudança é exposição sem ganho argumentativo.
- O conteúdo de `skipped` e merge queue: detalhe de implementação sem leitor.
- O algoritmo de classificação de proveniência de IA (limiar de volume, descarte de merge
  commit, exclusão de lockfile). É o post #3.
- O nome do GitHub App e o inventário de permissões dele.
- A integração com a organização do banco parceiro, e o custo em licenças e tokens.

### Calibração

~1.950 palavras, 7 H2, abaixo da média do corpus de referência (~4.200) e do Zelador
(~2.600). Perdeu ~1.400 palavras ao longo das revisões de 16/10: detalhamento de regra,
a seção de bypass e a de *O que faríamos diferente*.

**O Doc está formatado para aproximar do artigo do LinkedIn:** Source Sans Pro, título em
26pt, H2 em 17pt com respiro acima, corpo em 12pt com entrelinha 1,58 e espaço entre
parágrafos. Sem tabela no corpo, que o editor de artigo do LinkedIn não suporta. Zero travessão no corpo. Sem "você" imperativo, autoria no plural,
opinião em primeira pessoa do singular, zero emoji. Sem aberturas que anunciam o que vem.

**Links externos: 0.** Caiu de 3 na versão anterior porque as referências a Kubernetes e
rulesets saíram junto com o detalhamento. Candidatos, se valer: Conventional Commits,
documentação de rulesets do GitHub, Backstage.

### Próximos passos no fluxo

1. Resolver os itens do gate 2 e as decisões do gate 1.
2. Gates 3 e 4 com ele, depois aval da RP.
3. Decidir a ordem de publicação contra o artigo de 15/10 e o post #3.
