Obtenha um token temporário ainda não autorizado para uma conta da API. Isso se aplica somente à autorização de aplicativos que não são web.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `api_key` | [string][string] | `none` | :white_check_mark: | Uma chave de API do Last.fm.
| `api_sig` | [string][string] | `none` | :white_check_mark: | Uma assinatura de método do Last.fm; consulte [signature](signature.md)

## Respostas
Erros:

- 8 : Ocorreu um erro ao conceder o token de solicitação. Tente novamente mais tarde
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

## Exemplos

??? note "Exemplo de resposta XML"
    | Parâmetro | Valor         |
    | --------- | ------------- |
    | api_key   | YOUR_API_KEY  |

    Status HTTP: `200 OK`
    ```
    http://ws.audioscrobbler.com/2.0/?method=auth.gettoken&api_key=YOUR_API_KEY
    ```
    ```xml
      <lfm status="ok">
        <token>cf45fe5a3e3cebe168480a086d7fe481</token>
      </lfm>
    ```

??? note "Exemplo de resposta JSON"
    | Parâmetro | Valor         |
    | --------- | ------------- |
    | api_key   | YOUR_API_KEY  |
    | format    | json          |

    Status HTTP: `200 OK`
    ```
    http://ws.audioscrobbler.com/2.0/?method=auth.gettoken&api_key=YOUR_API_KEY&format=json
    ```
    ```json
      {
        "token":"cf45fe5a3e3cebe168480a086d7fe481"
      }
    ```

??? note "O que fazer com o token?"
    Em seguida, esse token pode ser usado para autenticar um usuário. Solicite que o usuário autorize o acesso pelo link de autenticação, usando esse token e sua chave de API como parâmetros.

    | Parâmetro | Valor           |
    | --------- | --------------- |
    | api_key   | YOUR_API_KEY    |
    | token     | REQUESTED_TOKEN |

    ```
    http://www.last.fm/api/auth/?api_key=YOUR_API_KEY&token=REQUESTED_TOKEN
    ```

    Depois que o usuário autorizar o acesso por essa URL, você poderá usar [getSession](getSession.md)


[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String