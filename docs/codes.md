# Códigos de Erro

## Códigos de erro do Last.fm

Além de retornar [Códigos de Status HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) junto com cada resposta da API do Last.fm, as respostas com falha incluem erros. [O Last.fm frequentemente não retorna Códigos de Status HTTP que refletem com precisão o estado da sua requisição](https://lastfm-docs.github.io/api-docs/bugs/#status-codes).
Esta página fornece uma lista abrangente dos códigos de erro retornados pelo Last.fm, junto com uma breve descrição de cada um.

??? warning "Exemplo de resposta de um erro"

    HTTP status: `404 NOT FOUND`
    ```json
    {
        "error": 6,
        "message": "User not found"
    }
    ```

## Aviso prévio sobre Códigos de Status HTTP

!!! warning
    Algumas chamadas da API retornam códigos de status HTTP 200 OK mesmo quando a resposta contém um erro. Por esse motivo, certifique-se de verificar o conteúdo (payload) da sua resposta para validá-la.

---

### Código de erro 2 do Last.fm: Serviço offline/indisponível

Esse erro geralmente ocorre quando o Last.fm está com problemas no servidor. No entanto, também pode acontecer devido a uma requisição malformada com endpoints inválidos.

### Código de erro 3 do Last.fm: Método inválido

Esse erro ocorre quando uma requisição é feita para um endpoint com um método que não existe. Por exemplo, `artist.getSomeData`. Embora o endpoint para o qual você está fazendo a requisição possa ser perfeitamente válido, um nome de método malformado impedirá o Last.fm de retornar os dados desejados. Para uma lista completa de todos os métodos, consulte a documentação da API neste site.

### Código de erro 4 do Last.fm: Falha de autenticação

Esse erro ocorre quando uma requisição é feita assinada com um token de sessão que foi gerado para uma conta que revogou o acesso à sua aplicação.

### Código de erro 5 do Last.fm: Formato de resposta inválido

Um parâmetro `format` é necessário além dos parâmetros documentados; ele pode ter o valor `XML` ou `JSON` (não sensível a maiúsculas/minúsculas). Solicitar dados em outro formato emitirá esse erro. Alguns métodos dão suporte a mais desses 2 formatos; os métodos que o fazem têm seus formatos listados nesta documentação.

### Código de erro 6 do Last.fm: Erro de parâmetro

A API do Last.fm retorna esse código de erro em resposta a vários tipos de requisição com falha. Esse erro pode ocorrer porque:

- Sua busca não retornou resultados
- Sua requisição usou um parâmetro inválido
- Sua requisição tem um parâmetro com um valor inválido (por exemplo, um tipo inválido)
- O recurso solicitado não está disponível

### Código de erro 7 do Last.fm: Recurso inválido especificado

Esse erro ocorre quando um método solicita dados de um recurso que não existe, por exemplo, um artista ou álbum que não pode ter os dados que você solicitou. Isso pode ocorrer devido ao uso de um método que não é válido em um endpoint, apesar de estar documentado.

### Código de erro 8 do Last.fm: Erro genérico

Esse erro é emitido quando algo inesperado faz sua requisição falhar, mas, infelizmente, o Last.fm não consegue dizer exatamente o quê. Este é um erro genérico. Ele é semelhante ao [Erro HTTP 500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500).

### Código de erro 9 do Last.fm: Token de sessão inválido

Esse erro ocorre quando uma requisição tenta se autenticar com uma chave de sessão (session key) inválida ou com parâmetros semelhantes ausentes/malformados. Para um guia de autenticação e assinatura das suas chamadas, consulte [esta parte](https://lastfm-docs.github.io/api-docs/auth/signature/) do site. Certifique-se de que sua chave de sessão seja hashada usando codificação UTF-8, além de MD5.

### Código de erro 10 do Last.fm: Token de API inválido

Esse erro indica que sua requisição foi assinada com uma chave de API (api key) que não é válida. Uma chave de API válida pode ser gerada [aqui](https://www.last.fm/api/account/create).

### Código de erro 11 do Last.fm: Serviço offline

O Last.fm frequentemente está fora do ar, e você pode encontrar esse erro quando uma parte do backend deles está offline. Atualizações sobre o status do serviço do Last.fm podem ser encontradas [nesta conta do Twitter](https://twitter.com/lastfmstatus).

### Código de erro 13 do Last.fm: Assinatura de método inválida no cabeçalho da requisição

Esse erro significa um cabeçalho malformado, mais especificamente, um que não foi assinado corretamente.

### Código de erro 16 do Last.fm: Ocorreu um erro temporário

Este é outro erro genérico, semelhante ao código de erro 8 do Last.fm; no entanto, este código implica que a requisição pode ser feita novamente e provavelmente será bem-sucedida. Esse erro geralmente ocorre devido a erros de backend.

### Código de erro 17 do Last.fm: Login obrigatório

Esse erro ocorre quando uma requisição é feita para um método no endpoint `user`, mas o usuário não tem a privacidade do perfil definida como pública.

### Código de erro 26 do Last.fm: Sua chave de API foi banida

Se você receber esse erro, sua chave de API foi revogada. Isso pode ocorrer por uma infinidade de motivos, provavelmente uma violação repetida dos limites de requisições (ratelimits) do Last.fm ou uma violação geral dos termos de serviço. Para esclarecer o motivo do banimento, entre em contato com o suporte do Last.fm.

### Código de erro 29 do Last.fm: Limite de requisições excedido

Seu IP fez muitas requisições em um curto período. Para evitar abusos da API, o Last.fm retorna um [Erro HTTP 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) e bloqueia suas requisições. Implementar limitação de taxa (throttling) pode ser uma boa consideração.

## Códigos de Status HTTP

Os códigos de status HTTP retornados nos cabeçalhos de resposta geralmente são úteis para solução de problemas; no entanto, a API do Last.fm não segue nenhum padrão. **Certifique-se de verificar sua resposta, além de validar suas requisições usando cabeçalhos HTTP.**

Esta parte desta página **não** documenta todos os códigos de erro HTTP. Você pode encontrar um guia abrangente [aqui](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

Esta é uma referência para os códigos HTTP mais comuns retornados pela API do Last.fm.

Uma referência geral:

- Códigos 1\*\* : Respostas informativas
- Códigos 2\*\* : Respostas bem-sucedidas
- Códigos 3\*\* : Redirecionamentos
- Códigos 4\*\* : Erros do lado do cliente
- Códigos 5\*\* : Erros do lado do servidor

### Código de status HTTP 200: Sucesso

O código de status de resposta de sucesso HTTP 200 OK indica que a requisição foi bem-sucedida. Uma resposta 200 é armazenável em cache por padrão.
O significado de um sucesso depende do método da requisição HTTP:

- GET: O recurso foi recuperado e é transmitido no corpo da mensagem.
- HEAD: Os cabeçalhos da entidade estão no corpo da mensagem.
- POST: O recurso que descreve o resultado da ação é transmitido no corpo da mensagem.
- TRACE: O corpo da mensagem contém a mensagem de requisição conforme recebida pelo servidor.

O resultado bem-sucedido de um PUT ou DELETE geralmente não é um 200 OK, mas sim um 204 No Content (ou um 201 Created quando o recurso é enviado pela primeira vez).

### Código de status HTTP 400: Requisição inválida

O código de status de resposta de erro do cliente HTTP 400 Bad Request indica que o servidor não pode ou não processará a requisição devido a algo que é percebido como um erro do cliente (por exemplo, sintaxe de requisição malformada, estrutura de mensagem de requisição inválida ou roteamento de requisição enganoso).

### Código de status HTTP 403: Proibido

O código de status de resposta de erro do cliente HTTP 403 Forbidden indica que o servidor entendeu a requisição, mas recusa-se a autorizá-la.

### Código de status HTTP 404: Não encontrado

O código de status de resposta de erro do cliente HTTP 404 Not Found indica que o servidor não consegue encontrar o recurso solicitado. Links que levam a uma página 404 são frequentemente chamados de links quebrados ou mortos e podem estar sujeitos à degradação de links (link rot).

Um código de status 404 não indica se o recurso está temporária ou permanentemente ausente. Mas se um recurso for removido permanentemente, um 410 (Gone) deve ser usado em vez de um 404.

### Código de status HTTP 429: Muitas requisições

O código de status de resposta HTTP 429 Too Many Requests indica que o usuário enviou muitas requisições em um determinado período de tempo ("rate limiting").

Um cabeçalho Retry-After pode ser incluído nesta resposta, indicando quanto tempo aguardar antes de fazer uma nova requisição.

### Código de status HTTP 500: Erro interno do servidor

O código de status de resposta de erro do servidor HTTP 500 Internal Server Error indica que o servidor encontrou uma condição inesperada que impediu o atendimento da requisição.

Esta resposta de erro é uma resposta genérica do tipo "catch-all". Geralmente, indica que o servidor não consegue encontrar um código de erro 5xx melhor para responder. Às vezes, os administradores do servidor registram respostas de erro como o código de status 500 com mais detalhes sobre a requisição, para evitar que o erro aconteça novamente no futuro.

##### Os documentos da Mozilla foram referenciados na última seção desta página
