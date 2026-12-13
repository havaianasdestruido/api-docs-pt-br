# Introdução

Esta é uma iniciativa comunitária de membros do Discord do Last.fm para criar uma documentação melhor para a API do Last.fm. Todas as pessoas são bem-vindas para participar e ajudar a aprimorar a documentação.

## O que torna esta documentação melhor que a oficial?

Há vários motivos para fazermos isso:

- A documentação oficial frequentemente contém exemplos desatualizados, e todos estão em XML.
- Exemplos com parâmetros e que mostram quais objetos esperar são mais fáceis de usar.
- A API costuma ter comportamentos incomuns que consideramos importante documentar, para que as pessoas desenvolvedoras não precisem descobri-los por conta própria.
- As respostas de erro frequentemente são inconsistentes e não correspondem à documentação. Documentá-las bem pouparia tempo de desenvolvimento.
- A documentação deve ser de código aberto, para que qualquer pessoa possa corrigir erros encontrados.

## Parece ótimo! Como posso contribuir?

Você pode consultar a documentação [aqui](https://github.com/lastfm-docs/api-docs/tree/master/docs).

Tudo está em Markdown, então é fácil contribuir. Siga o estilo e os padrões de objetos usados nas outras páginas.

Usamos MkDocs com algumas extensões para oferecer recursos adicionais de Markdown. Entre elas estão [Tabbed](https://facelessuser.github.io/pymdown-extensions/extensions/tabbed/) e [Details (blocos recolhíveis)](https://facelessuser.github.io/pymdown-extensions/extensions/details/).

## Termos de Serviço da API do Last.fm

Leia atentamente [este](https://www.last.fm/api/tos) acordo antes de usar os serviços web do Last.fm, pois ele afeta seus direitos e obrigações legais. O acordo rege como você pode acessar os dados do Last.fm por meio da API. Ao acessar a API, você concorda em aceitar e cumprir os termos estabelecidos no acordo relativos ao seu acesso e uso dos dados do Last.fm.

!!! warning "Aviso"
    - Use um cabeçalho User-Agent identificável em todas as solicitações. Isso ajuda o Last.fm a registrar o uso e reduz o risco de sua conta ser bloqueada.
    - Use a API com responsabilidade e evite um número excessivo de chamadas, que pode afetar a confiabilidade do serviço para você e outras pessoas. O Last.fm recomenda boas práticas; por exemplo, em uma aplicação web, tente não consultar a API ao carregar cada página. Sua conta poderá ser suspensa se a aplicação fizer várias chamadas por segundo continuamente ou chamadas em excesso. Consulte os [Termos de Serviço da API](https://www.last.fm/api/tos) para mais informações sobre os limites.
    - Se pretende usar a API do Last.fm para fins comerciais, entre em contato pelo e-mail [partners@last.fm](mailto:partners@last.fm).
    - O Last.fm pressupõe que você usa um cliente HTTP compatível com RFC 3986 para acessar os serviços web. Em particular, preste atenção à codificação de URLs. Isso não será um problema para 99% das pessoas desenvolvedoras.
