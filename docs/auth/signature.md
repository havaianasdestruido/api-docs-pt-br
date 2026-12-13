Assinaturas são parâmetros adicionais que você deve incluir em chamadas da API que usam autenticação.

Elas consistem em quase todos os seus parâmetros concatenados em ordem alfabética e submetidos a hash MD5. Pode ser difícil acertá-las na primeira tentativa.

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

Com isso, crie uma única sequência longa com todas as chaves e valores.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKEN
```

---

Depois de criar essa sequência, basta adicionar o segredo obtido ao criar seu aplicativo Last.fm. 

Adicione o segredo sem uma chave; somente o valor é necessário. Neste exemplo, o segredo é `YOUR_SECRET`.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKENYOUR_SECRET
```

---

Agora, converta essa sequência para MD5. Use a codificação UTF-8.

Ao codificar a sequência acima, o resultado deve ser:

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


??? note "Example call to track.love"

    Observe que, para outros endpoints, você deve incluir todos os parâmetros (exceto `format`) na assinatura. Vamos usar `track.love` como exemplo.
    Uma chamada típica a `track.love` terá os seguintes parâmetros:

    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | api_sig   | XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
    | sk        | YOUR_SESSION_KEY                 |
    | format    | json                             |

    Assim, os parâmetros usados para gerar `api_sig` são:
    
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
    
    Observe que os valores não são codificados para URL. Use a codificação UTF-8 padrão.
    
    O MD5 desta sequência deve ser:
    
    ```
    800B8884B00C9343D1D425ED271E0F42
    ```
    
    Em seguida, o corpo completo da solicitação POST deve ser codificado como uma query string de URL GET:
    
    ```
    method=track.love&api_key=YOUR_API_KEY&artist=KITANO%20REM&track=RAINSICK&api_sig=800B8884B00C9343D1D425ED271E0F42&sk=YOUR_SESSION_KEY&format=json
    ```

## Code example: C\#

Para ajudar, veja uma implementação real: este exemplo é usado em [.fmbot](https://github.com/fmbot-discord/fmbot) for calls that need a signature.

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
