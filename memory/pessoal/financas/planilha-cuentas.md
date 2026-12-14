---
name: Valencia Cuentas
tipo: planilha de finanças
conta: pessoal
fonte: google-sheets
acesso: gsuite CLI
---

# Planilha de finanças — "Valencia Cuentas"

Planilha pessoal, conta `aureliosaraiva@gmail.com`. **Não** é alcançável pelo conector
MCP do Drive (que só vê o Workspace da Creditas) — o caminho é o CLI `gsuite`.

- **ID:** `1uD8beaj-VD7n53wpG2p8e2qzloQroKEF8qttTvr-tNc`
- Mapeada em 2026-09-14. **Nenhum valor é copiado para o cofre** — só estrutura e nome
  de categoria. Número vem da planilha na hora da leitura.

```bash
uv run --project .claude/scripts python .claude/scripts/gsuite/cli.py \
  sheets read 1uD8beaj-VD7n53wpG2p8e2qzloQroKEF8qttTvr-tNc --range "Geral!<intervalo>" --json
```

**Use `--json`.** A saída em texto colapsa a coluna A, e todo o mapa abaixo sai
deslocado em uma coluna — erro silencioso, que devolve o mês errado.

## Aba `Geral` — a que importa

Layout de matriz: **linha = rubrica, coluna = mês**.

| Ano | Colunas | Estado |
|---|---|---|
| 2025 | `D` … `O` (Enero … Diciembre) | **Único com dado real** |
| — | `P` | Balanço do ano |
| 2026 | `R` … `AC` | **Duplicata de 2025**, célula a célula. Confirmado por ele em 2026-09-14 |

### A trava que o ciclo precisa respeitar

**O bloco do ano corrente é espelho do anterior — não há dado de 2026.** Ler `R:AC` e
reportar dá números de 2025 com cara de agora: erro que não se anuncia, e que corrompe
qualquer comparação com meta.

Antes de reportar qualquer número do ano corrente, **compare o bloco com o do ano
anterior**. Idêntico → tratar como não preenchido, dizer isso em uma linha, não reportar
valor. Quando ele começar a preencher 2026, a checagem deixa de disparar sozinha.

### Mapa de linhas

| Linha | Rubrica |
|---|---|
| 2 | Cabeçalho de meses |
| 6 / 7 / 9 | Resumo: Entradas · Saidas · Saldo |
| 13 | Investimento — MyInvestor |
| 19 / 20 | Entradas: Creditas · Creditas Bonus |
| 25 / 26 / 27 | Gastos: por categorias · Otros Gastos · Retira real |
| 32–39 | **Categorias de gasto:** Hogar y facturas · Alimentación · Compras · Restaurantes · Transporte · Otros gastos · Viages · Cajero |
| 42 | Total dos gastos por categoria |
| 44 / 45 | **Target** de gasto mensal · saldo contra o target |
| 48 / 49 | Otras Cuentas: Cuenta Principal · MyInvestor |
| 54 | Cambio — Aurelio |

Gasto do mês contra a meta = linha 42 vs. linha 44, na coluna do mês.

## Outras abas

| Aba | O que é |
|---|---|
| `Investimentos` | Carteira por banco — tipo, índice, taxa, liquidez, aplicado. **Em BRL** (Nubank, CDB, CDI) |
| `Salario Base` | Salário base, % de desconto, líquido |
| `Viajes` | Gasto por viagem, item a item. Histórico começa em 2023 |
| `Sheet7`, `Sheet3` | Sem rótulo — gasto avulso de viagem e lançamentos de 2023. Não usar sem confirmar com ele |
| `Chart1` | Gráfico, não tem célula |

**A planilha mistura moedas.** `Geral` está em espanhol e a residência é a Espanha;
`Investimentos` é claramente BRL. A planilha não declara a moeda em lugar nenhum —
**não infira**: se um número for sair num relatório, pergunte ou diga qual aba o gerou.

## O que esta planilha **não** tem

Não existe aba de assinaturas nem de recorrências com data de renovação. O check
"renovação de assinatura nos próximos 7 dias" **não tem fonte aqui** — só seria possível
por extrato ou por uma aba que ainda não existe.

## Limites

Leitura, sempre. Escrever numa planilha de finanças é ação dele. E vale a regra do
cofre: **nenhum segredo em `memory/`** — nem número de conta, nem saldo, nem salário.
Categoria e estrutura ficam; valor não.
