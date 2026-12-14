---
titulo: "Qualidade de transcrição: Gemini e Notion falham de jeitos diferentes, nenhum domina"
origem: cowork
capturado_em: 2026-12-11T14:28:10+01:00
tipo: fato
perfil: trabalho
confianca: inferido
fontes: ["_normalized/reunioes/gemini/", "_normalized/reunioes/notion/"]
triado: false
---

# Qualidade de transcrição: Gemini e Notion falham de jeitos diferentes, nenhum domina

_Capturado às 14:28 Madrid / 10:28 BRT, em 2026-12-11._

**O quê:** comparação por proxies em 125 reuniões com transcrição nas duas fontes (sem áudio, sem WER). Gemini: identifica quem fala e marca timestamp, capta ~25% mais fala (154 contra 124 palavras/min), erra o nome "Aurelio" menos (6% contra 16%), mas transcreve interjeições como russo ("Угу", "Так", "Да") em 104 de 114 reuniões e escreve jargão técnico foneticamente ("cotlin", "cafca", "end point"; zero "Kotlin" e um único "Kafka"). Notion: texto mais limpo (menos palavras fora do léxico em 89 de 114 pares), acerta o jargão, mas não identifica quem fala (16 de 113 deixam vazar marcação `<line speaker="A">` crua), corta hesitação, capta menos e, na única reunião em espanhol do conjunto (Payflow), traduziu para português em vez de transcrever. Os dois perdem a reunião inteira na mesma proporção: cada um capturou menos de 15% do outro em 15 dos 125 pares.

**Por quê:** a conclusão é medida, mas por proxy (léxico dos resumos, nomes de convidados, glossário técnico, sobreposição de trechos de 4 palavras). Não houve conferência contra áudio. A tradução do Notion foi vista em um único caso.

**Onde se liga:** [[nota-de-reuniao]]

**Sugestão de destino:** `memory/trabalho/MEMORY-trabalho.md`, como critério da skill `nota-de-reuniao`: Gemini para quem disse o quê e quando, Notion para termo técnico. Para reunião em espanhol, só o Gemini é literal. Gotcha de parser: o formato antigo do Gemini (até ~jun/2026) tem cabeçalhos sem negrito (`## X - Transcrição`, `### 00:01:13`).
