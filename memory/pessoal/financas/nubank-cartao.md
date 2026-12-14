# Nubank — fatura do cartão

_Gerado por `nubank.py cartao resumo` em 2026-09-14 19:05._

Cartão de crédito brasileiro. **10 faturas** entre 2024-08-06 e 2026-09-06, 182 lançamentos. Valores em R$.

**A série está incompleta** — ver *Buracos* no fim. O detalhe vive na planilha-ledger sob a conta `nubank-cartao`; a prova em `_raw/financas/nubank-cartao/`.

| Vencimento | Ciclo | Lançamentos | Compras | Estornos | Pagamento recebido |
|---|---|---:|---:|---:|---:|
| 2024-10-13 | 2024-08-06 → 2024-10-06 | 17 | -1.396,32 | 0,00 | 0,00 |
| 2025-06-13 | 2024-11-06 → 2025-06-06 | 8 | -554,20 | 0,00 | 0,00 |
| 2025-07-13 | 2025-06-06 → 2025-07-06 | 12 | -1.127,66 | 0,00 | 554,20 |
| 2025-10-13 | 2025-08-06 → 2025-10-06 | 19 | -3.605,78 | 99,95 | 0,00 |
| 2025-12-13 | 2025-11-06 → 2025-12-06 | 8 | -1.258,61 | 0,00 | 0,00 |
| 2026-01-13 | 2025-12-06 → 2026-01-06 | 3 | -101,13 | 0,00 | 1.258,61 |
| 2026-03-13 | 2026-02-06 → 2026-03-06 | 1 | -19,90 | 0,00 | 0,00 |
| 2026-04-13 | 2026-03-06 → 2026-04-06 | 8 | -54,55 | 0,00 | 34,19 |
| 2026-08-13 | 2026-07-06 → 2026-08-06 | 26 | -8.860,54 | 0,00 | 0,00 |
| 2026-09-13 | 2026-08-06 → 2026-09-06 | 80 | -10.589,21 | 0,00 | 8.860,54 |
| **total** | | **182** | **-27.567,90** | **99,95** | **10.707,54** |

## A fatura não é o extrato da conta

São registros distintos e **somá-los conta a mesma compra duas vezes**: o `Pagamento recebido` da fatura é o mesmo dinheiro que sai da conta corrente como `Pagamento de fatura`. O gasto real é a coluna *Compras*; o pagamento é transferência interna, e é a aba `categorias` que precisa dizer isso.

## Buracos

Faltam faturas — os ciclos não se encostam em 5 ponto(s):
- 2024-10-06 → 2024-11-06 descoberto: falta(m) a(s) fatura(s) de 2024-11-13
- 2025-07-06 → 2025-08-06 descoberto: falta(m) a(s) fatura(s) de 2025-08-13
- 2025-10-06 → 2025-11-06 descoberto: falta(m) a(s) fatura(s) de 2025-11-13
- 2026-01-06 → 2026-02-06 descoberto: falta(m) a(s) fatura(s) de 2026-02-13
- 2026-04-06 → 2026-07-06 descoberto: falta(m) a(s) fatura(s) de 2026-05-13, 2026-06-13, 2026-07-13

Pedidas no app, em Cartão de crédito → Faturas.
