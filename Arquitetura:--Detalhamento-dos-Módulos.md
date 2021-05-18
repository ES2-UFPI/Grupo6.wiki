# Detalhamento dos Módulos

## Camada de Visualização

![Diagrama da Camada de Visualização](https://i.imgur.com/Qwv9pBi.png)

A camada de Visualização é subdivida em três módulos: Navegação, Contas e Produtos. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte 'Filtragem e busca' lida com a navegação pela categoria de produtos, aplicação de filtros e a busca por um produto específico pelo usuário. As partes de Notificação e Mensagem não constituiem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo Contas é subdivido nas partes Transações e Perfil. A parte de Transações é responsável pelas visualizações centradas no histórico de transações do usuário enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações.

O módulo Produtos é subdivido em Cadastro de venda, Produto e Carrinho. O Cadastro de venda é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Produto é responsável pelas visualizações partindo do ponto de vista do comprador. A parte do Carrinho embarca as visualizações do carrinho de compras de um usuário, até a finalização da compra.

Os módulos não se comunicam entre si diretamente, porém partes do mesmo módulo podem interagir umas com outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal.

## Camada da Lógica

![Diagrama da Camada da Lógica](https://i.imgur.com/ondH3UJ.png)

Os módulos da camada Lógica correspondem às principais classes de dados do produto. Cada um deles é responsável pela lógica relacionada àquela classe específica. Eles todos fazem parte de uma estrutura Lógica maior, que é responsável por, então, distribuir suas verificações e operações aos módulos adequados e, então, comunicar-se com a camada de Visualização ou a camada de Dados ou receber os resultados dos módulos.

## Camada de Dados

A camada de Dados é bem mais atômica que as outras duas. Embora o banco de dados esteja dividido de forma similar à da camada Lógica, toda a comunicação com este pelo front-end fa aplicação ocorrerá por meio de uma única interface.

## Padrões de Projeto

A interface que os componentes da camada de Visualização esperam receber nem sempre corresponde às interfaces retornadas pela camada da Lógica. Pode haver, por exemplo, informação que é desnecessária para determinado componente ou um tipo de dado que é definido de forma diferente dentro do componente por questões de legibilidade ou prevenção de confusão com outros tipos de dados. Por tal razão, foi escolhido o padrão estrutural **Adapter**.

Além disso, um padrão que é utilizado em praticamente todos os componentes da camada de Visualização é o padrão comportamental **State**, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.

## Detalhes da Implementação

### Diagrama Geral

![Diagrama Completo](https://i.imgur.com/rYDy5dr.png)

Conforme explicado na página da Visão Geral, a aplicação é dividida em três camadas principais: Camada de Visualização, Camada da Lógica e Camada de Dados. No diagrama acima a Camada da Lógica encontra-se na parte direita, envolta por uma elipse amarela, enquanto que a Camada de Dados é representada pela classe de cor laranja, Firebase.js, no centro e na parte esquerda se encontra a Camada de Visualização.

### Diagrama da Camada da Lógica

![Diagrama da Camada da Lógica](https://i.imgur.com/ylMumQ2.png)

A camada de Lógica é composta de cinco unidades: UserLogic, ProductLogic, TransactionLogic, Q&ALogic e MessageLogic. Cada uma delas implementa todas as funções associadas aos casos de uso que se encontram dentro de sua circunferência. Por exemplo, UserLogic oferece a função addNewUser como interface para que a página de criação de contas interaja com o banco de dados. A implementação das unidades dessa camada se dá por meio de objetos JavaScript, que são gerados por *factory functions*.

### Diagrama da Camada de Dados e do *reducer*

![Diagrama da Camada de Dados e do reducer](https://i.imgur.com/JqlRUz8.png)

O reducer é um objeto JavaScript à parte, também gerado por uma *factory function*, que se encarrega da persistência de um estado global para a aplicação. Para esse caso, ele é responsável por atualizar as informações do usuário mantidas no estado sempre que o usuário for logado ou sair da aplicação.

A camada de Dados é implementada pelo objeto Firebase.js, que é responsável por todas a comunicação com o banco de dados. Nesse objeto, há funções responsáveis por ler e escrever nos atributos de cada uma das classes do banco de dados. Essas funções servem como interface com a camada da Lógica, que decide como utilizá-las.

### Diagrama da Camada de Visualização

A camada de Visualização possui três partes principais: Produtos, Navegação e Contas. Ela é implementada por meio de componentes React. Existem também certos componentes que não pertencem a uma parte específica, pois são comuns a todas elas. Os atributos presentes nas classes dos diagramas abaixo representam os *props* dos componentes para que isso se aplica.

As setas indicam que um certo componente contém um outro. Elas apontam na direção pai->filho.

#### Visualização Principal

![Visualização Principal](https://i.imgur.com/MDzpm3I.png)

O componente TopBar.js, ou seja, a barra que fica no topo da página, fornece um meio para o usuário navegar facilmente para diversas partes do site. Ele conta com os componente-filho SearchBar.js (que, por sua vez, tem um componente-filho SearchBarResult.js), NotificationsTab.js, CartPreview.js e MessagesTab.js.

Há também o componente Ad.js, que representa o meio de o site exibir anúncios curados a cada usuário em várias páginas diferentes.

#### Navegação

![Navegação](https://i.imgur.com/jK5oUGo.png)

A parte de Navegação da Visualização conta com três componentes principais: HomePage.js, SearchPage.js e CategoryPage.js. Todos eles fazem uso do compoennte ProductPreview.js para apresentar as informações principais dos produtos aos usuários.

#### Produtos e Contas

![Produtos e Contas](https://i.imgur.com/RJMGKrw.png)

A área esquerda embarca os componentes da parte de Produtos e a área direita, das Contas. A parte de Produtos tem um componente CartPage.js, para a página do carrinho de compras, um componente RegisterProductPage.js, para a página de adição de um novo produto e um componente ProductPage.js, que corresponde às paginas dos produtos. Este último conta com dois componentes-filho: Q&AArea.js, para a seção de dúvidas, e AboutSellerArea.js, para as informações do vendedor.

A parte das Contas possui os componentes ProfilePage.js (para o perfil do usuário), TransactionHistoryPage.js (com um componente-filho TransactionItem.js) e os componentes LogInPage.js e SignUpPage.js.