As assinaturas são um parâmetro extra que você precisa adicionar a qualquer chamada de API que use autenticação.

Elas consistem em quase todos os seus parâmetros juntos, em ordem alfabética e com hash MD5. Elas podem ser muito difíceis de acertar na primeira tentativa.

## Passo a passo: como criar uma assinatura ao obter uma chave de sessão

Aqui estão os parâmetros que usaremos neste exemplo:

| Parâmetro | Valor                |
|-----------|--------------------- |
| method    | auth.getSession      |
| api_key   | YOUR_API_KEY         |
| token     | YOUR_REQUESTED_TOKEN |
| format    | json                 |

---

Reúna todos os parâmetros que você deseja usar em sua chamada de API.

Agora, ordene-os alfabeticamente e certifique-se de excluir o parâmetro `format`.

| Parâmetro | Valor                |
|-----------|--------------------- |
| api_key   | YOUR_API_KEY         |
| method    | auth.getSession      |
| token     | YOUR_REQUESTED_TOKEN |

---

Agora que você tem isso, precisa criar uma única string longa com todas as chaves e valores.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKEN
```

---

Quando você tiver essa string, tudo o que precisa fazer é adicionar o segredo que obteve ao criar sua aplicação no last.fm.

Certifique-se de adicionar esse segredo sem uma chave; apenas o valor é suficiente. Neste caso, nosso segredo é `YOUR_SECRET`.

```
api_keyYOUR_API_KEYmethodauth.getSessiontokenYOUR_REQUESTED_TOKENYOUR_SECRET
```

---

Agora, você precisa converter isso em MD5. Certifique-se de usar codificação UTF-8.

Se você codificar a string acima, deve obter o seguinte valor:

```
94539006DE89B3C6B3C030BB1E52B9C4
```

---

Adicione essa assinatura aos seus parâmetros, com a chave `api_sig`. Seus parâmetros finais devem agora ficar assim:

| Parâmetro | Valor                            |
|-----------|----------------------------------|
| method    | auth.getSession                  |
| api_key   | YOUR_API_KEY                     |
| token     | YOUR_REQUESTED_TOKEN             |
| format    | json                             |
| api_sig   | 94539006DE89B3C6B3C030BB1E52B9C4 |


??? note "Exemplo de chamada para track.love"

    Observe que, para outros endpoints, você precisará incluir todos os parâmetros (exceto format) em sua assinatura. Assim, vamos usar track.love como exemplo.
    Uma chamada típica para track.love terá os seguintes parâmetros:

    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | api_sig   | XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX |
    | sk        | YOUR_SESSION_KEY                 |
    | format    | json                             |

    Isso significa que obtemos os seguintes parâmetros para gerar o api_sig:

    | Parâmetro | Valor                            |
    |-----------|----------------------------------|
    | method    | track.love                       |
    | artist    | KITANO REM                       |
    | track     | RAINSICK                         |
    | api_key   | YOUR_API_KEY                     |
    | sk        | YOUR_SESSION_KEY                 |

    Isso deve ser ordenado alfabeticamente, e a chave secreta adicionada:

    ```
    api_keyYOUR_API_KEYartistKITANO REMmethodtrack.loveskYOUR_SESSION_KEYtrackRAINSICKYOUR_SECRET
    ```

    Observe que os valores não estão codificados em URL. Use codificação UTF-8 padrão.

    O MD5 disso deve ser:

    ```
    800B8884B00C9343D1D425ED271E0F42
    ```

    Então, o corpo completo da requisição POST deve ser codificado como uma querystring de URL GET:

    ```
    method=track.love&api_key=YOUR_API_KEY&artist=KITANO%20REM&track=RAINSICK&api_sig=800B8884B00C9343D1D425ED271E0F42&sk=YOUR_SESSION_KEY&format=json
    ```

## Exemplo de código: C#

Pode ser útil ver uma implementação real, então aqui está um exemplo usado no [.fmbot](https://github.com/fmbot-discord/fmbot) para chamadas que precisam de uma assinatura.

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
