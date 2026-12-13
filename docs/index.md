# Introdução

Esta é uma iniciativa da comunidade, criada por membros do Discord do Last.fm, para produzir uma documentação melhor da API do Last.fm. Qualquer pessoa é bem-vinda para participar e ajudar a criar uma documentação de qualidade.

## O que torna esta documentação melhor que a oficial?

Há vários motivos para estarmos fazendo isso:

- A documentação oficial frequentemente possui exemplos desatualizados, e todos estão em XML
- Exemplos com parâmetros e mostrando os objetos esperados são mais fáceis de utilizar
- A API frequentemente possui comportamentos estranhos que consideramos que devam ser documentados, para que os desenvolvedores não precisem descobrir isso sozinhos
- As respostas de erro frequentemente são inconsistentes e não correspondem à documentação. Economia de tempo para os desenvolvedores se elas estiverem bem documentadas
- A documentação deve ser de código aberto para que qualquer pessoa possa corrigir erros caso os encontrem

## Parece ótimo! Como posso contribuir?

Você pode conferir a documentação [aqui](https://github.com/lastfm-docs/api-docs/tree/master/docs).

É tudo em Markdown, portanto é fácil de trabalhar. Por favor, siga o estilo e a estrutura dos objetos das demais páginas.

Utilizamos MkDocs com algumas extensões para tipos extras de Markdown. Algumas das extensões são: [Tabbed](https://facelessuser.github.io/pymdown-extensions/extensions/tabbed/) e [Details (objetos recolhíveis)](https://facelessuser.github.io/pymdown-extensions/extensions/details/)

## Termos de Serviço da API do Last.fm

Por favor, leia com atenção [este](https://www.last.fm/api/tos) acordo antes de utilizar os webservices do Last.fm, pois ele afeta seus direitos e obrigações legais. Este acordo rege a forma como você tem permissão para acessar os dados do Last.fm por meio da API. Ao acessar a API, você concorda em aceitar e cumprir os termos estabelecidos no acordo em relação ao seu acesso e uso dos dados do Last.fm.

!!! warning "Nota"
	- Utilize um cabeçalho User-Agent identificável em todas as requisições. Isso ajuda nos registros do Last.fm e reduz o risco de você ser banido.
	- Seja razoável no uso da API e garanta que não faça um número excessivo de chamadas, pois isso pode impactar a confiabilidade do serviço para você e para outros usuários. O Last.fm incentiva a implementação de boas práticas; por exemplo, se você está criando uma aplicação web, evite consultar a API no carregamento da página. Sua conta pode ser suspensa se a sua aplicação fizer continuamente várias chamadas por segundo ou se você estiver fazendo chamadas excessivas. Consulte os [Termos de Serviço da API](https://www.last.fm/api/tos) para mais informações sobre os limites.
	- Se você planeja utilizar a API do Last.fm para fins comerciais, entre em contato por e-mail em [partners@last.fm](mailto:partners@last.fm).
	- O Last.fm considera que você está utilizando um cliente HTTP compatível com RFC 3986 para acessar os webservices. Em particular, atenção à codificação de URL. Isso não será um problema para 99% dos desenvolvedores.
