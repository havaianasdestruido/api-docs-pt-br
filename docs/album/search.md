Obtenha as principais tags de um álbum no Last.fm, ordenadas por popularidade.

Não requer autenticação.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `album` | [string][string] | `none` | :white_check_mark: | O álbum que deve ser obtido.
| `limit` | [number][number] | 30 | :negative_squared_cross_mark: | O número de resultados a obter por página.
| `page` | [number][number] | 1 | :negative_squared_cross_mark: | O número da página a obter.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

## Respostas
Erros:

- 6 : Parâmetros inválidos — falta um parâmetro obrigatório na solicitação
- 8 : Falha na operação — ocorreu outro problema
- 9 : Chave de sessão inválida — autentique-se novamente
- 10 : Chave de API inválida — você precisa obter uma chave válida do Last.fm
- 11 : Serviço indisponível — este serviço está temporariamente fora do ar. Tente novamente mais tarde.
- 13 : A assinatura de método fornecida é inválida
- 16 : Ocorreu um erro temporário ao processar sua solicitação. Tente novamente
- 26 : Chave de API suspensa — o acesso da sua conta foi suspenso; entre em contato com o Last.fm
- 29 : Limite de taxa excedido — seu endereço IP fez solicitações demais em um curto período

!!! warning "Aviso"
    Esta chamada da API retorna o código de status HTTP 200 OK mesmo quando a resposta contém um erro.

## Exemplos

??? note "Exemplo de resposta"

    | Parâmetro | Valor         |
    | --------- | ------------- |
    | album     | Greatest Hits |
    | page      | 2             |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    Status HTTP: `200 OK`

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

??? warning "Exemplo de resposta para um álbum inexistente"
    Status HTTP: `200 OK`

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