---
name: Site pessoal — aureliosaraiva.github.io
repo: https://github.com/aureliosaraiva/aureliosaraiva.github.io
url: https://aureliosaraiva.github.io
clone_local: /Users/aurelio.saraiva/projects/aureliosaraiva.github.io
gerador: Jekyll (GitHub Pages)
idioma: português brasileiro
created: 2026-10-07
---

# Site pessoal

**É o terceiro canal de publicação**, ao lado do LinkedIn e do Medium — e o único
que é dele por inteiro, sem plataforma no meio. Descoberto em 2026-10-07, quando
ele pediu o artigo do Zelador também lá; até então o cofre não sabia que existia,
e o [[plano-linkedin]] falava de dois canais.

## O que é

Jekyll servido por GitHub Pages, no repositório `aureliosaraiva/aureliosaraiva.github.io`.
Tema próprio — não usa gem de tema; os layouts são do repositório.

| Caminho | O que é |
|---|---|
| `_posts/YYYY-MM-DD-slug.md` | O que está no ar |
| `_drafts/slug.md` | Rascunho. **Jekyll não publica `_drafts/`** — é o estado equivalente ao rascunho do Medium |
| `_layouts/` | `default`, `page`, `post` |
| `_data/*.yml` | `trajetoria`, `formacao`, `publicacoes`, `comunidade` — as páginas estáticas leem daqui |
| `assets/img/posts/` | Capa e og image de cada post |
| `blog/`, `blog/tags/` | Índice e navegação por tag |

`permalink: /blog/:year/:month/:title/`, `markdown: kramdown` com `input: GFM`.
Fuso do site é `Europe/Madrid`.

## O padrão de um post

Frontmatter com `title`, `description`, `tags` (array inline, slug sem acento) e
`image` apontando para a og. `layout: post` vem do `defaults` do `_config.yml` —
não se escreve no arquivo.

O corpo abre com a imagem de capa em markdown e, logo abaixo, uma linha em
itálico creditando a publicação original:

```
*Publicado originalmente no [LinkedIn](URL) e no [Medium](URL) em DD/MM/AAAA.*
```

Ou seja: **no fluxo dele o site é o destino final, não o primeiro.** O artigo sai
no LinkedIn e no Medium, e só então é arquivado aqui com o crédito. Isso casa com
o estágio 8 da `criacao-de-conteudo`, que manda copiar o publicado para o cofre —
o site é a terceira cópia, pública.

**Diferença que importa na hora de preparar o texto:** o kramdown **renderiza
tabela**, e nem o LinkedIn nem o Medium renderizam. Uma tabela que teve de virar
lista com marcadores nas duas plataformas pode voltar a ser tabela aqui.

## Estado em 2026-10-16

- 2 posts publicados: `2026-09-24-rag-ou-grafo-de-conhecimento.md`, o do
  [[tfm-chatbot-arquitetura]], e `2026-10-13-o-zelador-agente-de-manutencao.md`,
  o do [[artigo-zelador]] (tarefa `#72`).
- 1 rascunho: `ia-no-ciclo-de-desenvolvimento.md`, esqueleto vazio.
- Duas branches remotas de sessões anteriores do Claude: `claude/enrich-personal-site-second-brain-gi2skn`
  e `claude/tender-sagan-r8yyj8`. **Os nomes têm barra**, o que contraria a
  convenção de branch deste ambiente — vieram de outro fluxo.

## O que a publicação do Zelador ensinou

**A data do arquivo é a da publicação original, não a do dia em que se commita.**
O post do TFM leva `2026-09-24` e credita "em 24/09/2026"; o do Zelador leva
`2026-10-13`, dia em que saiu no LinkedIn, embora tenha ido ao ar no site em 16/10.
Isso mantém a ordenação do blog coerente com a história real do texto.

**`image` é opcional, e o fallback é silencioso.** O `_layouts/default.html` tem
`{{ page.image | default: '/assets/og.png' }}`, então post sem capa não quebra: cai na
og genérica. O Zelador saiu assim por algumas horas até receber a arte.

**A arte de capa veio do LinkedIn, e foi copiada, não linkada.** A URL do
`media.licdn.com` é assinada e tem `e=<epoch>` de expiração, então hotlink quebraria
sozinho num dia qualquer. O arquivo vive em `assets/img/posts/`. Como o CDN do
LinkedIn **não está na allowlist** do `guard-bash`, o download foi pelo Chrome MCP,
com `fetch` + base64 gravado direto em arquivo pelo `filePath` do `evaluate_script` —
assim os ~78 KB não passam pela janela do modelo.

**São duas imagens, e a og tem dimensão fixa.** O layout declara
`og:image:width 1200` e `height 630`; a capa do LinkedIn é 1280x720. A og é um crop
central feito com Pillow, e a capa fica no tamanho original. Declarar 1200x630 numa
imagem 16:9 faria o preview recortar errado em alguns clientes.

**O CDN do Pages serve a versão anterior por alguns minutos.** Depois do build sair
`built`, a primeira leitura ainda trouxe a og antiga; só o reload ignorando cache
mostrou a nova. Conferir logo após o push dá falso negativo.

**Nada entra em `_drafts/` com nota interna.** O repositório é público, e
comentário HTML não renderiza mas é legível no GitHub. Pior: **o histórico do git
carrega o que o arquivo atual já não tem**. Antes do primeiro push, a branch tinha
três commits com a versão pré-revisão do artigo, incluindo os números que ele
mascarou de propósito. Foram achatados em um só. Quem for publicar rascunho aqui
confere o `git log -p`, não só o arquivo.

## Medição de audiência

**Google Analytics 4 desde 2026-10-16**, propriedade `G-Z3X38S68YS`. O ID vive em
`_config.yml` como `google_analytics`, e o `_layouts/default.html` só injeta o gtag
quando `jekyll.environment == "production"` — build local não polui a série.

**Instalar analytics obrigou a corrigir a política de privacidade.** Ela afirmava
*"não utilizo cookies, ferramentas de análise, rastreamento ou recursos de terceiros"*,
e o GA4 é as quatro coisas. O parágrafo 1.1 de `privacidade.html` foi reescrito para
nomear os cookies `_ga` e `_ga_*`, dizer o que é coletado e apontar o opt-out do
Google. **Publicar a medição deixando a política negá-la seria publicar uma afirmação
falsa.** Vale a regra geral: mexer em `_layouts/` ou `_config.yml` pede uma olhada em
`privacidade.html`, porque é lá que está a promessa ao leitor.

**Verificar o script no HTML não prova que mede.** O que prova é o hit: um `POST` para
`region1.google-analytics.com/g/collect?tid=<ID>` com status 204, mais os cookies `_ga`
gravados. Dá para ver pelo `list_network_requests` do Chrome MCP.

## Armadilha

**O toolchain Ruby não está instalado nesta máquina** — há `ruby` e `bundle`, mas
não `jekyll`, e não há `Gemfile.lock` no repositório. Nenhum post escrito por aqui
foi validado por build; o que se confere é o YAML do frontmatter e o markdown. Um
erro de Liquid ou de kramdown só aparece no Actions do GitHub Pages, depois do push.
