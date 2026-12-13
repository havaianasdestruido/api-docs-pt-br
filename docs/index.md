# Introdução

Esta é uma iniciativa da comunidade, realizada por membros do Discord do Last.fm, para criar uma documentação melhor para a API do Last.fm. Qualquer pessoa é bem-vinda para participar e ajudar a criar uma documentação melhor.

## O que torna esta documentação melhor do que a oficial?

Existem vários motivos para fazermos isso:

- Os documentos oficiais costumam ter exemplos desatualizados, e todos estão em XML
- Exemplos com parâmetros e que mostram quais objetos esperar são mais fáceis de trabalhar
- A API frequentemente apresenta comportamentos estranhos que achamos que deveriam ser documentados, para que os desenvolvedores não precisem descobri-los por conta própria
- As respostas de erro costumam ser inconsistentes e não correspondem aos documentos. Os desenvolvedores economizariam tempo se estivessem bem documentadas
- A documentação deve ser de código aberto, para que qualquer pessoa possa corrigir erros ao encontrá-los

## Parece ótimo! Como posso contribuir?

Você pode conferir os documentos [aqui](https://github.com/lastfm-docs/api-docs/tree/master/docs).

Tudo está em markdown, então é fácil de trabalhar. Por favor, siga as demais páginas em estilo e objetos.

Nós usamos o MkDocs com algumas extensões para tipos extras de markdown. Algumas dessas extensões são: [Tabbed](https://facelessuser.github.io/pymdown-extensions/extensions/tabbed/) e [Details (objetos recolhíveis)](https://facelessuser.github.io/pymdown-extensions/extensions/details/)

## Termos de Serviço da API do Last.fm

Por favor, leia atentamente [este](https://www.last.fm/api/tos) acordo antes de usar os webservices do Last.fm, pois ele afeta seus direitos e obrigações legais. Este acordo rege a forma como você tem permissão para acessar os dados do Last.fm por meio da API. Ao acessar a API, você concorda em aceitar e cumprir os termos estabelecidos no acordo com relação ao seu acesso e uso dos dados do Last.fm.

!!! warning "Observação"
    - Use um cabeçalho User-Agent identificável em todas as requisições. Isso ajuda nos logs do Last.fm e reduz o risco de você ser banido.
    - Seja razoável no uso da API e evite fazer um número excessivo de chamadas, pois isso pode afetar a confiabilidade do serviço para você e para outros usuários. O Last.fm incentiva as melhores práticas de implementação; por exemplo, se você estiver fazendo uma aplicação web, tente não consultar a API a cada carregamento de página. Sua conta pode ser suspensa se sua aplicação ficar fazendo várias chamadas por segundo ou se estiver fazendo chamadas excessivas. Veja os [Termos de Serviço da API](https://www.last.fm/api/tos) para mais informações sobre limites.
    - Se você pretende usar a API do Last.fm para fins comerciais, entre em contato com eles por e-mail em [partners@last.fm](mailto:partners@last.fm).
    - O Last.fm pressupõe que você está usando um cliente HTTP compatível com a RFC 3986 para acessar os webservices. Em particular, preste atenção à sua codificação de URL. Isso não será um problema para 99% dos desenvolvedores.
