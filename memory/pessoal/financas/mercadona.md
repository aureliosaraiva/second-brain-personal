---
name: Mercadona — tickets digitais
tipo: relatório de compras
conta: pessoal
fonte: ticket_digital@mail.mercadona.com
tickets: 196
periodo: 2024-08-01 a 2026-10-19
moeda: EUR
---

# Mercadona — compras por ticket

196 tickets entre **2024-08-01** e **2026-10-19**, total **7.517,52 €**.

O detalhe item a item vive no ledger (abas `tickets` e `ticket_itens`) e em `_normalized/financas/mercadona/tickets.ndjson`; o PDF original em `_raw/financas/mercadona/`. Aqui fica só o agregado.

## Por mês

| Mês | Tickets | Total (€) | Média por ticket |
|---|---:|---:|---:|
| 2024-08 | 8 | 148,89 | 18,61 |
| 2024-09 | 1 | 42,54 | 42,54 |
| 2024-10 | 3 | 121,04 | 40,35 |
| 2024-11 | 3 | 51,71 | 17,24 |
| 2024-12 | 2 | 57,72 | 28,86 |
| 2025-01 | 7 | 263,80 | 37,69 |
| 2025-02 | 6 | 244,87 | 40,81 |
| 2025-03 | 5 | 187,94 | 37,59 |
| 2025-04 | 3 | 102,47 | 34,16 |
| 2025-05 | 4 | 114,37 | 28,59 |
| 2025-06 | 4 | 43,45 | 10,86 |
| 2025-07 | 6 | 141,92 | 23,65 |
| 2025-08 | 13 | 336,31 | 25,87 |
| 2025-09 | 6 | 182,30 | 30,38 |
| 2025-10 | 11 | 432,95 | 39,36 |
| 2025-11 | 10 | 582,06 | 58,21 |
| 2025-12 | 5 | 288,77 | 57,75 |
| 2026-01 | 11 | 333,86 | 30,35 |
| 2026-02 | 9 | 417,39 | 46,38 |
| 2026-03 | 10 | 589,69 | 58,97 |
| 2026-04 | 14 | 524,90 | 37,49 |
| 2026-05 | 12 | 461,81 | 38,48 |
| 2026-06 | 14 | 752,08 | 53,72 |
| 2026-07 | 20 | 608,92 | 30,45 |
| 2026-09 | 5 | 332,57 | 66,51 |
| 2026-10 | 4 | 153,19 | 38,30 |

## Onde o dinheiro vai — top 25 produtos por gasto acumulado

| Produto | Vezes | Gasto (€) |
|---|---:|---:|
| PAPAYA | 94 | 730,83 |
| ENTRECOT | 45 | 338,41 |
| PESCADO SALMON ENTERO | 10 | 328,46 |
| BANANA | 107 | 192,30 |
| CONTRAMUSLO DESHUESA | 39 | 146,27 |
| 24 HUEVOS FRESCOS | 29 | 143,88 |
| TOALLITA BEBÉ AQUA | 38 | 127,10 |
| COCKTAIL NATURAL | 27 | 120,20 |
| NUEZ BRASIL | 19 | 96,20 |
| T.CHERRY 500 GR | 46 | 95,38 |
| DETERGENTE COLONIA | 25 | 84,90 |
| BURGER VACUNO | 13 | 78,80 |
| ROLLO COCINA GIGANTE | 26 | 78,75 |
| QUESO RALLADO PIZZA | 26 | 76,48 |
| FRAMBUESA | 27 | 75,03 |
| QUESO GRANA PADANO | 20 | 74,37 |
| MANTEQUILLA PAST.CON | 29 | 70,65 |
| PAÑALES TALLA-3 | 10 | 69,50 |
| SOLOMILLO AÑOJO | 6 | 68,66 |
| PAÑALES TALLA 4 | 11 | 66,45 |
| AGUACATE BANDEJA | 18 | 65,77 |
| BROTES TIERNOS MAXI | 37 | 61,70 |
| BURGER M VACUN 500G | 11 | 60,30 |
| CHAMPIÑON LIMPIO LAM | 29 | 60,05 |
| ZUMO FRESCO 1L | 11 | 55,03 |

## Como isto casa com o extrato bancário

Cada ticket tem `data`, `total` e o **final do cartão**. Quando o extrato entrar no ledger, o casamento é por essa tripla — é o que transforma `MERCADONA VALENCIA -89,22` numa lista de compras.
