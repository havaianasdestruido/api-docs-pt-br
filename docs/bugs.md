# Bugs
A API do Last.fm de forma alguma é atualizada ou mantida regularmente; por causa disso, as respostas são frequentemente repletas de inconsistências e não estão em conformidade com os padrões. Esta página tem como objetivo documentar esses bugs e casos semelhantes de respostas malformadas, servindo como referência para desenvolvedores que estão criando aplicativos e ferramentas para o Last.fm.

Cada seção desta página documenta um caso diferente e pode ser linkada individualmente para facilitar o auxílio a novos desenvolvedores.

## Status Codes
O Last.fm tem alguns bugs a resolver com seus cabeçalhos de retorno. Um deles faz com que a API retorne códigos de resposta HTTP imprecisos no cabeçalho de retorno. Algumas requisições não retornam o recurso solicitado, mas ainda assim emitem um código HTTP 200 OK.
O método `getTopTags`, por exemplo, retorna um array vazio como resposta se o recurso não tiver tags, mas ainda emite um OK no cabeçalho da resposta.
Para evitar problemas na sua aplicação, todas as respostas devem ser verificadas, pois confiar apenas nos cabeçalhos de retorno não é suficiente para validar a resposta.

Métodos que atualmente apresentam esse comportamento:
- track.getTopTags
- album.getTopTags
- artist.getTopTags

## Attribute Fields
Conforme [esta página](https://www.last.fm/api/rest) na documentação oficial, o Last.fm serve suas respostas JSON como respostas XML convertidas automaticamente, o que leva a um JSON mal estruturado. A ocorrência mais comum disso é a presença de campos na forma de atributos anexados a objetos JSON. Esses atributos podem ser acessados utilizando o título como nome da propriedade.

Por exemplo, o método [user.getInfo](https://lastfm-docs.github.io/api-docs/user/getInfo/) possui um objeto JSON aninhado (`registered`) que inclui informações sobre quando a conta do usuário foi criada. Este inclui um campo de texto chamado "#text". Essa propriedade pode ser acessada usando o título do valor (`#text`) como chave.
```
+ registered["#text"]
- registered.text
```

Da mesma forma, campos @attr podem ser acessados usando `"@attr"` como chave.

## Mistitled Fields
A documentação oficial possui schemas que refletem alguns campos com dados diferentes dos reais. Por exemplo, o método `getTopArtists` quando chamado no endpoint `geo` deveria retornar um campo com o número de ouvintes que o artista possui no país solicitado. Esse campo está ausente na resposta e é substituído por um campo `listeners` que reflete a contagem global de ouvintes do artista, e não os ouvintes daquele país, como deveria ser.

Da mesma forma, certos campos que contêm informações de tempo são frequentemente nomeados de maneira diferente nos schemas documentados; na realidade, eles são colocados em um campo "uts". UTS é uma abreviação de UNIX Timestamp, o que não é um nome comum para isso.

## Resultados aleatórios
A API possui um bug raro no qual às vezes retorna dados como faixas recentes de um usuário completamente diferente. Esse comportamento também é observado no site. Geralmente isso acontece apenas uma vez, e o resultado seguinte será, de fato, do usuário que você solicitou.

Isso pode interferir em quaisquer mecanismos de cache de contagem de reproduções que você possua, portanto tenha isso em mente.
