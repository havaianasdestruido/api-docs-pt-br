Obtenha as faixas mais populares no Last.fm por país.

Não requer autenticação.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `country` | [string][string] | `none` | :white_check_mark: | O nome de um país, conforme definido pelo padrão de nomes de países ISO 3166-1.
| `location` | [string][string] | `none` | :negative_squared_cross_mark: | O nome de uma região metropolitana cujas paradas serão obtidas (deve estar dentro do país especificado).
| `limit` | [number][number] | 50 | :negative_squared_cross_mark: | O número de resultados a obter por página.
| `page` | [number][number] | 1 | :negative_squared_cross_mark: | O número da página a obter.
| `api_key` | [key][key] | `none` | :white_check_mark: | Uma chave de API do Last.fm.

## Respostas
Erros:

- 2 : Serviço inválido — este serviço não existe
- 3 : Método inválido — não há nenhum método com esse nome neste pacote
- 4 : Falha na autenticação — você não tem permissão para acessar o serviço
- 5 : Formato inválido — este serviço não existe nesse formato
- 6 : Parâmetros inválidos — falta um parâmetro obrigatório na solicitação
- 7 : Recurso especificado inválido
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
	| country   | Canada        |
	| limit     | 10            |
	| api_key   | YOUR_API_KEY  |
	| format    | json          |

	Status HTTP: `200 OK`

	```
	https://ws.audioscrobbler.com/2.0/?method=geo.getTopTracks&country=Canada&limit=10&api_key=YOUR_API_KEY&format=json
	```
	```json
	{
		"tracks": {
			"track": [
				{
					"name": "Mr. Brightside",
					"duration": "224",
					"listeners": "2764662",
					"mbid": "37d516ab-d61f-4bcb-9316-7a0b3eb845a8",
					"url": "https://www.last.fm/music/The+Killers/_/Mr.+Brightside",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "The Killers",
						"mbid": "95e1ead9-4d31-4808-a7ac-32c3614c116b",
						"url": "https://www.last.fm/music/The+Killers"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "0"
					}
				},
				{
					"name": "Smells Like Teen Spirit",
					"duration": "301",
					"listeners": "2913753",
					"mbid": "0ebe2d92-a11d-4b2b-9922-806383074ed7",
					"url": "https://www.last.fm/music/Nirvana/_/Smells+Like+Teen+Spirit",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Nirvana",
						"mbid": "9282c8b4-ca0b-4c6b-b7e3-4f7762dfc4d6",
						"url": "https://www.last.fm/music/Nirvana"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "1"
					}
				},
				{
					"name": "Can't Feel My Face",
					"duration": "0",
					"listeners": "1071711",
					"mbid": "",
					"url": "https://www.last.fm/music/The+Weeknd/_/Can%27t+Feel+My+Face",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "The Weeknd",
						"mbid": "c8b03190-306c-4120-bb0b-6f2ebfc06ea9",
						"url": "https://www.last.fm/music/The+Weeknd"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "2"
					}
				},
				{
					"name": "Seven Nation Army",
					"duration": "449",
					"listeners": "2096870",
					"mbid": "24cc8311-98fd-423a-bed1-97728f5eabc5",
					"url": "https://www.last.fm/music/The+White+Stripes/_/Seven+Nation+Army",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "The White Stripes",
						"mbid": "11ae9fbb-f3d7-4a47-936f-4c0a04d3b3b5",
						"url": "https://www.last.fm/music/The+White+Stripes"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "3"
					}
				},
				{
					"name": "The Less I Know the Better",
					"duration": "0",
					"listeners": "1448851",
					"mbid": "",
					"url": "https://www.last.fm/music/Tame+Impala/_/The+Less+I+Know+the+Better",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Tame Impala",
						"mbid": "63aa26c3-d59b-4da4-84ac-716b54f1ef4d",
						"url": "https://www.last.fm/music/Tame+Impala"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "4"
					}
				},
				{
					"name": "Karma Police",
					"duration": "0",
					"listeners": "2191927",
					"mbid": "0790ba6c-e0b1-4891-b82f-b4db9a5a927f",
					"url": "https://www.last.fm/music/Radiohead/_/Karma+Police",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Radiohead",
						"mbid": "a74b1b7f-71a5-4011-9441-d0b5e4122711",
						"url": "https://www.last.fm/music/Radiohead"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "5"
					}
				},
				{
					"name": "Creep",
					"duration": "239",
					"listeners": "2485207",
					"mbid": "d11fcceb-dfc5-4d19-b45d-f4e8f6d3eaa6",
					"url": "https://www.last.fm/music/Radiohead/_/Creep",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Radiohead",
						"mbid": "a74b1b7f-71a5-4011-9441-d0b5e4122711",
						"url": "https://www.last.fm/music/Radiohead"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "6"
					}
				},
				{
					"name": "Come as You Are",
					"duration": "208",
					"listeners": "2552473",
					"mbid": "e05035a3-14ac-4f88-a160-0a144530004e",
					"url": "https://www.last.fm/music/Nirvana/_/Come+as+You+Are",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Nirvana",
						"mbid": "9282c8b4-ca0b-4c6b-b7e3-4f7762dfc4d6",
						"url": "https://www.last.fm/music/Nirvana"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "7"
					}
				},
				{
					"name": "Feel Good Inc.",
					"duration": "221",
					"listeners": "2353558",
					"mbid": "5660558a-bfa7-416f-99d9-a34ca0a34515",
					"url": "https://www.last.fm/music/Gorillaz/_/Feel+Good+Inc.",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Gorillaz",
						"mbid": "e21857d5-3256-4547-afb3-4b6ded592596",
						"url": "https://www.last.fm/music/Gorillaz"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "8"
					}
				},
				{
					"name": "Africa",
					"duration": "236",
					"listeners": "1463507",
					"mbid": "d0b884c8-6100-4ca2-855f-5ef27d963807",
					"url": "https://www.last.fm/music/Toto/_/Africa",
					"streamable": {
						"#text": "0",
						"fulltrack": "0"
					},
					"artist": {
						"name": "Toto",
						"mbid": "aab5c954-cabe-432e-899e-1c4f99757327",
						"url": "https://www.last.fm/music/Toto"
					},
					"image": [
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/34s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "small"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/64s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "medium"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/174s/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "large"
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "extralarge"
						}
					],
					"@attr": {
						"rank": "9"
					}
				}
			],
			"@attr": {
				"country": "Canada",
				"page": "1",
				"perPage": "10",
				"totalPages": "1195347",
				"total": "11953466"
			}
		}
	}
	```

??? warning "Exemplo de resposta para um país inexistente"
    Status HTTP: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=geo.getTopTracks&country=Texas&limit=10&api_key=YOUR_API_KEY&format=json
    ```
    ```json
		{
			"error": 6,
			"message": "country param required",
			"links": []
		}
    ```

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create
