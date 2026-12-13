# Introdução

Esta é uma iniciativa comunitária de membros do Discord do Last.fm para criar uma documentação melhor para a API do Last.fm. Todas as pessoas são bem-vindas para participar e ajudar a aprimorar a documentação. Esta tradução é mantida pela comunidade e não é oficial.

## O que torna esta documentação melhor que a documentação oficial?

Há vários motivos para este projeto:

- A documentação oficial frequentemente contém exemplos desatualizados, e todos estão em XML.
- Exemplos com parâmetros e indicações dos objetos esperados são mais fáceis de usar.
- A API muitas vezes tem comportamentos inesperados que, na nossa opinião, devem ser documentados para que desenvolvedores não precisem descobri-los por conta própria.
- As respostas de erro frequentemente são inconsistentes e não correspondem à documentação. Documentá-las ajuda a economizar tempo dos desenvolvedores.
- A documentação deve ser de código aberto, para que qualquer pessoa possa corrigir erros que encontrar.

## Parece ótimo! Como posso contribuir?

Você pode consultar a documentação [aqui](https://github.com/lastfm-docs/api-docs/tree/master/docs).

Todo o conteúdo está em Markdown, então é fácil de editar. Siga o estilo e os padrões de objetos das outras páginas.

Usamos o MkDocs com algumas extensões para recursos adicionais de Markdown. Entre elas estão [Tabbed](https://facelessuser.github.io/pymdown-extensions/extensions/tabbed/) e [Details (blocos recolhíveis)](https://facelessuser.github.io/pymdown-extensions/extensions/details/).

## Termos de Serviço da API do Last.fm

Leia atentamente [este](https://www.last.fm/api/tos) contrato antes de usar os serviços web do Last.fm, pois ele afeta seus direitos e obrigações legais. O contrato rege a forma como você tem permissão para acessar os dados do Last.fm pela API. Ao acessar a API, você concorda em aceitar e cumprir os termos definidos no contrato em relação ao seu acesso e uso dos dados do Last.fm.

!!! warning "Observação"
	- Use um cabeçalho User-Agent identificável em todas as solicitações. Isso ajuda nos registros do Last.fm e reduz o risco de sua conta ser bloqueada.
	- Use a API de forma responsável e evite fazer um número excessivo de chamadas, pois isso pode afetar a confiabilidade do serviço para você e para outras pessoas. O Last.fm recomenda boas práticas de implementação; por exemplo, se você estiver criando uma aplicação web, evite chamar a API durante o carregamento de cada página. Sua conta poderá ser suspensa se a aplicação fizer continuamente várias chamadas por segundo ou chamadas excessivas. Consulte os [Termos de Serviço da API](https://www.last.fm/api/tos) para mais informações sobre os limites.
	- Se pretende usar a API do Last.fm para fins comerciais, entre em contato pelo e-mail [partners@last.fm](mailto:partners@last.fm).
	- O Last.fm pressupõe que você usa um cliente HTTP compatível com a RFC 3986 para acessar os serviços web. Em particular, preste atenção à codificação de URLs. Isso não será um problema para 99% dos desenvolvedores.
