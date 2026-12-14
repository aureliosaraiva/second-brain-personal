---
name: Contas operacionais
tipo: catálogo de contas
banco: N26, Nubank
moeda: EUR, BRL
fonte: declaração dele + extratos completos de 2026-09-14
espelhado_em: aba `contas` do [[ledger]]
---

# Contas — quem paga o quê

**Quatro** espaços na N26, não três. O slug é a chave: é o que vai em `--conta`
no `ledger.py` e na coluna `conta` da aba `transacoes`.

| Slug | O que é | Papel | No ledger |
|---|---|---|---|
| `n26-principal` | Conta corrente, IBAN próprio | Onde entra o salário da Creditas. Origem das saídas para investimento e [[instituicoes\|Wise]] | 1.050 lançamentos, 2023-06 → 2026-08 |
| `n26-compartilhada` | Shared Account com [[camila-ferreira]], IBAN próprio | Vida em comum: aluguel, mercado, dia a dia. Cartão final **0995** | 2.279 lançamentos, 2024-07 → 2026-09 |
| `n26-brasil` | **Space**, sem IBAN próprio | Reserva para as viagens de trabalho ao Brasil. Gasto em BRL, **convertido pela N26 e lançado em EUR** | 51 lançamentos, 2026-01 → 2026-08 |
| `n26-ahorro` | **Space** de poupança, **inativo** | **Não foi declarado — apareceu no extrato.** Zerado em 2025-12-01 | 226 lançamentos, 2023-06 → 2025-12 |

E uma no Brasil, desde 2026-09-14:

| Slug | O que é | Papel | No ledger |
|---|---|---|---|
| `nubank` | Conta corrente brasileira | O lado BR: recebe da [[instituicoes\|Wise]], paga boleto, compra CDB/RDB e ativos na Nu Invest | 396 lançamentos, 2024-06 → 2026-08, em **BRL** |
| `nubank-cartao` | **Cartão de crédito** do Nubank | O gasto do dia a dia no Brasil. Ciclo fecha dia **06**, vence dia **13** | 182 lançamentos em 10 faturas, 2024-08 → 2026-09, em **BRL** |

## O Nubank fecha sozinho, e a N26 não

O extrato do Nubank vem em CSV, OFX e PDF no mesmo e-mail, e o OFX traz
`<LEDGERBAL>` — o **saldo final declarado pelo banco, dentro do arquivo**. É a
diferença que importa: as 28 linhas de `saldos` do Nubank são geradas pelo
`nubank.py`, enquanto as quatro da N26 tiveram de ser digitadas do app.

E o encadeamento entre meses (`saldo_final` de um = `saldo_inicial` do seguinte)
fecha nos 27 meses, começando em **R$ 0,00** em 2024-06. Isso prova que a
cobertura vai desde o começo da movimentação — é o que autoriza a linha `ACUM`,
que confere **R$ 91.201,28** contra todo o ledger da conta.

## O rendimento não é lançamento

Em 15 dos 27 meses a soma do CSV fica exatamente o rendimento líquido abaixo do
movimento declarado: a remuneração do saldo entra no balanço e **não aparece como
linha** em nenhum dos três anexos. São **R$ 179,11** no período — pouco em
dinheiro, fatal em conferência, porque sem ele o ledger diverge do banco em todo
mês remunerado e o `report` nunca mais roda.

A solução é lançamento sintético no último dia do período, com a descrição
`Rendimento líquido da conta`, gravado em `_normalized/` — `_raw/` continua sendo
o anexo como o banco mandou.

## O cartão é outra conta, e conta outra história

**A fatura não é o extrato, e somar os dois sem cuidado conta a mesma compra duas
vezes.** O `Pagamento recebido` que aparece na fatura é exatamente o dinheiro que
sai da conta corrente como `Pagamento de fatura` — é transferência interna, igual
ao movimento entre os Spaces da N26. O gasto real é o débito do cartão.

Três diferenças que mudam como ele entra no ledger:

1. **O ciclo não é o mês.** A fatura de 13/09 cobre 06/08 a 06/09. Por isso o
   `periodo` das linhas do cartão é o **mês de vencimento**, não o mês da data —
   é a única conta do ledger em que os dois diferem. Agrupar pela data partiria a
   fatura em dois meses e nenhuma soma fecharia.
2. **Só vem OFX.** Sem CSV e sem PDF, sobra uma testemunha (o `LEDGERBAL`) contra
   as quatro da conta corrente.
3. **A série tem buracos.** Faltam 7 faturas — 2024-11-13, 2025-08-13, 2025-11-13,
   2026-02-13, 2026-05-13, 2026-06-13, 2026-07-13. `nubank.py cartao verificar`
   lista, e volta a listar até que cheguem. Detalhe em [[nubank-cartao]].

## Taxonomia de categorias — o modelo do app, traduzido

Definida por ele em 2026-09-14, a partir do que já usa no banco. **Onze categorias**,
e a subcategoria guarda o detalhe que a consolidação perde.

| Do app | No ledger | O que entra |
|---|---|---|
| Hogar y facturas | `casa-e-contas` | Aluguel, luz, água, gás, internet, seguros, assinaturas, tarifa bancária |
| Alimentación | `alimentacao` | Supermercado e comércio de bairro — padaria, açougue, fruteira |
| Restaurantes | `restaurantes` | Bar, café, restaurante, delivery |
| Compras | `compras` | Online, roupa, casa e eletrônico |
| Transporte | `transporte` | App, público, estacionamento, combustível, multa |
| Viajes | `viagens` | Aéreo, hospedagem, locadora |
| Cajero | `saque` | Retirada em caixa eletrônico |
| Otros gastos | `outros-gastos` | Saúde, academia, educação, pet, impostos, doações, lavanderia, cuidados pessoais |
| — | `transferencia` | Entre contas dele. **Não é gasto** |
| — | `investimento` | Aplicação, resgate, corretora, rendimento. **Não é gasto** |
| — | `salario` | Creditas, nas duas moedas |

**A prioridade é por faixa**, para que acrescentar regra depois não exija renumerar:
1–9 não-gasto, 10–19 casa, 20–29 alimentação, 30–39 restaurantes, 40–49 transporte,
50–59 viagens, 60–69 compras, 70–89 outros, 90–99 saque. Menor ganha.

A faixa 1–9 existir **acima** de tudo é o que garante que nenhuma regra de gasto
sequestre um lançamento de circulação interna. É a mesma razão pela qual
`assinaturas` (13) vem antes de `compras` (60): senão `AMZN` engoliria Amazon Prime.

### Três colisões que o dado real expôs

Regex sem fronteira de palavra casa dentro de outra palavra, e o efeito é silencioso —
a linha fica categorizada, só que errado:

| Padrão ingênuo | Engolia | Corrigido para |
|---|---|---|
| `DIA ` | `MEDIA MARKT`, que é eletrônico | `\bDIA\b` |
| `METRO` | `MITRA METROPOLITANA`, que é igreja | `\bMETRO\b` |
| `BAR` | `BAZAR` e `BARBER` | `\bBAR\b` |
| `EXTRA ` (supermercado, prio 22) | `EXTRA FARMA`, farmácia de prio 70 | `\bEXTRA\b(?! FARMA)` |

O caso do `EXTRA` é o mais instrutivo: as duas regras estavam certas, e a de
supermercado ganhava **por ter prioridade maior**. Prioridade resolve empate entre
regras corretas; não resolve regra que casa o que não devia.

### Quando a perna da frente não existe

O `Pagamento de fatura` do Nubank é `transferencia`, e o boleto do Sicoob — que é a
fatura do cartão da [[instituicoes|Ailos/Unilos]], confirmado por ele em 2026-09-14 —
**não é**. As duas coisas são o mesmo tipo de evento, e a diferença não está nelas:

| | A outra perna | Classificação |
|---|---|---|
| Fatura Nubank | os 182 lançamentos do cartão **estão no ledger** e já contam a compra | `transferencia/fatura-cartao` |
| Fatura Ailos | **não existe** — não há extrato do cartão Ailos | `outros-gastos/cartao-ailos` |

Marcar o Sicoob como transferência apagaria **R$ 68.013,39** de consumo real sem pôr
nada no lugar. Enquanto o extrato do cartão Ailos não entrar, esse boleto é o único
registro desse gasto, e é ele que impede o agregado de mentir por omissão.

**A regra geral que isso estabelece:** uma perna vira transferência quando a contraparte
está no ledger. Enquanto não estiver, ela é o fluxo real — um proxy grosseiro, que perde
a data e o estabelecimento reais, mas que existe.

E ela vale nas duas direções. O **saque do FGTS** de 2026-08-28 (R$ 100.128,52,
confirmado por ele) tem toda a cara de resgate de investimento — mas a conta vinculada
do FGTS também não está no ledger, então esse saque é a primeira e única vez que o
dinheiro aparece. Classificá-lo como `investimento/resgate` o tiraria do total de
entradas e sumiria com R$ 100 mil. Ficou em `salario/fgts`: verba trabalhista recebida
com atraso.

Mesmo princípio, direções opostas — uma saída que parecia transferência virou gasto, uma
entrada que parecia resgate virou receita.

E o inverso, que é o risco: **no dia em que o extrato do cartão Ailos entrar, a regra
`SICOOB` tem de virar `transferencia/fatura-cartao`**, senão o consumo passa a contar
duas vezes. Está escrito na observação da própria regra, na aba `categorias`, e na
linha da conta `ailos-unilos` — porque é lá que alguém vai olhar.

O valor salta de ~R$ 35/mês para **~R$ 10.919/mês em abril/2026**, e 2026 sozinho
responde por R$ 56.944,73 dos R$ 68.013,39.

### A informação estava em `_raw/`, não no ledger

`Ntwentysix Social Security Account` não diz nada — é o nome da conta da N26, não do
pagador. A resposta estava no **`Payment Reference` do CSV original**, que o ledger não
guarda:

| Data | Valor | Payment Reference |
|---|---:|---|
| 2025-03-07 | 4.845,88 | `PRESTACION SEGURIDAD SOCIAL DE 27/1/2025 A 28/2/2025` |
| 2025-03-31 | 1.324,38 | `PRESTACION SEGURIDAD SOCIAL DE 1/3/2025 A 9/3/2025` |
| 2025-08-29 | 4.130,50 | `PRESTACION SEGURIDAD SOCIAL DE 4/8/2025 A 31/8/2025` |
| 2026-01-30 | 3.541,89 | `PRESTACION SEGURIDAD SOCIAL DE 8/12/2025 A 31/12/2025` |
| 2026-01-30 | 2.648,20 | `PRESTACION SEGURIDAD SOCIAL DE 1/1/2026 A 18/1/2026` |

São o **pagamento compensatório de salário da licença paternidade** espanhola — o
*permiso por nacimiento y cuidado del menor* —, confirmado por ele. **16.490,85 €** no
total, em `salario/prestacao-seguridad-social`: substitui renda do trabalho, logo é
receita.

**E a série está completa, o que dá para provar.** Os cinco períodos somam **112 dias =
16,00 semanas exatas**, que é a duração integral do direito:

- **27/01 a 09/03/2025** — 42 dias, as **6 semanas obrigatórias e contínuas**. Aparecem
  como dois pagamentos só porque o mês virou no meio: 28/02 emenda com 01/03.
- **04/08–31/08, 08/12–31/12/2025 e 01/01–18/01/2026** — 70 dias, as **10 semanas
  fracionáveis**, que na Espanha podem ser distribuídas até o primeiro ano.

É uma soma de controle que ninguém desenhou: ela cai da duração legal do direito. Se
faltasse uma parcela, os dias não fechariam em 16 semanas redondas.

**O `--mapa` escolheu a coluna menos informativa.** O fallback é
`Partner Name|Payment Reference|Type`, primeira não-vazia — e `Partner Name` estava
preenchido, então venceu. Não é bug: para 3.500 linhas ele é a coluna certa. Mas aqui
custou a informação que respondia a pergunta, e **só foi possível responder porque o CSV
original está em `_raw/`.** É o caso de uso que justifica a camada inteira.

Não vale reimportar para corrigir: a descrição entra no hash, e mudá-la duplicaria as
cinco linhas em vez de corrigi-las.

### Dois nomes, um estabelecimento

`Valencia San Vicente` (37 lançamentos, −763,24 €) e `CASA PLANES ALBACETE` (36,
−527,54 €) são quase certamente o mesmo lugar:

- a série do primeiro termina em **2025-04-04** e a do segundo começa **no mesmo dia**;
- mesma conta (compartilhada), mesmo `Type` (`Presentment`), perfil de valor equivalente
  (média 20,63 contra 14,65, faixa de 6 a 60);
- `San Vicente Mártir` é a rua; `Casa Planes` é a razão social.

O adquirente passou a reportar o nome do comércio no lugar da localização.

**E os dois são açougue de frango**, não restaurante — ele corrigiu. Estão em
`alimentacao/bairro`.

### Nome de comércio não diz o ramo

Foi a lição da rodada, e não custou um erro só. Classifiquei por inferência sobre o nome
e errei **três** vezes em onze:

| Nome | Eu chutei | É |
|---|---|---|
| `Casa Planes` / `Valencia San Vicente` | restaurante | açougue de frango |
| `La Casita de Kiko` | restaurante | petshop |
| `Neneco` | restaurante | loja de artigos de bebê |

Os outros oito — `TANAMADANA`, `MOCHITARO`, `ARDACHO`, `DITALY`, `NINETTO`,
`EL PORTENO`, `BRUTAL58`, `BAH DI BAH`, `OLIBAR` — ele confirmou como restaurante.

**A regra que sobra:** quando o nome traz `CAFE`, `SUSHI`, `RESTAURANTE` ou `PIZZERIA`,
a palavra *é* o ramo e a regra é segura. Quando é só um nome próprio, perguntar custa uma
frase e adivinhar custa um agregado errado que ninguém revisa.

O que ajuda quando não dá para perguntar é o **padrão**, não o nome: frequência, faixa de
valor, conta usada, e se a série emenda com outra.

**A emenda das séries não se descobre olhando um nome por vez** — descobre-se ordenando
por data e reparando que uma morre no dia em que outra nasce.

### O que ficou sem categoria, e por quê

712 de 4.211 (17%), e **a maior parte não é descuido**: é lançamento cuja natureza o
extrato não revela.

| Padrão | n | Soma | O que falta saber |
|---|---:|---:|---|
| `Transferência enviada pelo Pix` | 22 | −74.994,00 | Contraparte varia a cada linha |
| `Pagamento de boleto` | 1 | −5.005,85 | Um imóvel (MAX AUROREAL). O Sicoob saiu daqui — ver acima |
| `Transferência recebida pelo Pix` | 9 | 23.378,00 | Idem |
| `Luis Gustavo`, `Jeane Correia`, `Nicoly Diniz`, … | ~12 | −2.700 | Pessoas físicas. `Marcia Brito` e `Celine de Oliveira` saíram daqui: são as babás da Sofia |
| (descrição vazia) | 31 | −1.491,47 | A N26 não mandou descrição nenhuma |

**Pessoa física não vira categoria por inferência.** `Marcia Brito` (23 × 30,00) e
`Celine de Oliveira` (14 × 26,00) tinham cara de serviço recorrente, e eram — **as babás
da Sofia**, o que só se soube perguntando.

O prefixo `sofia-` na subcategoria é o que permite somar o custo dela **atravessando
categorias**, que é onde ela aparece:

| | n | Total |
|---|---:|---:|
| `outros-gastos/sofia-baba` | 37 | −1.841,00 € |
| `outros-gastos/sofia-escola` | 11 | −1.271,00 € |
| `compras/sofia-bebe` | 4 | −159,10 € |
| **Sofia, total registrado** | **52** | **−3.271,10 €** |

E há uma armadilha específica de descrição brasileira: **o mesmo nome de banco aparece
em papéis diferentes, e a descrição não diz qual.** Na linha do FGTS, `CAIXA ECONOMICA
FEDERAL` é a operadora do fundo pelo Ministério do Trabalho; em dois Pix com pessoa
física, é o banco da contraparte. O que separa os dois é o **formato inteiro da
descrição** — daí a regra ser ancorada nas duas pontas.

O mesmo vale para o boleto do Sicoob: marcá-lo como transferência apagaria
R$ 10.919/mês do agregado. **O erro caro é esse**, não o de deixar sem categoria.

## O Space não tem extrato próprio

Medido, não suposto: as 51 linhas de `Descargas N26-brasil.csv` são **subconjunto
exato** de `Descargas N26_principal.csv`, que traz `Account Name` valendo
`Cuenta principal` em 1.050 linhas e `Brasil` em 51.

A consequência é a armadilha da fase: **importar os dois arquivos duplicaria 51
lançamentos, e o dedup por hash não protegeria** — o slug da conta entra na
chave, então `n26-principal|…` e `n26-brasil|…` geram hashes diferentes para a
mesma compra. O que resolve é cortar por coluna:

```bash
--filtro "Account Name=Cuenta principal"   # → n26-principal
--filtro "Account Name=Brasil"             # → n26-brasil
```

Os dois saem **do mesmo arquivo**. O export do Space é redundante e não deve ser
importado.

## As três coisas que isto muda no agregado

1. **Movimento entre os quatro é transferência interna, não gasto.** Principal →
   Brasil, principal → compartilhada, principal → ahorro: nada disso é despesa.
   São **450 lançamentos**, mais que 13% do ledger. Mesma armadilha já medida no
   MyInvestor (`ABONO POR TRASPASO` / `CARGO POR TRANSFERENCIA`). As regras de
   prioridade 1 na aba `categorias` existem só para isso.
2. **Saída para investimento e para a Wise também é transferência.** A principal
   é o ponto de partida das duas, e as duas têm contrapartida em outra
   instituição — [[instituicoes]] tem o mapa.
3. **A compartilhada é a que mede custo de vida.** Ela concentra mercado,
   aluguel e o dia a dia; a principal descreve salário e poupança. Agregado
   montado só sobre a principal responde a outra pergunta.

## A poupança rendeu, e acabou

O Space `n26-ahorro` viveu de 2023-06-09 a **2025-12-01**, quando foi esvaziado —
restam 1,11 €. No período rendeu **394,58 € de juros**, com **74,96 € de retenção
na fonte** (19%, a alíquota espanhola sobre rendimento de capital). Os dois
aparecem como `Type` próprio no CSV: `Interest` e `Tax`.

**Essas 60 linhas não têm descrição nenhuma** — `Partner Name` e
`Payment Reference` vêm os dois vazios. O que as salva é o terceiro nível do
fallback:

```bash
--mapa 'descricao=Partner Name|Payment Reference|Type'
```

Sem ele, 60 lançamentos entram com descrição vazia: não colidem no hash (o
ordinal desempata), mas ficam ilegíveis e **não categorizáveis** — juros de
poupança e retenção fiscal viram linha em branco no ledger.

## O aluguel está no extrato

Nunca foi declarado, e o extrato mostra inteiro:

- **Até 2024-07** — Vicente Enguix Nicolas, **890 €/mês**.
- **Desde 2024-08** — Maria Desamparados Argudo Pechuan, **1.200 € → 1.233 €/mês**,
  debitado no primeiro dia útil. Há um lançamento de 3.058 € na entrada, com cara
  de fiança.

A mudança de casa em agosto/2024 é o que explica a conta compartilhada só começar
em 2024-07: ela **nasceu com a mudança**.

## Moeda

As quatro da N26 em **EUR**, o Nubank em **BRL** — e nada é convertido: a coluna
`moeda` da aba `transacoes` é por lançamento justamente para isso. Somar as duas
num total único seria inventar uma taxa de câmbio que ninguém aplicou.

Os 42 gastos em BRL do Space Brasil são a exceção, e não contradizem a regra:
a N26 aplica taxa real e publica na coluna `Exchange Rate`, então isso **não** é
conversão inventada pelo agente. A regra "o ledger não converte moeda" continua
valendo: quem converteu foi o banco.

## Pendências

- [ ] **Saldo declarado de cada conta**, lido no app. A N26 não exporta saldo no
      CSV, e **somar o próprio extrato não serve**: seria conferir o número contra
      ele mesmo, delta 0 por construção. O extrato implica
      `n26-principal` 6.829,13 · `n26-compartilhada` 919,15 · `n26-brasil` 8,60 ·
      `n26-ahorro` 1,11 — se o app confirmar, o parse está provado.
- [ ] **Últimos 4 da principal e dos Spaces.** O da compartilhada (`0995`) saiu do
      casamento com os tickets da [[mercadona]], não de declaração.
- [ ] **712 lançamentos sem categoria** (17%), quase todos por falta de informação e
      não de regra — ver *O que ficou sem categoria* acima. Os que dependem só de uma
      resposta dele: o `Ntwentysix Social Security Account`, a entrada de 100 mil da
      Caixa e os pagamentos recorrentes a pessoas físicas
- [ ] **Extrato do cartão Ailos/Unilos.** Quando entrar, a regra `SICOOB` vira
      `transferencia/fatura-cartao` — ver *Quando a perna da frente não existe* — as
      regras foram escritas para o contexto espanhol e nada cobre `Compra de CDB`,
      `Aplicação RDB` ou `Transferência recebida pelo Pix`. A aba `categorias` é
      dele; `ledger.py recategorizar` reaplica depois.
- [x] ~~A regra que impede a dupla contagem entre conta e cartão~~ — **feita em
      2026-09-14**, ver *Circulação interna* acima.
- [ ] **Faltam 7 faturas do cartão.** `nubank.py cartao verificar` nomeia quais.
- [ ] **`wise`, `myinvestor-*` e `ailos-unilos` seguem sem extrato.** Os slugs já
      existem na aba `contas` com zero lançamento, para que ninguém invente nome
      novo e parta o histórico em dois.
