# MEMORY.md — pessoal

_Fatos pessoais e finanças. Escrito só pela reflexão da conta P; lido pelas
duas contas. A parte comum está em [[memory/MEMORY|memory/MEMORY.md]]._

> Entra inteiro no contexto das sessões da conta P, e em resumo (só os títulos) nas da conta T.
> Mantenha abaixo de 300 linhas, consolidando em vez de acrescentar.

## Pessoal — Fatos

_(Coisas da vida que valem lembrar e não cabem em outro lugar.)_

- **Comprou um apartamento na planta em Florianópolis** — Vergê Campeche, unidade 201-B2, com
  [[camila-ferreira]] (os dois compradores, comunhão parcial). Contrato de 18/08/2025, entrega
  prevista 01/12/2028. [[verge-campeche]]. (2026-09-14)
- **Tem uma filha, [[sofia-saraiva-pedrosa]]**, nascida em 2025 ou 2026, na Escola
  Infantil La Aurora 2 (Valência). **Quem coordena a agenda familiar é a
  [[camila-ferreira]]** — compromisso de família chega ao calendário dele como
  convite emitido por ela, não como evento criado por ele. Um briefing que assuma
  o contrário atribui a origem errada. (2026-09-14)
- **Está cursando um Máster em IA na Universidad Europea, e o TFM é o único compromisso pessoal
  com prazo formal** — orientação de Jorge Moratalla Collado, entrega intermediária qualificada em
  27/06/2026, convocatória de defesa anunciada em 12/09/2026, **entregas em set/out de 2026**. Ele
  compara RAG contra grafo de conhecimento, e o achado não é o que o título sugere: em 2.160
  respostas medidas, **a escolha do modelo gerador pesa mais na qualidade do que a estratégia de
  recuperação** — o grafo só vence com significância em 1 dos 3 modelos, e o painel de juízes
  prefere RAG nos 3. **O documento tem quatro abas e a V5 é a corrente**; ler sem escolher a aba
  devolve a `v2`, rascunho com `TODO`. [[master-ia-universidad-europea]],
  [[tfm-chatbot-arquitetura]]. (2026-09-14, atual. 2026-09-15)
- **Ele vai publicar um post por semana no LinkedIn, e o conteúdo da Creditas já está alinhado com
  a RP** ([[deise-santos]]). Quatro pilares em rotação — TFM, Creditas, ofício de construir agente,
  decisão arquitetural. **O aval da RP é por peça, não por programa**, e número interno não se
  inventa: na dúvida publica-se o método, não a cifra. [[plano-linkedin]]. (2026-09-15)
  **São três canais, não dois:** LinkedIn, Medium e o site pessoal
  `aureliosaraiva.github.io` (Jekyll, clonado em `~/projects/`). O site é o **destino
  final** — o post sai nas duas plataformas e só então é arquivado lá, com a linha de
  crédito à publicação original. [[site-pessoal]]. (2026-10-07)
- **`Els Doctors` é uma falla de Valência, não uma associação médica.** O nome e o
  domínio sugerem saúde; o secretário abre a ata com "Buenas tardes falleros".
  Classificar como saúde manda vida associativa para a pasta errada. (2026-09-14)
- **Um domínio de terceiro segue registrado no CPF dele** — `lequipmodelfloripa.com.br`,
  do Cleber K. Azevedo. A transferência é tentada desde 2022; em maio/2026 ele disse
  que assinaria pelo Gov.br, e **nada confirma que fechou**. [[lequip-dominio]]. (2026-09-14)

## Pessoal — Finanças

_(Só agregado e categoria. **Nunca** número de conta, cartão ou credencial.)_

- **A planilha "Valencia Cuentas" não tem dado de 2026.** O bloco do ano corrente é duplicata
  célula a célula do de 2025 — confirmado por ele. Número lido de lá hoje é 2025 com cara de agora,
  e **erra sem errar nada visível**. [[planilha-cuentas]]. (2026-09-14)
- **O maior compromisso financeiro aberto é o financiamento do apartamento** — R$ 1,11 mi
  corrigido, vencimento **30/12/2028**, responsabilidade dele contratar. Corrigido por CUB-SC
  até a conclusão da obra, e **entrega antecipada antecipa o vencimento** em até 180 dias.
  Nenhum agregado financeiro do cofre inclui esse imóvel hoje. (2026-09-14)
- **O boleto mensal ao Sicoob é a fatura do cartão da Ailos/Unilos** — confirmado por ele: 20
  pagamentos, R$ 68.013,39, com o valor saltando de ~R$ 35 para **~R$ 10.919/mês em abril/2026**.
  Fica como **gasto** (`outros-gastos/cartao-ailos`) porque a perna de lá não existe no ledger;
  **quando o extrato entrar, a regra tem de virar transferência** — senão conta duas vezes.
  [[contas]]. (2026-09-14)
- **Dois recebimentos grandes e atípicos, e os dois só se entendem fora do ledger:** o **FGTS
  sacado em 28/08/2026 (R$ 100.128,52)**, creditado pela Caixa na conta Nubank, que entra como
  `salario/fgts` e não como resgate — a conta vinculada não está no ledger, então é a única vez
  que o dinheiro aparece; e a **licença paternidade na Espanha, 16.490,85 € da Seguridad Social**
  em cinco parcelas entre 03/2025 e 01/2026, que somam **112 dias = 16 semanas exatas**, prova de
  que a série está completa. No extrato a segunda aparece só como `Ntwentysix Social Security
  Account`: **quem identifica é o `Payment Reference` do CSV, que o ledger não guarda** — foi
  preciso ir ao `_raw/`, e é o caso que justifica a camada existir. (2026-09-14, fundido 2026-10-19)
- **As duas regras que governam a categorização, e as duas vieram de erro medido:** *(a)*
  **uma perna vira transferência só quando a contraparte está no ledger** — enquanto não estiver,
  ela é o fluxo real, e vale nas duas direções (o FGTS é receita pelo mesmo motivo); o que mais
  distorcia o agregado brasileiro era a corretora, não o cartão, com a NuInvest girando +474 mil
  e −467 mil em 27 meses. *(b)* **inferir o ramo de um comércio pelo nome erra cerca de um em
  quatro** — três de onze —, e fronteira de palavra resolve substring, não homônimo; nome próprio
  se pergunta, custa uma frase. Casos e regras no `CLAUDE.md`, Fase 10.6. Gasto recorrente com a
  Sofia atravessa categorias pelo prefixo `sofia-` (`sofia-baba`, `sofia-escola`, `sofia-bebe`).
  [[instituicoes]]. (2026-09-14, fundido 2026-10-19)
- **O mapa financeiro tem sete contas; seis já têm dado, e a N26 é o banco do dia a dia com
  quatro espaços de papéis distintos** — `n26-principal` (salário da Creditas, origem das saídas
  para investimento e Wise), `n26-compartilhada` (Shared Account com [[camila-ferreira]]: aluguel,
  mercado, vida em comum), `n26-brasil` (Space, viagens de trabalho) e `n26-ahorro` (poupança,
  **que ele não declarou porque está inativo desde dez/2025** — apareceu no extrato), mais
  **Nubank** e **Wise**. Faltam **MyInvestor** (investimento, **em resgate**: saída de lá não é
  gasto, é dinheiro voltando) e **Ailos (Unilos)**. Duas consequências: **a compartilhada é a conta
  que mede custo de vida** — agregado só sobre a principal descreve salário e poupança, não gasto;
  e **movimento entre os quatro não é despesa**, 450 lançamentos, 13% do ledger. 3.606 lançamentos
  de 2023-06 a 2026-09, as quatro fechando com **delta 0,00** conferido por ele contra o app — mas
  a conferência vale até a data final de cada export, não até hoje. [[contas]], [[instituicoes]].
  (2026-09-14, fundido 2026-10-19)
- **O aluguel nunca foi declarado, e o extrato o mostra inteiro:** 890 €/mês até 2024-07 (Vicente
  Enguix) e **1.233 €/mês desde 2024-08** (Maria Desamparados Argudo Pechuan), no primeiro dia
  útil — a conta compartilhada nasce em 2024-07 porque **nasceu com a mudança de casa**.
  (2026-09-14)
- **A taxa EUR/BRL do cofre é medida, não arbitrada: 5,8581 R$/€** — efetiva ponderada por volume
  das 5 conversões reais da Wise (jul→set/2026; uma delas é 62% do volume, então ponderar não é
  detalhe). **Não cobre nada antes de 2026-04**, e a N26 manda dinheiro para fora desde 2025-02.
  **A Wise tem saldo**, e é por isso que casar as pernas por data dava câmbio contraditório — o que
  entra num dia não é o que sai no outro. (2026-09-15)
- **O relatório navegável vive em `_reports/financeiro.html`, versionado**, com aba por país **na
  moeda nativa** — é a divisão por moeda que permite conferir o total contra o extrato, e por isso
  o Space `n26-brasil` (euro gasto em viagem) conta no lado espanhol. Só o Panorama converte.
  (2026-09-15)
- **O Nubank são duas fontes e três formatos, e nenhum é o fluxo completo.** Conta e cartão
  somados sem regra contam a mesma compra duas vezes — as duas pernas caem em
  `transferencia/fatura-cartao`, e **a soma dessa subcategoria é o termômetro da série** (hoje
  −11.360,88, com 7 faturas por chegar). A fatura fecha dia 06 e vence dia 13, então **o ciclo não
  é o mês** e o `periodo` é o de vencimento. No CSV o rendimento entra no saldo **sem virar
  lançamento** em 15 dos 27 meses (daí o lançamento sintético), e é o OFX que traz o saldo
  declarado — o que torna a soma de controle gerada, não digitada do app como na N26.
  `nubank.py pendente` responde sem tocar na rede. [[nubank]], [[nubank-cartao]]. (2026-09-14)
- **A taxonomia é a do app do banco, traduzida, e os 17% que sobram são falta de informação, não
  de regra** — 73 regras dele cobrem 83% dos 4.211 lançamentos, com o detalhe fino na
  **subcategoria**. O resto é Pix com contraparte diferente a cada linha, 31 lançamentos que a N26
  mandou sem descrição e pagamento recorrente a pessoa física. O maior é um **Pix de R$ 60.000 em
  06/01/2026**; com os R$ 69.500 do ano, é o que sozinho puxa o indicador para ~20% do gasto
  brasileiro — **se for circulação interna, o retrato muda**. [[contas]]. (2026-09-14)
- **Ele esteve no Brasil de 29/07 a 04/09/2026** — 38 dias, em família, e a ausência **não é um
  mês redondo**: `2026-07`, `2026-08` e `2026-09` estão todos parcialmente vazios no ledger, e não
  por economia. As passagens (R$ 64.666,38) saíram em **março**, quatro meses antes — o custo da
  viagem não está no período dela. [[brasil-2026-07-a-09]]. (2026-09-14)
- **A declaração de renda espanhola é terceirizada** para Cristina Belenguer (efsabogados), e o
  pedido dele de 31/05/2026 diz "otra vez" — é relação recorrente. A campanha vai de abril a 30/06,
  então **fim de maio é quando isso reabre todo ano**. Nada confirma que a de 2025 foi entregue.
  [[impostos]]. (2026-09-14)
