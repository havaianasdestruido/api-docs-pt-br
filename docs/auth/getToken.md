Obtenha um token temporário não autorizado para uma conta de API; isso se aplica apenas à autorização de aplicativos que não são web.

## Parâmetros
| Parâmetro | Tipo | Padrão | Obrigatório | Descrição
| ------ | ---- | ------- | -------- | -----------
| `api_key` | [string][string] | `none` | :white_check_mark: | Uma chave de API do Last.fm.
| `api_sig` | [string][string] | `none` | :white_check_mark: | Uma assinatura de método do Last.fm; veja [signature](signature.md)

## Respostas
Erros:  

- 8 : Houve um erro ao conceder o token de requisição. Tente novamente mais tarde  
- 2 : Serviço inválido - Este serviço não existe  
- 3 : Método inválido - Não há método com esse nome neste pacote  
- 4 : Falha de autenticação - Você não tem permissão para acessar o serviço  
- 5 : Formato inválido - Este serviço não existe nesse formato  
- 6 : Parâmetros inválidos - Sua requisição não tem um parâmetro obrigatório  
- 7 : Recurso inválido especificado  
- 8 : Operação falhou - Algo mais deu errado  
- 9 : Chave de sessão inválida - Autentique-se novamente  
- 10 : Chave de API inválida - Você precisa receber uma chave válida do last.fm  
- 11 : Serviço offline - Este serviço está temporariamente offline. Tente novamente mais tarde.  
- 13 : Assinatura de método inválida fornecida  
- 16 : Ocorreu um erro temporário ao processar sua requisição. Tente novamente  
- 26 : Chave de API suspensa - O acesso da sua conta foi suspenso; entre em contato com o Last.fm  
- 29 : Limite de requisições excedido - Seu IP fez muitas requisições em um curto período  

## Exemplos

??? note "Exemplo de resposta XML"
    | Parâmetro | Valor         |
    | --------- | ------------- |
    | api_key   | YOUR_API_KEY  |

    HTTP status: `200 OK`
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
    
    HTTP status: `200 OK`
    ```
    http://ws.audioscrobbler.com/2.0/?method=auth.gettoken&api_key=YOUR_API_KEY&format=json
    ```
    ```json
      {
        "token":"cf45fe5a3e3cebe168480a086d7fe481"
      }
    ```

??? note "O que fazer com o token?" 
    Esse token pode então ser usado para autenticar um usuário, pedindo que ele autorize por meio do link de autenticação, informando esse token e sua api key como parâmetros.

    | Parâmetro | Valor           |
    | --------- | --------------- |
    | api_key   | YOUR_API_KEY    |
    | token     | REQUESTED_TOKEN |
    
    ```
    http://www.last.fm/api/auth/?api_key=YOUR_API_KEY&token=REQUESTED_TOKEN
    ```

    Depois que o usuário autorizar por meio desta url, você pode usar [getSession](getSession.md)


[string]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
