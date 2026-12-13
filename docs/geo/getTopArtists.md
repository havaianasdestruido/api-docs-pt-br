Obtenha os artistas mais populares no Last.fm por país.

Não requer autenticação.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `country` | [string][string] | `none` | :white_check_mark: | O nome de um país, conforme definido pelo padrão de nomes de países ISO 3166-1.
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
	https://ws.audioscrobbler.com/2.0/?method=geo.getTopArtists&country=Canada&limit=10&api_key=YOUR_API_KEY&format=json
	```
	```json
	{
		"topartists": {
			"artist": [
				{
					"name": "Radiohead",
					"listeners": "6075666",
					"mbid": "a74b1b7f-71a5-4011-9441-d0b5e4122711",
					"url": "https://www.last.fm/music/Radiohead",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "The Weeknd",
					"listeners": "3389182",
					"mbid": "c8b03190-306c-4120-bb0b-6f2ebfc06ea9",
					"url": "https://www.last.fm/music/The+Weeknd",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "David Bowie",
					"listeners": "4312121",
					"mbid": "5441c29d-3602-4898-b1a1-b77fa23b8e50",
					"url": "https://www.last.fm/music/David+Bowie",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "The Beatles",
					"listeners": "4923466",
					"mbid": "b10bbbfc-cf9e-42e0-be17-e2c3e1d2600d",
					"url": "https://www.last.fm/music/The+Beatles",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Drake",
					"listeners": "5037233",
					"mbid": "b49b81cc-d5b7-4bdd-aadb-385df8de69a6",
					"url": "https://www.last.fm/music/Drake",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Coldplay",
					"listeners": "6980934",
					"mbid": "cc197bad-dc9c-440d-a5b5-d52ba2e14234",
					"url": "https://www.last.fm/music/Coldplay",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Kanye West",
					"listeners": "6097008",
					"mbid": "164f0d73-1234-4e2c-8743-d77bf2191051",
					"url": "https://www.last.fm/music/Kanye+West",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Daft Punk",
					"listeners": "4899705",
					"mbid": "056e4f3e-d505-4dad-8ec1-d04f521cbb56",
					"url": "https://www.last.fm/music/Daft+Punk",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Queen",
					"listeners": "5451558",
					"mbid": "420ca290-76c5-41af-999e-564d7c71f1a7",
					"url": "https://www.last.fm/music/Queen",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				},
				{
					"name": "Rihanna",
					"listeners": "6225146",
					"mbid": "db36a76f-4cdf-43ac-8cd0-5e48092d2bae",
					"url": "https://www.last.fm/music/Rihanna",
					"streamable": "0",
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
						},
						{
							"#text": "https://lastfm.freetls.fastly.net/i/u/300x300/2a96cbd8b46e442fc41c2b86b821562f.png",
							"size": "mega"
						}
					]
				}
			],
			"@attr": {
				"country": "Canada",
				"page": "1",
				"perPage": "10",
				"totalPages": "147425",
				"total": "1474249"
			}
		}
	}
	```

??? warning "Exemplo de resposta para um país inexistente"
    Status HTTP: `200 OK`

    ```
    https://ws.audioscrobbler.com/2.0/?method=geo.getTopArtists&country=Texas&limit=10&api_key=YOUR_API_KEY&format=json
    ```
		```json
		{
			"error": 6,
			"message": "country param invalid",
			"links": []
		}
		```

[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
[key]: https://www.last.fm/api/account/create
