As assinaturas são um parâmetro adicional que você deve incluir em todas as chamadas da API que usam autenticação.

Elas são formadas por quase todos os parâmetros da solicitação, concatenados em ordem alfabética e convertidos em um hash MD5. Pode ser difícil acertá-las na primeira tentativa.

## Passo a passo: como criar uma assinatura ao obter uma chave de sessão

Estes são os parâmetros usados neste exemplo:

| Parâmetro | Valor                |
|-----------|--------------------- |
| method    | auth.getSession      |
| api_key   | YOUR_API_KEY         |
| token     | YOUR_REQUESTED_TOKEN |
| format    | json                 |

---

Reúna todos os parâmetros que deseja usar na chamada da API.

Agora, ordene-os alfabeticamente e exclua o parâmetro `format`.

| Parâmetro | Valor                |
|-----------|--------------------- |
| api_key   | YOUR_API_KEY         |
| method    | auth.getSession      |
| token     | YOUR_REQUESTED_TOKEN |

---

Agora, concatene todas as chaves e seus valores em uma única string.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKEN
```

---

Depois de montar essa string, basta adicionar o segredo obtido ao criar seu aplicativo do Last.fm.

Adicione esse segredo sem uma chave; somente o valor é necessário. Neste exemplo, o segredo é `YOUR_SECRET`.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKENYOUR_SECRET
```

---

Agora, calcule o hash MD5 dessa string. Use a codificação UTF-8.

Ao calcular o hash da string acima, você deve obter o seguinte valor:

```
94539006DE89B3C6B3C030BB1E52B9C4
```

---

Adicione essa assinatura aos parâmetros usando a chave `api_sig`. Os parâmetros finais devem ficar assim:

| Parâmetro | Valor                            |
|-----------|----------------------------------|
| method    | auth.getSession                  |
| api_key   | YOUR_API_KEY                     |
| token     | YOUR_REQUESTED_TOKEN             |
| format    | json                             |
| api_sig   | 94539006DE89B3C6B3C030BB1E52B9C4 |


??? note "Exemplo de chamada a track.love"

    Observe que, para outros endpoints, você deverá incluir na assinatura todos os parâmetros, exceto `format`. Como exemplo, usaremos track.love.
    Uma chamada típica a track.love terá os seguintes parâmetros:

    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | api_sig   | XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
    | sk        | YOUR_SESSION_KEY                 |
    | format    | json                             |

    Isso significa que os seguintes parâmetros serão usados para gerar `api_sig`:
    
    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | method    | track.love                       |
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | sk        | YOUR_SESSION_KEY                 |
    
    Eles devem ser ordenados alfabeticamente, e a chave secreta deve ser adicionada:
    
    ```
    api_keyYOUR_API_KEYartistKITANO REMmethodtrack.loveskYOUR_SESSION_KEYtrackRAINSICKYOUR_SECRET
    ```
    
    Observe que os valores não estão codificados para URL. Use a codificação UTF-8 padrão.
    
    O hash MD5 disso deve ser:
    
    ```
    800B8884B00C9343D1D425ED271E0F42
    ```
    
    Em seguida, o corpo completo da solicitação POST deve ser codificado como uma query string de URL GET:
    
    ```
    method=track.love&api_key=YOUR_API_KEY&artist=KITANO%20REM&track=RAINSICK&api_sig=800B8884B00C9343D1D425ED271E0F42&sk=YOUR_SESSION_KEY&format=json
    ```

## Exemplo de código: C\#

Para ver uma implementação real, segue um exemplo usado no [.fmbot](https://github.com/fmbot-discord/fmbot) em chamadas que exigem uma assinatura.

```csharp

if (generateSignature)
{
    var signature = new StringBuilder();

    foreach (var (key, value) in parameters
                                    .OrderBy(o => o.Key)
                                    .Where(w => !w.Key.Contains("format")))
    {
        signature.Append(key);
        signature.Append(value);
    }

    signature.Append(this._secret);

    parameters.Add("api_sig", CreateMd5(signature.ToString()));
}
```

Função que cria o hash MD5:

```csharp
private static string CreateMd5(string input)
{
    using var md5 = System.Security.Cryptography.MD5.Create();
    var inputBytes = Encoding.UTF8.GetBytes(input);
    var hashBytes = md5.ComputeHash(inputBytes);

    var sb = new StringBuilder();
    foreach (var t in hashBytes)
    {
        sb.Append(t.ToString("X2"));
    }
    return sb.ToString();
}
```
