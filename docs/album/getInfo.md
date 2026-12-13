Obtém os metadados e a lista de faixas de um álbum no Last.fm usando o nome do álbum ou um MusicBrainz ID.

Não é necessária autenticação.

## Parâmetros
| Método | Tipo | Padrão | Obrigatório | Descrição 
| ------ | ---- | ------- | -------- | -----------
| `artist` | [string][string] | `none` | :white_check_mark: \* | O artista cujo álbum deve ser buscado.
| `album` | [string][string] | `none` | :white_check_mark: \* | O álbum que deve ser buscado.
| `mbid` | [string][string] | `none` | :negative_squared_cross_mark: | O MusicBrainz ID do álbum.
| `autocorrect` | [number][number] | 0 | :negative_squared_cross_mark: | Corrige automaticamente quaisquer erros no nome do artista.
| `lang` | [string][string] | en | :negative_squared_cross_mark: | O idioma que será usado na resposta para a biografia. Requer um código ISO 639 alfa-1.
| `username` | [string][string] | `none` | :negative_squared_cross_mark: | O usuário no contexto da requisição. Se enviado, fornecerá informações sobre o usuário para o álbum solicitado.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

\* Obrigatório, a menos que você esteja usando um MusicBrainz ID para o álbum.

## Respostas
Erros:

- 2 : Serviço inválido - Este serviço não existe
- 3 : Método inválido - Nenhum método com esse nome neste pacote
- 4 : Falha de autenticação - Você não tem permissões para acessar o serviço
- 5 : Formato inválido - Este serviço não existe nesse formato
- 6 : Parâmetros inválidos - Sua requisição está faltando um parâmetro obrigatório
- 7 : Recurso inválido especificado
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
    
## Atributos

duration - em segundos

## Exemplos

??? note "Exemplo de resposta"

    | Parâmetro | Valor         |
    | --------- | ------------- |
    | artist    | Metallica     |
    | album     | Metallica     |
    | lang      | de            |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.getInfo&artist=Metallica&album=Metallica&lang=de&api_key=YOUR_API_KEY&format=json
    ```

    ```json
    {
    "album": {
        "name": "Metallica",
        "artist": "Metallica",
        "mbid": "6e729716-c0eb-3f50-a740-96ac173be50d",
        "url": "https://www.last.fm/music/Metallica/Metallica",
        "image": [
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/34s/dd396f972110a303a4970a9b9daaf719.png",
            "size": "small"
        },
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/64s/dd396f972110a303a4970a9b9daaf719.png",
            "size": "medium"
        },
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/174s/dd396f972110a303a4970a9b9daaf719.png",
            "size": "large"
        },
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/dd396f972110a303a4970a9b9daaf719.png",
            "size": "extralarge"
        },
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/dd396f972110a303a4970a9b9daaf719.png",
            "size": "mega"
        },
        {
            "#text": "https://lastfm.freetls.fastly.net/i/u/300x300/dd396f972110a303a4970a9b9daaf719.png",
            "size": ""
        }
        ],
        "listeners": "1290895",
        "playcount": "29408961",
        "tracks": {
        "track": [
            {
            "name": "Enter Sandman",
            "url": "https://www.last.fm/music/Metallica/_/Enter+Sandman",
            "duration": "382",
            "@attr": {
                "rank": "1"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Sad but True",
            "url": "https://www.last.fm/music/Metallica/_/Sad+but+True",
            "duration": "324",
            "@attr": {
                "rank": "2"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Holier Than Thou",
            "url": "https://www.last.fm/music/Metallica/_/Holier+Than+Thou",
            "duration": "227",
            "@attr": {
                "rank": "3"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "The Unforgiven",
            "url": "https://www.last.fm/music/Metallica/_/The+Unforgiven",
            "duration": "386",
            "@attr": {
                "rank": "4"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Wherever I May Roam",
            "url": "https://www.last.fm/music/Metallica/_/Wherever+I+May+Roam",
            "duration": "402",
            "@attr": {
                "rank": "5"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Don't Tread on Me",
            "url": "https://www.last.fm/music/Metallica/_/Don%27t+Tread+on+Me",
            "duration": "239",
            "@attr": {
                "rank": "6"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Through the Never",
            "url": "https://www.last.fm/music/Metallica/_/Through+the+Never",
            "duration": "241",
            "@attr": {
                "rank": "7"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Nothing Else Matters",
            "url": "https://www.last.fm/music/Metallica/_/Nothing+Else+Matters",
            "duration": "341",
            "@attr": {
                "rank": "8"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "Of Wolf and Man",
            "url": "https://www.last.fm/music/Metallica/_/Of+Wolf+and+Man",
            "duration": "256",
            "@attr": {
                "rank": "9"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "The God That Failed",
            "url": "https://www.last.fm/music/Metallica/_/The+God+That+Failed",
            "duration": "305",
            "@attr": {
                "rank": "10"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "My Friend of Misery",
            "url": "https://www.last.fm/music/Metallica/_/My+Friend+of+Misery",
            "duration": "407",
            "@attr": {
                "rank": "11"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            },
            {
            "name": "The Struggle Within",
            "url": "https://www.last.fm/music/Metallica/_/The+Struggle+Within",
            "duration": "231",
            "@attr": {
                "rank": "12"
            },
            "streamable": {
                "#text": "0",
                "fulltrack": "0"
            },
            "artist": {
                "name": "Metallica",
                "mbid": "65f4f0c5-ef9e-490c-aee3-909e7ae6b2ab",
                "url": "https://www.last.fm/music/Metallica"
            }
            }
        ]
        },
        "tags": {
        "tag": [
            {
            "name": "albums I own",
            "url": "https://www.last.fm/tag/albums+I+own"
            },
            {
            "name": "heavy metal",
            "url": "https://www.last.fm/tag/heavy+metal"
            },
            {
            "name": "metal",
            "url": "https://www.last.fm/tag/metal"
            },
            {
            "name": "thrash metal",
            "url": "https://www.last.fm/tag/thrash+metal"
            },
            {
            "name": "hard rock",
            "url": "https://www.last.fm/tag/hard+rock"
            }
        ]
        },
        "wiki": {
        "published": "06 Oct 2008, 13:22",
        "summary": "Metallica ist das fünfte Studioalbum der gleichnamigen US-amerikanischen Heavy-Metal-Band Metallica. Es erschien am 12. August 1991 bei Elektra Records und wird aufgrund seines schlichten, fast komplett schwarzen Covers häufig The Black Album genannt. Das hauptsächlich vom Kanadier Bob Rock produzierte Album markierte einen Wendepunkt in der musikalischen Entwicklung der Band. Nachdem die Lieder zuvor immer länger und progressiver geworden waren, schrieb die Band nun einfacher arrangierte, kürzere und eingängigere Songs. <a href=\"https://www.last.fm/music/Metallica/Metallica\">Read more on Last.fm</a>.",
        "content": "Metallica ist das fünfte Studioalbum der gleichnamigen US-amerikanischen Heavy-Metal-Band Metallica. Es erschien am 12. August 1991 bei Elektra Records und wird aufgrund seines schlichten, fast komplett schwarzen Covers häufig The Black Album genannt. Das hauptsächlich vom Kanadier Bob Rock produzierte Album markierte einen Wendepunkt in der musikalischen Entwicklung der Band. Nachdem die Lieder zuvor immer länger und progressiver geworden waren, schrieb die Band nun einfacher arrangierte, kürzere und eingängigere Songs.\n\nMit weltweit über 28 Millionen verkauften Einheiten, davon über 16 Millionen in den USA, ist Metallica bis heute das meistverkaufte Metal-Album. In zehn Ländern erreichte es Platz eins der jeweiligen Albumcharts. 1992 erhielten Metallica den Grammy Award in der Kategorie Best Metal Performance. <a href=\"https://www.last.fm/music/Metallica/Metallica\">Read more on Last.fm</a>. User-contributed text is available under the Creative Commons By-SA License; additional terms may apply."
        }
    }
    }

    ```

??? warning "Exemplo de resposta de um artista/álbum que não existe"
    HTTP status: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=album.getinfo&api_key=YOUR_API_KEY&artist=metallica&album=albumthatdoesnotexist&format=json
    ```
    ```json
    {
        "error": 6,
        "message": "Album not found",
        "links": []
    }   
    ```

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create