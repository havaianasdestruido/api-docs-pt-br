# Códigos de Erro

## Códigos de Erro do Last.fm

Além dos [Códigos de Status HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) retornados junto com cada resposta da API do Last.fm, as respostas com falha incluem erros. [O Last.fm frequentemente não retorna códigos de status HTTP que reflitam com precisão o estado da sua requisição](https://lastfm-docs.github.io/api-docs/bugs/#status-codes).
Esta página fornece uma lista abrangente dos códigos de erro retornados pelo Last.fm, junto com uma breve descrição de cada um.

??? warning "Exemplo de resposta de um erro"

    HTTP status: `404 NOT FOUND`
    ```json
    {
        "error": 6,
        "message": "User not found"
    }
    ```

## Aviso sobre os Códigos de Status HTTP

!!! warning 
    Algumas chamadas de API retornam códigos de status HTTP 200 OK mesmo quando a resposta contém um erro. Por esse motivo, certifique-se de verificar o conteúdo da resposta para validá-la.

---

### Código de Erro 2 do Last.fm: Serviço offline/serviço indisponível

Este erro geralmente é emitido quando o Last.fm está com problemas no servidor. No entanto, também pode ocorrer devido a uma requisição malformada com endpoints inválidos.

### Código de Erro 3 do Last.fm: Método Inválido

Este erro é emitido quando uma requisição é feita a um endpoint com um método que não existe. Por exemplo, `artist.getSomeData`. Embora o endpoint para o qual você está fazendo a requisição possa ser perfeitamente válido, um nome de método malformado impedirá o Last.fm de retornar os dados desejados. Para uma lista completa de todos os métodos, consulte a documentação da API neste site.

### Código de Erro 4 do Last.fm: Falha na Autenticação

Este erro é emitido quando uma requisição é feita assinada com um token de sessão que foi gerado para uma conta que revogou o acesso à sua aplicação.

### Código de Erro 5 do Last.fm: Formato de Resposta Inválido

Um parâmetro `format` é necessário além dos parâmetros documentados. Este pode ter o valor `XML` ou `JSON` (sem distinção entre maiúsculas e minúsculas). Solicitar dados em outro formato emitirá este erro. Alguns métodos suportam mais do que esses 2 formatos; os métodos que os suportam têm seus formatos listados nesta documentação.

### Código de Erro 6 do Last.fm: Erro de Parâmetro

A API do Last.fm retorna este código de erro em resposta a múltiplos tipos de requisição com falha. Este erro pode ocorrer porque:

- Sua pesquisa não retornou resultados
- Sua requisição utilizou um parâmetro inválido
- Sua requisição possui um parâmetro com valor inválido (por exemplo, um tipo inválido)
- O recurso solicitado não está disponível

### Código de Erro 7 do Last.fm: Recurso Inválido Especificado

Este erro é emitido quando um método solicita dados de um recurso que não existe; por exemplo, um artista ou álbum que não pode ter os dados que você solicitou. Isso pode ocorrer ao utilizar um método que não é válido para um endpoint, mesmo estando documentado.

### Código de Erro 8 do Last.fm: Erro Genérico

Este erro é emitido quando algo inesperado causa falha na sua requisição, mas infelizmente o Last.fm não consegue informar exatamente o quê. Este é um erro genérico, semelhante ao [Erro HTTP 500](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500).

### Código de Erro 9 do Last.fm: Token de Sessão Inválido

Este erro é emitido quando uma requisição tenta se autenticar com uma chave de sessão inválida, ou quando há parâmetros ausentes ou malformados semelhantes. Para um guia sobre autenticação e assinatura das suas chamadas, consulte [esta parte](https://lastfm-docs.github.io/api-docs/auth/signature/) do site. Certifique-se de que sua chave de sessão está codificada em UTF-8 além de MD5.

### Código de Erro 10 do Last.fm: Token de API Inválido

Este erro indica que sua requisição foi assinada com uma chave de API que não é válida. Uma chave de API válida pode ser gerada [aqui](https://www.last.fm/api/account/create).

### Código de Erro 11 do Last.fm: Serviço Offline

O Last.fm frequentemente fica fora do ar e você pode encontrar este erro quando uma determinada parte do backend está offline. Atualizações sobre o status do serviço do Last.fm podem ser encontradas [nesta conta do Twitter](https://twitter.com/lastfmstatus).

### Código de Erro 13 do Last.fm: Assinatura de Método Inválida no Cabeçalho da Requisição

Este erro indica um cabeçalho malformado, mais especificamente, um que não foi assinado corretamente.

### Código de Erro 16 do Last.fm: Ocorreu um Erro Temporário

Este é outro erro genérico, semelhante ao código de erro 8 do Last.fm, porém este código indica que a requisição pode ser feita novamente e provavelmente será bem-sucedida. Este erro geralmente ocorre devido a erros no backend.

### Código de Erro 17 do Last.fm: Login Necessário

Este erro ocorre quando uma requisição é feita a um método no endpoint `user`, mas o usuário não configurou a privacidade do seu perfil como pública.

### Código de Erro 26 do Last.fm: Sua chave de API foi banida

Se você receber este erro, sua chave de API foi revogada. Isso pode ocorrer por diversos motivos, sendo o mais provável uma violação repetida dos limites de taxa do Last.fm, ou uma violação geral dos seus termos de serviço. Para esclarecer o motivo do banimento, entre em contato com o suporte do Last.fm.

### Código de Erro 29 do Last.fm: Limite de Taxa Excedido

Seu IP fez muitas requisições em um curto período. Para evitar abuso da API, o Last.fm retorna um [Erro HTTP 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429) e bloqueia suas requisições. Implementar controle de taxa pode ser uma consideração razoável.

## Códigos de Status HTTP

Os códigos de status HTTP retornados nos cabeçalhos de resposta são frequentemente úteis para solução de problemas; no entanto, a API do Last.fm não segue nenhum padrão. ****Certifique-se de verificar sua resposta além de validar suas requisições usando cabeçalhos HTTP****.

Esta parte da página **não** documenta todos os códigos de erro HTTP. Você pode encontrar um guia completo [aqui](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

Esta seção serve como referência para os códigos HTTP mais comuns retornados pela API do Last.fm.

Uma referência geral:

- 1\*\* Códigos: Respostas informativas
- 2\*\* Códigos: Respostas de sucesso
- 3\*\* Códigos: Redirecionamentos
- 4\*\* Códigos: Erros do lado do cliente
- 5\*\* Códigos: Erros do lado do servidor

### Código de Status HTTP 200: Sucesso

O código de resposta de sucesso HTTP 200 OK indica que a requisição foi bem-sucedida. Uma resposta 200 é cacheável por padrão.
O significado de um sucesso depende do método de requisição HTTP:

- GET: O recurso foi obtido e transmitido no corpo da mensagem.
- HEAD: Os cabeçalhos da entidade estão no corpo da mensagem.
- POST: O recurso que descreve o resultado da ação é transmitido no corpo da mensagem.
- TRACE: O corpo da mensagem contém a mensagem de requisição conforme recebida pelo servidor.

O resultado bem-sucedido de um PUT ou DELETE geralmente não é um 200 OK, mas um 204 No Content (ou um 201 Created quando o recurso é enviado pela primeira vez).

### Código de Status HTTP 400: Requisição Inválida

O código de resposta HTTP 400 Bad Request indica que o servidor não pode ou não irá processar a requisição devido a algo que é percebido como um erro do cliente (por exemplo, sintaxe de requisição malformada, enquadramento de mensagem de requisição inválido ou roteamento de requisição enganoso).

### Código de Status HTTP 403: Proibido

O código de resposta de erro do cliente HTTP 403 Forbidden indica que o servidor entendeu a requisição, mas se recusa a autorizá-la.

### Código de Status HTTP 404: Não Encontrado

O código de resposta de erro do cliente HTTP 404 Not Found indica que o servidor não consegue encontrar o recurso solicitado. Links que levam a uma página 404 são frequentemente chamados de links quebrados ou mortos e podem ser alvo de deterioração de links.

Um código de status 404 não indica se o recurso está temporária ou permanentemente ausente. Mas se um recurso for removido permanentemente, um 410 (Gone) deve ser usado em vez de um código de status 404.

### Código de Status HTTP 429: Muitas Requisições

O código de resposta HTTP 429 Too Many Requests indica que o usuário enviou muitas requisições em um determinado período de tempo ("limitação de taxa").

Um cabeçalho Retry-After pode ser incluído nesta resposta indicando quanto tempo esperar antes de fazer uma nova requisição.

### Código de Status HTTP 500: Erro Interno do Servidor

O código de resposta HTTP 500 Internal Server Error indica que o servidor encontrou uma condição inesperada que o impediu de atender à requisição.

Esta resposta de erro é uma resposta genérica de "captura geral". Geralmente indica que o servidor não consegue encontrar um código de erro 5xx melhor para retornar. Às vezes, os administradores do servidor registram respostas de erro como o código de status 500 com mais detalhes sobre a requisição para evitar que o erro ocorra novamente no futuro.

##### A documentação da Mozilla foi utilizada como referência na última seção desta página.
