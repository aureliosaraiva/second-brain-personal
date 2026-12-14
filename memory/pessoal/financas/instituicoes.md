---
name: Instituições financeiras
tipo: mapa de contas
fonte: varredura de e-mail pessoal 2026 + declaração dele em 2026-09-14
---

# Instituições financeiras — quem é quem

Mapa das instituições que aparecem no e-mail pessoal em 2026. **Sem número de
conta completo, sem saldo.** Os quatro últimos dígitos aparecem porque são a
chave de casamento com o extrato, que é o mesmo critério já usado nos tickets da
[[mercadona]].

## Espanha

| Instituição | Papel | Aparece como |
|---|---|---|
| **N26** | **Banco principal do dia a dia** — quatro espaços com papéis distintos, ver [[contas]] | mensagens pelo app, sem transação por e-mail |
| **MyInvestor** | Investimento. **Está resgatando os valores** — a carteira está sendo desmontada, não montada | contas `…6467` e `…9212` (corrente), `…6468` e `…9213` (valores) |
| **Wise** | **A ponte BR↔ES.** É por ela que o dinheiro atravessa entre os dois países | recebimentos "de AURELIO SARAIVA" — ele transfere para si mesmo |

## Brasil

| Instituição | Papel |
|---|---|
| **Nubank** | **Conta que ele usa quando está no Brasil.** O gasto da viagem de **29/07 a 04/09/2026** está lá ([[brasil-2026-07-a-09]]), e é por isso que a conta compartilhada tem só 14 lançamentos em agosto — todos débito automático |
| **Ailos (Unilos)** | Cooperativa. Cartão de crédito com fatura mensal |
| **Santander**, **Itaú** | Só marketing em 2026; nenhuma transação chegou por e-mail |
| **B3** | Área do investidor; avisos de extrato e IR |

## MyInvestor — o que o e-mail dá, e o que não dá

Os avisos transacionais trazem conta, data, conceito e valor **no próprio
assunto** — é fonte melhor que o corpo, que é tabela HTML com CSS inline.
23 lançamentos de 2026 foram importados para o [[ledger]] a partir daí.

**Três armadilhas medidas, não supostas:**

1. **`ABONO POR TRASPASO` e `CARGO POR TRANSFERENCIA` vêm em pares de valor
   idêntico, em contas diferentes.** São a mesma movimentação vista das duas
   pontas — um traspaso interno entre a conta corrente e a de valores. Somar as
   duas como despesas independentes **dobra o movimento**. Todo agregado tem de
   tratá-las como transferência interna, não como gasto.
2. **Os dois formatos de número convivem.** Movimento de conta é europeu
   (`27.000,00`); operação de valores é ponto decimal (`27559.06 EUR`). Aplicar a
   normalização europeia na operação de valores transforma `27559.06` em
   `2755906` — cem mil euros a mais, sem erro visível em lugar nenhum.
3. **Aviso de e-mail não traz saldo.** Sem saldo não há soma de controle, e a
   soma de controle é justamente o que impede o [[ledger]] de publicar número
   errado. Estes 23 lançamentos são **indício, não extrato fechado** — `saldo` e
   `report` continuam dependendo do extrato de verdade.

## Assinaturas e utilidades

Ver [[assinaturas-e-utilidades]].

## O que ainda não tem extrato

`wise`, `nubank` e `ailos-unilos` já têm slug na aba `contas` do [[ledger]], sem
nenhum lançamento. O slug existe antes do dado de propósito: é o que impede uma
sessão futura de inventar um nome diferente e partir o histórico em dois.

**O buraco que mais importa é o Nubank.** Sem ele, todo mês em que ele esteve no
Brasil aparece no agregado como mês barato — e não foi barato, foi gasto em outro
banco. Agosto/2026 é o caso já medido: 14 lançamentos na conta compartilhada,
todos recorrentes, que descrevem o custo fixo da casa e nada do que ele viveu.

**E a janela é maior que o mês.** A viagem foi de **29/07 a 04/09/2026**
([[brasil-2026-07-a-09]]), então julho e setembro também estão parcialmente
vazios. Recortar a ausência em "agosto" subestima os três meses de uma vez.

**E o MyInvestor está em resgate**, não em acumulação. Movimento de saída lá não é
gasto — é dinheiro voltando para a conta corrente. Confundir os dois inverteria a
leitura do ano inteiro.

