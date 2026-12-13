Obtém as tags aplicadas por um usuário individual a um álbum no Last.fm.

Não é necessária autenticação.

## Parâmetros
| Método | Tipo | Padrão | Obrigatório | Descrição 
| ------ | ---- | ------- | -------- | -----------
| `artist` | [string][string] | `none` | :white_check_mark: \* | O artista cujo álbum deve ser buscado.
| `album` | [string][string] | `none` | :white_check_mark: \* | O álbum que deve ser buscado.
| `mbid` | [string][string] | `none` | :negative_squared_cross_mark: | O MusicBrainz ID do álbum.
| `autocorrect` | [number][number] | 0 | :negative_squared_cross_mark: | Corrige automaticamente quaisquer erros no nome do artista.
| `user` | [string][string] | `none` | :negative_squared_cross_mark: | Se não estiver no modo autenticado, este campo deve ser fornecido com o usuário que deve ser pesquisado.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

\* Obrigatório, a menos que você esteja usando um MusicBrainz ID para o álbum.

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
    | artist    | Metallica     |
    | album     | Metallica     |
    | user      | Burdayy       |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.getTags&artist=Metallica&album=Metallica&user=Burdayy&api_key=YOUR_API_KEY&format=json
    ```

    ```json
    {
        "tags": {
            "tag": [
            {
                "name": "classic metal",
                "url": "https://www.last.fm/tag/classic+metal"
            }
            ],
            "@attr": {
            "artist": "Metallica",
            "album": "Metallica"
            }
        }
    }

    ```

??? warning "Exemplo de resposta de um artista/álbum que não existe"
    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.gettags&artist=ArtistThatDoesntExist&album=metallica&user=burdayy&api_key=YOUR_API_KEY&format=json
    ```
    ```json
    {
        "error": 6,
        "message": "Album not found",
        "links": []
    }
    ```
    
??? warning "Exemplo de resposta de um usuário que não existe"
    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.gettags&artist=metallica&album=metallica&user=UserThatDoesntExist&api_key=YOUR_API_KEY&format=json
    ```
    ```json
    {
        "error": 6,
        "message": "User not found",
        "links": []
    }
    ```

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create