Obtenha as tags aplicadas por um usuário a um álbum no Last.fm.

Não requer autenticação.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `artist` | [string][string] | `none` | :white_check_mark: \* | O artista cujo álbum deve ser obtido.
| `album` | [string][string] | `none` | :white_check_mark: \* | O álbum que deve ser obtido.
| `mbid` | [string][string] | `none` | :negative_squared_cross_mark: | O ID do MusicBrainz do álbum.
| `autocorrect` | [number][number] | 0 | :negative_squared_cross_mark: | Corrige automaticamente eventuais erros no nome do artista.
| `user` | [string][string] | `none` | :negative_squared_cross_mark: | Se não estiver no modo autenticado, informe neste campo o usuário que será consultado.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

\* Obrigatório, a menos que você esteja usando um ID do MusicBrainz para o álbum.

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
    | artist    | Metallica     |
    | album     | Metallica     |
    | user      | Burdayy       |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    Status HTTP: `200 OK`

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

??? warning "Exemplo de resposta para um artista/álbum inexistente"
    Status HTTP: `200 OK`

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

??? warning "Exemplo de resposta para um usuário inexistente"
    Status HTTP: `200 OK`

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