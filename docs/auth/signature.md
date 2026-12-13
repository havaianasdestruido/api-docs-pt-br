Assinaturas são parâmetros adicionais que você precisa incluir em todas as chamadas da API que usam autenticação.

Elas consistem em quase todos os seus parâmetros reunidos, em ordem alfabética, e submetidos a um hash MD5. Pode ser difícil acertar na primeira tentativa.

## Passo a passo: como criar uma assinatura ao obter uma chave de sessão

Estes são os parâmetros que usaremos neste exemplo:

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

Agora, reúna todas as chaves e valores em uma única string longa.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKEN
```

---

Com essa string pronta, basta adicionar o segredo obtido ao criar seu aplicativo do Last.fm.

Adicione esse segredo sem uma chave; somente o valor é necessário. Neste exemplo, nosso segredo é `YOUR_SECRET`.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKENYOUR_SECRET
```

---

Agora, você precisa converter essa string para MD5. Use a codificação UTF-8.

Ao codificar a string acima, você deverá obter o seguinte valor:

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

    Observe que, para outros endpoints, você deverá incluir na assinatura todos os parâmetros, exceto `format`. Vamos usar track.love como exemplo.
    Uma chamada típica a track.love terá os seguintes parâmetros:

    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | api_sig   | XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
    | sk        | YOUR_SESSION_KEY                 |
    | format    | json                             |

    Isso significa que usaremos os seguintes parâmetros para gerar `api_sig`:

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

    O MD5 dessa string deve ser:

    ```
    800B8884B00C9343D1D425ED271E0F42
    ```

    Em seguida, o corpo completo da solicitação POST deve ser codificado como uma query string de URL GET:

    ```
    method=track.love&api_key=YOUR_API_KEY&artist=KITANO%20REM&track=RAINSICK&api_sig=800B8884B00C9343D1D425ED271E0F42&sk=YOUR_SESSION_KEY&format=json
    ```

## Exemplo de código: C\#

Pode ser útil ver uma implementação real. Veja um exemplo usado pelo [.fmbot](https://github.com/fmbot-discord/fmbot) em chamadas que precisam de uma assinatura.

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

Função que cria um hash MD5:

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
