# Índice
- [Preparando ambiente](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#preparando-ambiente)
- [Versões das ferramentas](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#vers%C3%B5es-das-ferramentas)
- [Estilo de código e formatação](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#estilo-de-c%C3%B3digo-e-formata%C3%A7%C3%A3o)
- [Identidade visual,  estilo dos componentes, usabilidade e acessibilidade](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#identidade-visual--estilo-dos-componentes-usabilidade-e-acessibilidade)
- [[Gerenciamento dos estados da aplicação](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#gerenciamento-dos-estados-da-aplica%C3%A7%C3%A3o)
- [Utilização de rotas](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#utiliza%C3%A7%C3%A3o-de-rotas)
- [Autenticação e autorização](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#autentica%C3%A7%C3%A3o-e-autoriza%C3%A7%C3%A3o)
- [Testes](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#testes)
- [Repositório de código](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#reposit%C3%B3rio-de-c%C3%B3digo)
- [Componentes recomendados](https://github.com/agencianacionaldocinema/guias/wiki/Guia-de-desenvolvimento-aplica%C3%A7%C3%B5es-Web-utilizando-React.js#componentes-recomendados)


# Preparando ambiente

É esperado que o repositório do projeto seja inicializado previamente com o necessário para iniciar codificação de aplicações React. Caso seja explicitamente solicitado a criação de um projeto deverá conter os seguintes itens básicos:

- Diretórios e scripts de desenvolvimento criados utilizando a ferramenta  create-react-app.
- Formatação automática de código com ferramenta Prettier.
- Integração com serviço de autenticação e autorização de usuários.

Nos casos onde for necessário levantar servidores de backend também estará disponível uma receita de ambiente de desenvolvimento utilizando Docker. Este ambiente será  utilizado para desenvolvimento e homologação. Um exemplo de ambiente de desenvolvimento está disponível em: [https://github.com/agencianacionaldocinema/](https://github.com/agencianacionaldocinema/sim-dev-frontend)[sim-dev-frontend](https://github.com/agencianacionaldocinema/sim-dev-frontend)

# Versões das ferramentas

A aplicação deve utilizar a versão mais atual do React, além disso é esperado que o ambiente de desenvolvimento possua as seguintes ferramentas:

- node/npm - Runtime Javascript para desenvolvimento web (>=LTS 8.9.1/5.5.1)
- docker - Ferramenta para rodar containers. (>=17.06)
- docker-compose - Ferramenta para rodar aplicações multi-container (>= 1.14.0)
- git - Gerenciador de versões (>= 2.13.2)
- git-flow - Ferramenta para auxiliar a criação de branches de desenvolvimento (=> 0.4.1)

Caso exista alguma necessidade específica ou problema de compatibilidade com as sugeridas, solicitações de mudança devem ser submetidas como atualizações no ambiente de desenvolvimento.

# Estilo de código e formatação

A aplicação criada utilizando o script *create-react-app- já será configurada para checagem automática de problemas mais comuns de codificação utilizando regras do ESLint. É esperado que o  código entregue seja aderente a essas regras.

Além disso, utilizaremos a ferramenta [Prettier](https://github.com/prettier/prettier) para realizar formatação automática do código javascript com objetivo de forçar um único estilo de codificação.

Como referência a boas práticas de codificação utilizaremos os seguinte guias de estilo:

- [ePWG - Padrões Web em Go](https://www.governoeletronico.gov.br/eixos-de-atuacao/governo/epwg-padroes-web-em-governo-eletronico)[verno Eletrônico](https://www.governoeletronico.gov.br/eixos-de-atuacao/governo/epwg-padroes-web-em-governo-eletronico) 
- [Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) 

# Identidade visual,  estilo dos componentes, usabilidade e acessibilidade

O [Guia de identidade visual, estilo dos co](https://www.ancine.gov.br/)[mpone](https://www.ancine.gov.br/)[ntes, usabilidade e acessibilidade](https://www.ancine.gov.br/) é base para construção de qualquer interface gráfica. Neste guia estão descritas principais soluções de interface adotadas no projetos: Organização de menus, breadcrumbs, grid com barra de buscas, etc.

Além disso é recomendada a utilização de [styled-components](https://www.styled-components.com/) para descrever customizações de estilo no nível do componente.


# Gerenciamento dos estados da aplicação

Para aplicações simples, com conjunto reduzido de estados e componentes, é suficiente armazenar o estado internamente em cada componente como descrito no [manual](https://reactjs.org/docs/lifting-state-up.html) do React.js.

Essa solução não é adequada em situações em que o estado da aplicação fica pulverizado em várias partes do código o que resulta em uma maior dificuldade para adicionar novas funcionalidades e testar a aplicação. Como alternativa, o armazenamento da informação de estado deverá ser realizada em um único lugar, acessível globalmente. 

Recomendamos a utilização da biblioteca [Redux](https://redux.js.org/), para implementação de um fluxo de dados unidirecional com estado global imutável.  

A [orientação geral](https://github.com/reactjs/redux/issues/1287) para decidir onde o estado deve ser armazenado é a seguinte:

Use estado interno do React para gerenciar estados com vida curta que não são importantes para aplicação globalmente e não sofram mutações de maneiras complexas.

Ex: Toggles, Form inputs, etc.

Use gerenciamento de estado com Redux para estados importantes a nível global ou que são sofram mutações de maneiras complexas.

Ex: Caixa de areia, dados armazenados em cache.

Orientações gerais sobre organização do estado e boas práticas estão disponíveis em:

- [FAQ Redux - Organizando estado](https://redux.js.org/docs/faq/OrganizingState.html)
- Artigo [You Might Not Need Redux](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367)

# Utilização de rotas

Um padrão comum nas aplicações Web é utilização de rotas para segmentar os contextos da aplicação. Recomendamos utilizar rotas declarativas para registrar as informações de navegação. As rotas devem ser previamente especificadas no documento de requisitos.

Os componentes da biblioteca [react-router](https://github.com/ReactTraining/react-router) devem ser utilizados para definir as rotas de maneira declarativa.

# Autenticação e autorização

Qualquer restrição de acesso deve estar descrita no documento de requisitos. A autenticação e autorização de usuários é controlada através do servidor no endereço [https://sso.ancine.gov.br](https://sso.ancine.gov.br). Na maioria das vezes o código do ambiente de desenvolvimento já disponibilizará a integração necessária. 

O processo de configuração envolve os seguintes passos:

- Definir Roles e Grupos que terão acesso a aplicação no documento de requisitos.
- Configurar ambiente de desenvolvimento.
    - Criar cliente (OpenId-connect) que representa aplicação.
    - Criar roles e grupos.

- Configurar adaptador javascript aplicação  do código do projeto código de integração utilizando biblioteca [keycloak.js](http://www.keycloak.org/docs/latest/securing_apps/index.html#_javascript_adapter).

# Testes

Os requisitos de teste devem ser definidos em conjunto com a especificação de cada funcionalidade que será desenvolvida. É esperado que o código entregue passe em todos os testes, já entregues e novos.

O projeto criado com o *create-react-app- utiliza a ferramenta [Jest](https://facebook.github.io/jest/), que já provê infraestrutura necessária para executar testes unitários. O manual do *create-react-app- já provê recomendações básicas sobre nomenclatura e localização dos arquivos. Como orientação geral devem ser testados os reducers, rotas e qualquer código javascript crítico.

Para testes funcionais *End to End- devem utilizar preferencialmente a ferramenta interna Memento.



# Repositório de código

Utilizaremos GIT como ferramenta de controle de versões. Dependendo da necessidade, o repositório de código estará localizado no servidor interno [https://gitlab.ancine.gov.br](https://gitlab.ancine.gov.br) ou no servidor público [https://github.com/agencianacionaldocinema](https://github.com/agencianacionaldocinema).

Como padrão, o repositório terá inicialmente duas branches: *master- e *develop*. A fábrica de software deverá criar um branch próprio para cada sprint. Recomendamos a utilização da ferramenta [git flow](https://danielkummer.github.io/git-flow-cheatsheet/) para facilitar a criação e compartilhamento de branches. 

Como de estilo do texto dos *commits- utilizaremos o [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/).

# Componentes recomendados

Os seguintes componentes são recomendados:

- Apollo-client, cliente para serviço GraphQL.
- Redux, para gerenciamento de estados.
- Redux-forms, para gerenciamento de estados de formulários.
- Redux-saga, para gerenciar side-effects de forma avançada.
- React-router, para gerenciar rotas de forma declarativa.
- Draft.js, editor de texto rico.
- Summernote, editor de texto rico que pode ser utilizado em caráter excepcional quando houver requisitos de suportar a colagem de textos do Word e Excel.
- Reactabular.js, para auxiliar a construção de tabelas avançadas.
Como referência de componentes React utilizamos:
- [https://js.coach/](https://js.coach/)
- [https://github.com/enaqx/awesome-react](https://github.com/enaqx/awesome-react)

É preferível ter a menor a quantidade de dependências externas possível. Qualquer necessidade de incluir uma biblioteca externa deve ser submetida a avaliação da equipe de arquitetura e ao líder técnico do projeto.
