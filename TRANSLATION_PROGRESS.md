# Progresso da Tradução para Português Brasileiro

Tradução da documentação não oficial da API do Last.fm (api-docs-pt-br).

## Identificadores técnicos que NÃO devem ser traduzidos

- Nomes de métodos da API (ex: `album.getInfo`, `artist.search`, `track.love`)
- Nomes de parâmetros (ex: `api_key`, `api_sig`, `format`, `mbid`, `autocorrect`)
- Campos JSON/XML (`#text`, `@attr`, `listeners`, `playcount`, `name`, `url`, etc.)
- Códigos HTTP e status codes (ex: `200 OK`, `404 NOT FOUND`, `429 Too Many Requests`)
- Códigos de erro do Last.fm (ex: `Error Code 2`, `Error Code 6`)
- URLs e endpoints (ex: `ws.audioscrobbler.com/2.0/`, `www.last.fm/api/`)
- Comandos (ex: `mkdocs serve`, `mkdocs gh-deploy`, `pip install`)
- Nomes de arquivos e caminhos
- Identificadores como chaves de API, tokens, sessões
- Nomes de serviços e protocolos (HTTP, MD5, UTF-8, JSON, XML, ISO 639, RFC 3986)
- Emojis Markdown (`:white_check_mark:`, `:negative_squared_cross_mark:`)
- Blocos de código e exemplos executáveis
- Links externos e internos

---

## Inventário completo

### Lote 1 — Arquivos raiz, configuração e documentação geral (FASE 1)

| Arquivo | Categoria | Etapa | Estado |
|---------|-----------|-------|--------|
| `README.md` | Raiz — instruções do projeto | Fase 1 | traduzido |
| `mkdocs.yml` | Configuração — textos de interface | Fase 1 | traduzido |
| `docs/index.md` | Documentação geral — introdução | Fase 1 | traduzido |
| `docs/bugs.md` | Documentação geral — bugs conhecidos | Fase 1 | traduzido |
| `docs/codes.md` | Documentação geral — códigos de erro | Fase 1 | traduzido |

### Lote 2 — Autenticação e endpoints `user` (FASE 2)

| Arquivo | Categoria | Etapa | Estado |
|---------|-----------|-------|--------|
| `docs/auth/Desktop.md` | Documentação de API — auth | Fase 2 | pendente |
| `docs/auth/getSession.md` | Documentação de API — auth | Fase 2 | pendente (arquivo vazio) |
| `docs/auth/getToken.md` | Documentação de API — auth | Fase 2 | pendente |
| `docs/auth/signature.md` | Documentação de API — auth | Fase 2 | pendente |
| `docs/user/getFriends.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getInfo.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getLovedTracks.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getPersonalTags.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getRecentTracks.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getTopAlbums.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getTopArtists.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getTopTags.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getTopTracks.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getWeeklyAlbumChart.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getWeeklyArtistChart.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getWeeklyChartList.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/user/getWeeklyTrackChart.md` | Documentação de API — user | Fase 2 | pendente |
| `docs/library/getArtists.md` | Documentação de API — library | Fase 2 | pendente |

### Lote 3 — Endpoints `artist` e `album` (FASE 3)

| Arquivo | Categoria | Etapa | Estado |
|---------|-----------|-------|--------|
| `docs/artist/getCorrection.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getInfo.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getSimilar.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getTags.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getTopAlbums.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getTopTags.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/getTopTracks.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/artist/search.md` | Documentação de API — artist | Fase 3 | pendente |
| `docs/album/getInfo.md` | Documentação de API — album | Fase 3 | pendente |
| `docs/album/getTags.md` | Documentação de API — album | Fase 3 | pendente |
| `docs/album/getTopTags.md` | Documentação de API — album | Fase 3 | pendente |
| `docs/album/search.md` | Documentação de API — album | Fase 3 | pendente |

### Lote 4 — Endpoints `track`, `tag`, `chart`, `geo` e `library` (FASE 4)

| Arquivo | Categoria | Etapa | Estado |
|---------|-----------|-------|--------|
| `docs/track/getCorrection.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/track/getInfo.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/track/getSimilar.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/track/getTags.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/track/getTopTags.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/track/search.md` | Documentação de API — track | Fase 4 | pendente |
| `docs/tag/getInfo.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getSimilar.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getTopAlbums.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getTopArtists.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getTopTags.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getTopTracks.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/tag/getWeeklyChartList.md` | Documentação de API — tag | Fase 4 | pendente |
| `docs/chart/getTopArtists.md` | Documentação de API — chart | Fase 4 | pendente |
| `docs/chart/getTopTags.md` | Documentação de API — chart | Fase 4 | pendente |
| `docs/chart/getTopTracks.md` | Documentação de API — chart | Fase 4 | pendente |
| `docs/geo/getTopArtists.md` | Documentação de API — geo | Fase 4 | pendente |
| `docs/geo/getTopTracks.md` | Documentação de API — geo | Fase 4 | pendente |

### Lote 5 — Revisão global e ajustes finais (FASE 5)

| Arquivo | Categoria | Etapa | Estado |
|---------|-----------|-------|--------|
| Todos os arquivos acima | Revisão | Fase 5 | pendente |

---

## Resumo

- **Total de arquivos a traduzir:** 51 (incluindo README.md e mkdocs.yml)
- **Fase 1 concluída:** 5 arquivos traduzidos
- **Próxima fase:** Lote 2 — autenticação e endpoints `user`
