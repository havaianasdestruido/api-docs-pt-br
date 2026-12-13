# Bugs

A API do Last.fm não é de forma alguma atualizada ou mantida regularmente; por isso, as respostas frequentemente apresentam inconsistências e não seguem os padrões. Esta página tem o objetivo de documentar esses bugs e instâncias semelhantes de respostas malformadas, servindo como referência para desenvolvedores que estão criando aplicativos e ferramentas para o Last.fm.

Cada parte desta página documenta um caso diferente e pode ser linkada individualmente, para tornar viável ajudar os iniciantes.

## Códigos de Status

O Last.fm ainda tem alguns bugs para resolver em relação aos cabeçalhos de retorno; um deles faz com que a API retorne códigos HTTP de resposta imprecisos no cabeçalho de retorno. Algumas requisições não retornam o recurso solicitado, mas ainda emitem um código HTTP 200 OK.
O método `getTopTags`, por exemplo, retorna um array vazio como resposta se o recurso não tiver tags, mas ainda emite um OK no cabeçalho de resposta.
Para evitar que seus aplicativos quebrem, todas as respostas devem ser verificadas, pois confiar apenas nos cabeçalhos de retorno não é suficiente para validar sua resposta.

Métodos que atualmente apresentam esse comportamento:
- track.getTopTags
- album.getTopTags
- artist.getTopTags

## Campos de Atributo

Conforme [esta página](https://www.last.fm/api/rest) na documentação oficial, o Last.fm serve suas respostas JSON como respostas XML convertidas; isso é feito automaticamente e leva a um JSON malestruturado. A ocorrência mais comum disso é a presença de campos na forma de atributos de objetos JSON; esses são anexados aos objetos JSON e podem ser acessados percorrendo o JSON usando o título como nome da propriedade.

Por exemplo, o método [user.getInfo](https://lastfm-docs.github.io/api-docs/user/getInfo/) possui um objeto JSON aninhado (`registered`) que inclui informações sobre quando a conta do usuário foi criada. Isso inclui um campo de texto
 chamado "#text"; essa propriedade pode ser acessada usando o título do valor (`#text`) como chave.
```
+ registered["#text"]
- registered.text
```

Da mesma forma, campos @attr podem ser acessados usando `"@attr"` como chave.

## Campos com Título Incorreto

A documentação oficial possui schemas que indicam que alguns campos têm dados que, na verdade, não têm. Por exemplo, os métodos `getTopArtists` quando chamados no endpoint `geo` deveriam retornar um campo com o número de ouvintes que o artista tem no país solicitado. Esse campo está ausente na resposta e é substituído por um campo `listeners` que reflete a contagem global de ouvintes do artista, e não seus ouvintes naquele país, como deveria.

Da mesma forma, certos campos que contêm informações de tempo muitas vezes têm títulos diferentes nos schemas documentados; na prática, eles estão em um campo "uts". UTS é uma abreviação de UNIX Timestamp, que não é um título comum para isso.

## Resultados Aleatórios

A API tem um bug raro em que, às vezes, retorna dados como faixas recentes de um usuário completamente diferente. Esse comportamento também é visto no site. Geralmente acontece apenas uma vez, e o próximo resultado será, de fato, do usuário que você solicitou.

Isso pode atrapalhar quaisquer mecanismos de cache de contagem de reproduções que você tenha, então tenha isso em mente.
