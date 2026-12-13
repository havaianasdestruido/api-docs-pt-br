Uma lista paginada de todos os artistas na biblioteca de um usuário, com contagens de reproduções e contagens de tags.

Não é necessária autenticação.

## Parâmetros
| Método | Tipo | Padrão | Obrigatório | Descrição 
| ------ | ---- | ------- | -------- | -----------
| `user` | [string][string] | `none` | :white_check_mark: | O usuário cuja biblioteca você deseja buscar.
| `limit` | [number][number] | 50  | :negative_squared_cross_mark: | O número de resultados a buscar por página. Máximo 2000.
| `page` | [number][number] | 1 | :negative_squared_cross_mark: | O número da página a buscar.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

## Respostas
Erros:

- 6 : Parâmetros inválidos - Sua requisição estava faltando um parâmetro obrigatório, o parâmetro não foi encontrado ou teve 0 resultados
- 8 : Falha na operação - Algo mais deu errado  
- 9 : Chave de sessão inválida - Por favor, autentique-se novamente  
- 10 : Chave de API inválida - Você deve obter uma chave válida do last.fm  
- 11 : Serviço offline - Este serviço está temporariamente offline. Tente novamente mais tarde.  
- 13 : Assinatura de método inválida fornecida  
- 16 : Houve um erro temporário ao processar sua requisição. Tente novamente  
- 26 : Chave de API suspensa - O acesso para sua conta foi suspenso, por favor contate o Last.fm  
- 29 : Limite de requisições excedido - Seu IP fez muitas requisições em um curto período  

## Exemplos
??? note "Exemplo de resposta"

    | Parâmetro | Valor        |
    | --------- | ------------ |
    | user      | aidan-       |
    | limit     | 2            |
    | api_key   | YOUR_API_KEY |
    | format    | json         |

    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=library.getArtists&user=aidan-&limit=2&api_key=YOUR_API_KEY&format=json
    ```

    ```json
    {
        "artists": {
            "artist": [
            {
                "url": "https://www.last.fm/music/Queen",
                "mbid": "5eecaf18-02ec-47af-a4f2-7831db373419",
                "tagcount": "0",
                "playcount": "1511",
                "streamable": "0",
                "name": "Queen",
                "image": [
                {
                    "size": "small",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "medium",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "large",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "extralarge",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "mega",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png"
                }
                ]
            },
            {
                "url": "https://www.last.fm/music/Videoclub",
                "mbid": "f4903035-e9cd-4b7f-b462-0447b0cd490a",
                "tagcount": "0",
                "playcount": "1123",
                "streamable": "0",
                "name": "Videoclub",
                "image": [
                {
                    "size": "small",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "medium",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "large",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "extralarge",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png"
                },
                {
                    "size": "mega",
                    "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png"
                }
                ]
            }
            ],
            "@attr": {
            "page": "1",
            "total": "1931",
            "user": "aidan-",
            "perPage": "2",
            "totalPages": "966"
            }
        }
    }
    
    ```

!!! warning
    Para usar os parâmetros `from` e `to`, você deve declarar **ambos**, caso contrário serão tratados sem data de início ou de término.

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create