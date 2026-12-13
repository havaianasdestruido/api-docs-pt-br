Obtém as tags principais de um álbum no Last.fm, ordenadas por popularidade.

Não é necessária autenticação.

## Parâmetros
| Método | Tipo | Padrão | Obrigatório | Descrição 
| ------ | ---- | ------- | -------- | -----------
| `album` | [string][string] | `none` | :white_check_mark: | O álbum que deve ser buscado.
| `limit` | [number][number] | 30 | :negative_squared_cross_mark: | O número de resultados a buscar por página.
| `page` | [number][number] | 1 | :negative_squared_cross_mark: | O número da página a buscar.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

## Respostas
Erros:

- 6 : Parâmetros inválidos - Sua requisição está faltando um parâmetro obrigatório
- 8 : Falha na operação - Algo mais deu errado
- 9 : Chave de sessão inválida - Por favor, autentique-se novamente
- 10 : Chave de API inválida - Você deve obter uma chave válida do last.fm
- 11 : Serviço offline - Este serviço está temporariamente offline. Tente novamente mais tarde.
- 13 : Assinatura de método inválida fornecida
- 16 : Houve um erro temporário ao processar sua requisição. Tente novamente
- 26 : Chave de API suspensa - O acesso para sua conta foi suspenso, por favor contate o Last.fm
- 29 : Limite de requisições excedido - Seu IP fez muitas requisições em um curto período

!!! Warning
    Esta chamada de API retorna códigos de status HTTP 200 OK mesmo quando a resposta contém um erro.
    
## Exemplos

??? note "Exemplo de resposta"

    | Parâmetro | Valor         |
    | --------- | ------------- |
    | album     | Greatest Hits |
    | page      | 2             |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.search&album=Greatest%20Hits&page=2&api_key=YOUR_API_KEY&format=json
    ```

    ```json
    {
    "results": {
        "opensearch:Query": {
        "#text": "",
        "role": "request",
        "searchTerms": "greatest hits",
        "startPage": "2"
        },
        "opensearch:totalResults": "1068391",
        "opensearch:startIndex": "50",
        "opensearch:itemsPerPage": "50",
        "album": [
        {
          "name": "Greatest Hits",
          "artist": "Simply Red",
          "url": "https://www.last.fm/music/Simply+Red/Greatest+Hits",
          "image": [
            {
              "#text": "https://lastfm.freetls.fastly.net/i/u/34s/d6a2c56c7b6295e99c8213987363d8ff.png",
              "size": "small"
            },
            {
              "#text": "https://lastfm.freetls.fastly.net/i/u/64s/d6a2c56c7b6295e99c8213987363d8ff.png",
              "size": "medium"
            },
            {
              "#text": "https://lastfm.freetls.fastly.net/i/u/174s/d6a2c56c7b6295e99c8213987363d8ff.png",
              "size": "large"
            },
            {
              "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/d6a2c56c7b6295e99c8213987363d8ff.png",
              "size": "extralarge"
            }
          ],
          "streamable": "0",
          "mbid": "fb871fa5-23f2-387a-be2a-c3f1ad074393"
        },
        ]

        "@attr": {
        "for": "greatest hits"
        }
      }
    }
    ```

??? warning "Exemplo de resposta de um álbum que não existe"
    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.search&album=albumthatdoesntexist&page=2&api_key=YOUR_API_KEY&format=json
    ```
    ```json
    {
        "results": {
        "opensearch:Query": {
        "#text": "",
        "role": "request",
        "searchTerms": "albumthatdoesntexist",
        "startPage": "2"
        },
        "opensearch:totalResults": "0",
        "opensearch:startIndex": "50",
        "opensearch:itemsPerPage": "50",
        "albummatches": {
        "album": []
        },
        "@attr": {
        "for": "albumthatdoesntexist"
        }
      }
    }
    ```

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create