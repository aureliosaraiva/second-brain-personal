---
name: Varredura do e-mail pessoal — 2026
tipo: nota de proveniência
janela: 2026-01-01 a 2026-09-14
executado_em: 2026-09-14
fonte: conta Google pessoal (aureliosaraiva@gmail.com)
---

# Varredura do e-mail pessoal — janeiro a setembro de 2026

Primeira leitura completa do Gmail pessoal. Esta nota existe para que se saiba
**o que foi lido, o que foi descartado e por quê** — sem ela, as notas derivadas
afirmam coisas sem que se possa dizer de onde vieram.

## Os números

| | |
|---|---|
| Mensagens na janela | **1189**, em 1137 threads |
| Remetentes distintos | 192 domínios |
| Classificadas como **sinal** | **116** |
| Descartadas como ruído | 1052 |
| Arquivadas em `_raw/` | 173 arquivos (`.eml` + anexos), em 18 temas |
| Lançamentos no [[ledger]] | 23 |

## Como o ruído foi separado

**Allowlist por remetente, com veto por assunto** — não denylist. Denylist falha
em aberto: bastaria um domínio novo de newsletter para o lixo entrar inteiro.
O critério de entrada foi *gera ação, obrigação ou fato durável na vida dele*.

Ficou de fora, em bloco: newsletter (Techpresso, Substack, Suno, FIIs,
Investidor10, Vivino, 3D Print Academy, Leo Andreucci), evento e marketing (VDS/
Startup Valencia, Scale Factory, Ten10, Meetup), promoção de banco e loja
(Accor, OkMobility, Carrefour, TIM, Vivo), rastreamento de entrega, pesquisa de
satisfação e rede social.

## Exceções à imutabilidade de `_raw/`

`_raw/` promete arquivo original byte a byte. **Sete arquivos não cumprem essa
promessa**, por decisão explícita dele em 2026-09-14, e ficam registrados aqui
porque uma exceção não anotada vira dado corrompido silencioso:

| Arquivos | O que foi alterado | Por quê |
|---|---|---|
| 2 (`email-mestrado-ia`) | Senha do campus trocada por `[REDIGIDO PELO SEGUNDO CEREBRO]` | Credencial em texto claro num git append-only |
| 4 (`email-bono-infantil`) | Senha **e DNI** redigidos | O DNI é o nome de usuário do par de login |
| 1 (`email-pessoas`) | `Cidadania.zip` (13 MB) removido de dentro do `.eml` | Documento de identidade — ver [[cidadania-e-extranjeria]] |
| 2 (`email-pessoas`) | Anexo `dni aurelio (1).pdf` removido | Mesmo critério |
| 2 (`email-escola-sofia`) | Anexos retirados do `.eml` (continuam ao lado, em arquivo) | 46 MB de bytes idênticos duplicados |

Os registros correspondentes no manifest guardam o hash anterior em
`sha256_original_antes_da_redacao`, então a alteração é visível, não silenciosa.
`ingest.py verify` fecha em **313 documentos, manifest e disco batem**.

## O que esta varredura **não** resolveu

- **Nenhuma fatura de cartão espanhol chega por e-mail.** O lado de despesa do
  [[ledger]] continua dependendo de extrato baixado à mão.
- **Os 23 lançamentos do MyInvestor não fecham soma de controle** — aviso de
  e-mail não traz saldo. São indício, não extrato. Ver [[instituicoes]].
- **As abas `contas` e `categorias` do ledger seguem vazias**, então os 23
  lançamentos estão sem categoria.

## Armadilhas medidas nesta varredura

- **O `.eml` já contém os anexos em base64.** Baixar os dois duplica tudo, e o
  base64 ainda infla ~33%: dois e-mails da escola sozinhos davam 46 MB.
- **Reserializar um `.eml` com a policy `default` do Python corrompe o arquivo.**
  Ela refaz o folding dos cabeçalhos em ASCII e estoura em qualquer acento
  (`UnicodeEncodeError`), depois de já ter reescrito parte dos arquivos. Use
  `compat32`.
- **A cota do Gmail é por minuto e estoura fácil** — `messages.get` custa 5
  unidades, e um lote de 50 gasta 250 de uma vez. Sem backoff e checkpoint, um
  inventário deste tamanho não termina.
- **Casar e-mail com anexo só pela data perde mensagem** — o mesmo erro que os
  tickets da [[mercadona]] já tinham ensinado.

## Como reproduzir

Os scripts ficaram no scratchpad da sessão, não no repositório: são de uso único
e envelheceriam sem usuário. O que é permanente está em `_raw/` e aqui. Se a
varredura virar rotina, o lugar dela é `.claude/scripts/`, ao lado de
`mercadona.py`.
