# Estudo de caso do projeto Reparo Já

## Contexto

Eu participei do TCC da equipe **Destiny**, desenvolvido em 2020–2021. Nosso produto era o **Reparo Já**, uma plataforma para conectar pessoas que precisavam de reparos domésticos a profissionais que anunciavam esses serviços. Na demonstração do produto, usamos o nome **Quazar**. Com a plataforma, buscávamos facilitar a contratação e aumentar a confiança entre clientes e prestadores.

## Escopo funcional documentado

Nos diagramas e na descrição do projeto, identifiquei dois perfis principais e uma função administrativa:

- **Cliente:** criar conta e entrar, procurar profissionais, ver serviços, abrir pedidos, verificar disponibilidade e avaliar o serviço recebido.
- **Prestador:** criar conta, anunciar serviços, confirmar pedidos, editar o perfil e os serviços, e avaliar o cliente após a execução.
- **Administração:** excluir usuários e acompanhar acordos e status.

Também propusemos busca por localização e distância, agendamento de visitas, perfis e portfólios de prestadores, acordos entre as partes e avaliações.

## Modelagem e artefatos visuais encontrados

Na pasta local do TCC, encontrei diagramas de caso de uso, UML e modelo entidade-relacionamento. O modelo de dados representa usuários e tipos de usuário, clientes, prestadores, telefones, serviços, anúncios, pedidos, portfólios e itens de portfólio, acordos e status.

Nos documentos, encontrei telas de login, cadastro de cliente, cadastro de prestador/empresa e página inicial com catálogo de serviços, além de organogramas e logos da equipe Destiny e da demonstração Quazar. Eu ajudei no design do trabalho em grupo; não reivindico autoria individual de cada tela ou logo.

## Protótipo mobile e tecnologias

Os documentos citam Visual Studio Code, MySQL e Scrum, e registram planos de usar React com TypeScript na web e React Native com TypeScript no aplicativo móvel. Além disso, encontrei o [repositório mobile público da equipe](https://github.com/Hitalo-27/Reparo-Ja-Mobile), implementado em React Native com TypeScript e baseado em Expo. O projeto tem navegação entre telas de acesso, cadastro de cliente e prestador, catálogo, conta, contato e conversas.

O código que analisei tem navegação funcional e permite compor mensagens na tela de conversa, mas usa conteúdo de exemplo. O login apenas encaminha para a área restrita, sem validar credenciais; o cadastro de cliente não grava os dados, e o de prestador apenas exibe uma confirmação. As mensagens são mantidas no estado local da tela. Não encontrei integração com API, banco de dados ou serviço de autenticação nessa versão. Assim, apresento o app como protótipo, não como serviço completo em produção.

No repositório original, a tela “Quem somos” ainda chama Quazar de empresa. Corrigi esse texto na cópia incluída aqui: **Destiny** é a empresa/equipe, **Reparo Já** é o produto e **Quazar** foi o nome da demonstração.

Encontrei dados de perfil fixos em telas de demonstração. Na cópia do app, substituí os dados identificáveis por valores genéricos de exemplo.

## Minha contribuição

Eu cuidei da organização administrativa, pesquisei referências visuais, ajudei no design e preparei/apoiei a apresentação do trabalho. Também ajudei a construir o aplicativo mobile junto com a equipe; incluí uma cópia do código em [aplicativo-mobile](../aplicativo-mobile/README.md) e mantive o link para o [repositório original da equipe](https://github.com/Hitalo-27/Reparo-Ja-Mobile). Não atribuo a mim individualmente módulos ou telas específicos.
