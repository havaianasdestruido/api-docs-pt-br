# Progresso de Tradução (pt-BR)

Tradução para o português brasileiro da documentação não oficial da API clássica do Last.fm.

- **Projeto original:** [lastfm-docs/api-docs](https://github.com/lastfm-docs/api-docs) — iniciativa da comunidade no Discord do Last.fm.
- **Este repositório** é um fork com o objetivo de traduzir o conteúdo. Trata-se de uma tradução comunitária e **não oficial**. A atribuição ao projeto original é preservada e nada aqui sugere que a tradução seja oficial.

> Trabalho dividido em 5 lotes (prompts sequenciais). Este arquivo é atualizado ao final de cada etapa.

## Estados

- `pendente` — ainda não traduzido.
- `em andamento` — tradução iniciada nesta etapa.
- `traduzido` — conteúdo convertido para pt-BR (ainda não revisado).
- `verificado` — revisado quanto a precisão técnica, fidelidade aos identificadores e formatação.

## Identificadores que NÃO devem ser traduzidos

Preserve sempre (regra geral), independentemente do arquivo:

- **Nomes de métodos/endpoints:** `album.getInfo`, `artist.getSimilar`, `auth.getSession`, `user.getTopTracks`, etc.
- **Parâmetros e campos JSON/XML:** `api_key`, `api_sig`, `mbid`, `autocorrect`, `username`, `lang`, `format`, `token`, `sk`, `secret`, `method`, `artist`, `track`, `album`, `tag`, `user`, `page`, `limit`, `#text`, `@attr`, `uts`, `size`, `name`, `url`, `image`, `similar`, `tags`, `bio`, `stats`, `listeners`, `playcount`, `registered`, etc.
- **Cabeçalhos HTTP:** `User-Agent`, `Retry-After`, `Content-Type`.
- **Códigos numéricos da API:** `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `13`, `16`, `17`, `26`, `29`; e códigos HTTP `200`, `201`, `204`, `400`, `403`, `404`, `410`, `429`, `500`.
- **URLs** (internas e externas), caminhos e nomes de arquivos: `https://ws.audioscrobbler.com/2.0/`, `https://www.last.fm/api/...`, `edit/master/docs`, `signature.md`, `getSession.md`, etc.
- **Comandos e nomes de ferramentas:** `mkdocs serve`, `mkdocs gh-deploy`, `pip install`, `python -m pip`, `git pull`, `mkdocs`, `mkdocs-material`.
- **Constantes e padrões:** `UTF-8`, `MD5`, `RFC 3986`, `ISO 639`, `XML`, `JSON`, `Mozilla`, `Discord`, `Last.fm`.
- **Diretivas de Markdown do MkDocs Material:** `!!! note`, `!!! warning`, `??? note`, `??? warning` (o tipo em inglês deve permanecer; apenas o título entre aspas pode ser traduzido).
- **Shortcodes de emoji do pymdownx:** `:white_check_mark:`, `:negative_squared_cross_mark:`.
- **Valores literais retornados pela API** em exemplos (ex.: `"User not found"`) — mantenha no original, pois refletem a resposta real.
- **Definições de referência de link** no rodapé (ex.: `[string]: https://...`).

## Divisão em 5 lotes (equilibrados por volume e complexidade)

| Lote | Escopo | Arquivos | Responsável |
|------|--------|----------|-------------|
| **Lote 1** (etapa atual) | Configuração, visão geral, instalação e documentação geral de referência | 5 | Este prompt |
| **Lote 2** | Autenticação, Álbum, Biblioteca e Geo | 11 | Prompt 2 |
| **Lote 3** | Artista e Gráficos (chart) | 11 | Prompt 3 |
| **Lote 4** | Faixas (track) e Tags | 13 | Prompt 4 |
| **Lote 5** | Usuário + revisão global de todos os lotes | 13 + revisão | Prompt 5 |

> O Lote 5 reserva espaço para os arquivos restantes (endpoint `user`, o maior) e para a revisão global de consistência terminológica e técnica.

## Inventário

| Arquivo | Categoria | Lote | Estado |
|---------|-----------|------|--------|
| `README.md` | Configuração / Introdução | 1 | traduzido |
| `mkdocs.yml` | Configuração / Navegação | 1 | traduzido |
| `docs/index.md` | Geral / Visão geral | 1 | traduzido |
| `docs/bugs.md` | Referência geral (comportamentos conhecidos) | 1 | traduzido |
| `docs/codes.md` | Referência geral (códigos de erro) | 1 | traduzido |
| `docs/auth/Desktop.md` | Autenticação | 2 | traduzido |
| `docs/auth/getSession.md` | Autenticação | 2 | vazio¹ |
| `docs/auth/getToken.md` | Autenticação | 2 | traduzido |
| `docs/auth/signature.md` | Autenticação | 2 | traduzido |
| `docs/album/getInfo.md` | Álbum | 2 | traduzido |
| `docs/album/getTags.md` | Álbum | 2 | traduzido |
| `docs/album/getTopTags.md` | Álbum | 2 | traduzido |
| `docs/album/search.md` | Álbum | 2 | traduzido |
| `docs/library/getArtists.md` | Biblioteca | 2 | traduzido |
| `docs/geo/getTopArtists.md` | Geográfico | 2 | traduzido |
| `docs/geo/getTopTracks.md` | Geográfico | 2 | traduzido |
| `docs/artist/getCorrection.md` | Artista | 3 | pendente |
| `docs/artist/getInfo.md` | Artista | 3 | pendente |
| `docs/artist/getSimilar.md` | Artista | 3 | pendente |
| `docs/artist/getTags.md` | Artista | 3 | pendente |
| `docs/artist/getTopAlbums.md` | Artista | 3 | pendente |
| `docs/artist/getTopTags.md` | Artista | 3 | pendente |
| `docs/artist/getTopTracks.md` | Artista | 3 | pendente |
| `docs/artist/search.md` | Artista | 3 | pendente |
| `docs/chart/getTopArtists.md` | Gráfico (chart) | 3 | pendente |
| `docs/chart/getTopTags.md` | Gráfico (chart) | 3 | pendente |
| `docs/chart/getTopTracks.md` | Gráfico (chart) | 3 | pendente |
| `docs/track/getCorrection.md` | Faixa (track) | 4 | pendente |
| `docs/track/getInfo.md` | Faixa (track) | 4 | pendente |
| `docs/track/getSimilar.md` | Faixa (track) | 4 | pendente |
| `docs/track/getTags.md` | Faixa (track) | 4 | pendente |
| `docs/track/getTopTags.md` | Faixa (track) | 4 | pendente |
| `docs/track/search.md` | Faixa (track) | 4 | pendente |
| `docs/tag/getInfo.md` | Tag | 4 | pendente |
| `docs/tag/getSimilar.md` | Tag | 4 | pendente |
| `docs/tag/getTopAlbums.md` | Tag | 4 | pendente |
| `docs/tag/getTopArtists.md` | Tag | 4 | pendente |
| `docs/tag/getTopTags.md` | Tag | 4 | pendente |
| `docs/tag/getTopTracks.md` | Tag | 4 | pendente |
| `docs/tag/getWeeklyChartList.md` | Tag | 4 | pendente |
| `docs/user/getFriends.md` | Usuário | 5 | pendente |
| `docs/user/getInfo.md` | Usuário | 5 | pendente |
| `docs/user/getLovedTracks.md` | Usuário | 5 | pendente |
| `docs/user/getPersonalTags.md` | Usuário | 5 | pendente |
| `docs/user/getRecentTracks.md` | Usuário | 5 | pendente |
| `docs/user/getTopAlbums.md` | Usuário | 5 | pendente |
| `docs/user/getTopArtists.md` | Usuário | 5 | pendente |
| `docs/user/getTopTags.md` | Usuário | 5 | pendente |
| `docs/user/getTopTracks.md` | Usuário | 5 | pendente |
| `docs/user/getWeeklyAlbumChart.md` | Usuário | 5 | pendente |
| `docs/user/getWeeklyArtistChart.md` | Usuário | 5 | pendente |
| `docs/user/getWeeklyChartList.md` | Usuário | 5 | pendente |
| `docs/user/getWeeklyTrackChart.md` | Usuário | 5 | pendente |

> ¹ `docs/auth/getSession.md` está vazio (0 bytes) tanto neste fork quanto no repositório original upstream (`lastfm-docs/api-docs`), portanto não há conteúdo humano a traduzir nesta etapa. O arquivo foi mantido vazio de propósito e será preenchido quando o upstream receber conteúdo.

## Progresso por etapa

- **Etapa 1 (atual):** README.md, mkdocs.yml, docs/index.md, docs/bugs.md, docs/codes.md — traduzidos.
- **Etapa 2 (concluída):** Lote 2 (auth, album, library, geo) — traduzido; `docs/auth/getSession.md` está vazio no repositório original upstream (0 bytes), não havendo conteúdo a traduzir.
- **Etapa 3:** Lote 3 (artist, chart).
- **Etapa 4:** Lote 4 (track, tag).
- **Etapa 5:** Lote 5 (user) + revisão global de todos os lotes.

## Notas de validação

- A compilação é feita com MkDocs (`mkdocs build` / `mkdocs serve`).
- Nenhuma alteração deve quebrar a navegação, os blocos de código, os links ou a estrutura da API documentada.
- Antes de marcar um arquivo como `verificado`, ele deve ser relido e comparado com o original quanto a identificadores preservados.
