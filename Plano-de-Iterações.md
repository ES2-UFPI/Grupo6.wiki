## Histórico de Revisões deste Documento

| Data | Versão | Descrição | Ator |
| ---- | ------ | --------- | ---- |
| 15/05/2021 | 0.1 | Sprint 1: Planejamento | Helder Sérvio |
| 31/05/2021 | 0.2 | Sprint 1: Avaliação de Desempenho | Helder Sérvio |
| 08/06/2021 | 0.2 | Sprint 2: Planejamento | Bruno Felipe |


## 1ª Iteração

### Informações do Sprint

| Descrição | Valor |
| ---- | ------ |
| Data de Início | 17/05/2021 |
| Data de Término | 31/05/2021 |
| Total de Pontos | 41 |
| Duração | 14 dias |
| Líder | [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) |

### Papéis

| Papel | Nome |
| ---- | ------ |
| Desenvolvedor e Avaliador | [Bruno Felipe](https://github.com/bruno743) |
| Desenvolvedor e Avaliador | [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) |
| Desenvolvedor e Avaliador | [Uriel Pinheiro Mori](https://github.com/Mori-Uri) |


### História Planejada do Sprint

| Casos de Uso | Tarefa | Issues | Pontos | Responsáveis | Finalizada |
| ----------- | ------ | ------ | ------ | ------------ | ---------- |
| Cadastrar Produto | Implementar camada de dados do produto | [#2](https://github.com/ES2-UFPI/Grupo6/issues/2) | 1 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Cadastrar Produto | Implementar as regras lógicas relacionadas ao cadastro de produto | [#3](https://github.com/ES2-UFPI/Grupo6/issues/3) | 3 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Cadastrar Produto | Implementar a página de cadastro de produtos | [#4](https://github.com/ES2-UFPI/Grupo6/issues/4) | 4 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Cadastrar Produto | Implementar camada de dados do usuário | [#5](https://github.com/ES2-UFPI/Grupo6/issues/5) | 1 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Cadastrar Produto | Implementar as regras lógicas relacionadas aos usuários | [#6](https://github.com/ES2-UFPI/Grupo6/issues/6) | 4 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Buscar Produto | Implementar busca por nome | [#7](https://github.com/ES2-UFPI/Grupo6/issues/7) | 7 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Buscar Produto | Implementar filtragem por categorias | [#8](https://github.com/ES2-UFPI/Grupo6/issues/8) | 5 | [Uriel](https://github.com/Mori-Uri) e [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Buscar Produto | Implementar filtragem por preço | [#9](https://github.com/ES2-UFPI/Grupo6/issues/9) | 5 | [Uriel](https://github.com/Mori-Uri) e [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Adicionar Item ao Carrinho | Criar página do produto com funcionalidade de adicionar ao carrinho | [#10](https://github.com/ES2-UFPI/Grupo6/issues/10) | 4 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Adicionar Item ao Carrinho | Criar página do carrinho com funcionalidade de remover itens | [#11](https://github.com/ES2-UFPI/Grupo6/issues/11) | 3 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Finalizar uma Compra | Criar página de finalização de compra | [#12](https://github.com/ES2-UFPI/Grupo6/issues/12) | 4 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |


## Avaliação do Desempenho

| Membro | Desempenho | Avaliação |
| ---- | ------ | ------ |
| [Bruno Felipe](https://github.com/bruno743) | Executou com êxito as atividades propostas. | 1.0 |
| [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) | Executou com êxito as atividades propostas. | 1.0 |
| [Uriel Pinheiro Mori](https://github.com/Mori-Uri) | Executou com êxito as atividades propostas. | 1.0 |


## Sprint Review

### Planejado

* Cadastro de Produto: Área onde o usuário poderá cadastrar o seu produto e adicionar uma descrição sobre o mesmo.
* Busca: Seleção de categorias, pesquisa por nome e filtragem de preço.
* Carrinho: Listagem dos produtos selecionados pelo usuário.
* Finalizar Compra: Área onde o usuário irá confirmar todos os itens selecionados no carrinho, e realizar a compra dos mesmos.

### Implementado

Todas as tarefas definidas para essa iteração foram implementadas com sucesso.


## Sprint Retrospective

### Problemas

* A ordem usada de desenvolver primeiro as camadas de Dados e Lógica e depois a Visualização foi bastante ineficiente e gerou confusão;
* Alguns erros ainda não estão sendo tratados;
* A estilização da aplicação ainda está bem primitiva;
* Houve uma discrepância entre o que se foi planejado no Detalhamento dos Módulos e a forma como estes foram realmente implementados;
* O uso de queries para filtros e pesquisa, apesar de ser o ideal, ainda não foi aplicado.

### Ações

* Começar a trabalhar sempre a partir da Visualização;
* Tratar os erros remanescentes em suas respectivas páginas;
* Melhorar a estilização das páginas já feitas;
* Atualizar a estrutura do projeto ou do Diagrama dos Módulos;
* Introduzir queries para a filtragem e busca.



## 2ª Iteração

### Informações do Sprint

| Descrição | Valor |
| ---- | ------ |
| Data de Início | 14/06/2021 |
| Data de Término | 28/06/2021 |
| Total de Pontos | 27 pontos |
| Duração | 14 dias |
| Líder | [Bruno Felipe](https://github.com/bruno743) |

### Papéis

| Papel | Nome |
| ---- | ------ |
| Desenvolvedor e Avaliador | [Bruno Felipe](https://github.com/bruno743) |
| Desenvolvedor e Avaliador | [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) |
| Desenvolvedor e Avaliador | [Uriel Pinheiro Mori](https://github.com/Mori-Uri) |


### História Planejada do Sprint

| Casos de Uso | Tarefa | Issues | Pontos | Responsáveis | Finalizada |
| ----------- | ------ | ------ | ------ | ------------ | ---------- |
| Avaliar produto | Criar interface de avaliação | [#54](https://github.com/ES2-UFPI/Grupo6/issues/54) | 3 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Enviar mensagem privada | Implementar as regras lógicas e a camada de dados relacionadas às mensagens | [#55](https://github.com/ES2-UFPI/Grupo6/issues/55) | 3 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Enviar mensagem privada | Implementar a parte de interface das mensagens  | [#56](https://github.com/ES2-UFPI/Grupo6/issues/56) | 6 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Notificações | Implementar a parte de interface de notificações | [#57](https://github.com/ES2-UFPI/Grupo6/issues/57) | 3 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Notificações | Implementar as regras lógicas do sistema de notificações | [#58](https://github.com/ES2-UFPI/Grupo6/issues/58) | 7 | [Helder](https://github.com/heldersrvio) | <ul><li>- [ ] Não </li></ul> |
| Visualizar histórico de transações | Implementar as regras lógicas e a camada de dados das transações | [#59](https://github.com/ES2-UFPI/Grupo6/issues/59) | 1 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Visualizar histórico de transações | Implementar página de histórico de transações | [#60](https://github.com/ES2-UFPI/Grupo6/issues/60) | 4 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |

## Avaliação do Desempenho

| Membro | Desempenho | Avaliação |
| ---- | ------ | ------ |
| [Bruno Felipe](https://github.com/bruno743) | Executou com êxito as atividades propostas. | 0.9 |
| [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) | Executou com êxito as atividades propostas. | 1.2 |
| [Uriel Pinheiro Mori](https://github.com/Mori-Uri) | Executou com êxito as atividades propostas. | 0.9 |


## Sprint Review

### Planejado

* Mensagens: Implementar área onde os usuários podem se comunicar entre si em relação a uma compra.
* Notificação: Criação da página e do sistema de notificações do site que alertará o usuário sobre qualquer novidade, alerta ou mensagens.
* Avaliação: Sistema onde pode ser avaliado a transação ocorrida com um usuário.
* Transação: A parte da aplicação onde tem a funcionalidade na qual um usuário poderá realizar a compra de um produto que está sendo vendido na plataforma e também onde será organizado todo o seu histórico de compras.

### Implementado

Somente a parte de notificação não foi implementada completamente nesta sprint, pois será necessário utilizar de alguns recursos ainda não foram adicionados na aplicação durante o desenvolvimento anterior.


## Testes

| Membro | Issue | Commit |
| ---- | ------ | ------ |
| [Bruno Felipe](https://github.com/bruno743) |  |  |
| [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) | [#68](https://github.com/ES2-UFPI/Grupo6/issues/60) | [356661c50a71cd50d69e455b6083aa668b93ca26](https://github.com/ES2-UFPI/Grupo6/commit/356661c50a71cd50d69e455b6083aa668b93ca26) |
| [Uriel Pinheiro Mori](https://github.com/Mori-Uri) |  |  |


## Sprint Retrospective

### Problemas

* A incapacidade de concluir uma atividade planejada, no caso o sistema de notificações;
* Pouco uso de testes;
* A aplicação não carrega as rotas corretamente no deploy.

### Ações

* Planejar melhor atividades, atentando para as necessidades na implementação de uma nova feature;
* Melhorar a criação de testes, visando a diminuir a possibilidade de erros quando a integração for feita.



## 3ª Iteração

### Informações do Sprint

| Descrição | Valor |
| ---- | ------ |
| Data de Início | 05/07/2021 |
| Data de Término | 19/07/2021 |
| Total de Pontos | 51 pontos |
| Duração | 14 dias |
| Líder | [Uriel Pinheiro Mori](https://github.com/Mori-Uri) |

### Papéis

| Papel | Nome |
| ---- | ------ |
| Desenvolvedor e Avaliador | [Bruno Felipe](https://github.com/bruno743) |
| Desenvolvedor e Avaliador | [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) |
| Desenvolvedor e Avaliador | [Uriel Pinheiro Mori](https://github.com/Mori-Uri) |


### História Planejada do Sprint

| Casos de Uso | Tarefa | Issues | Pontos | Responsáveis | Finalizada |
| ----------- | ------ | ------ | ------ | ------------ | ---------- |
| Notificações | Implementar as regras lógicas do sistema de notificações | [#58](https://github.com/ES2-UFPI/Grupo6/issues/58) | 10 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Campo de Dúvidas | Implementar a parte de visualização do campo de dúvidas | [#88](https://github.com/ES2-UFPI/Grupo6/issues/88) | 4 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Campo de Dúvidas | Implementar a parte lógica e de dados do campo de dúvidas | [#89](https://github.com/ES2-UFPI/Grupo6/issues/89) | 4 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Cancelamento de Pedidos | Implementação da parte de visualização do cancelamento de pedido | [#90](https://github.com/ES2-UFPI/Grupo6/issues/90) | 4 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Cancelamento de Pedidos | Implementação da parte lógica do cancelamento de pedido | [#91](https://github.com/ES2-UFPI/Grupo6/issues/91) | 5 | [Bruno](https://github.com/bruno743) | <ul><li>- [ ] Não </li></ul> |
| Categorias Populares | Implementação da parte lógica das categorias populares | [#92](https://github.com/ES2-UFPI/Grupo6/issues/92) | 4 | [Bruno](https://github.com/bruno743) | <ul><li>- [X] Sim </li></ul> |
| Anúncios Populares | Implementação da parte de visualização dos anúncios promocionais | [#93](https://github.com/ES2-UFPI/Grupo6/issues/93) | 4 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Anúncios Populares | Implementação da parte lógica dos anúncios promocionais | [#94](https://github.com/ES2-UFPI/Grupo6/issues/94) | 6 | [Helder](https://github.com/heldersrvio) | <ul><li>- [X] Sim </li></ul> |
| Cadastro de Usuário e Login | Implementação da camada de visualização do login e cadastro | [#95](https://github.com/ES2-UFPI/Grupo6/issues/95) | 6 | [Uriel](https://github.com/Mori-Uri) | <ul><li>- [X] Sim </li></ul> |
| Cadastro de Usuário e Login | Implementação da camada lógica do login e cadastro | [#96](https://github.com/ES2-UFPI/Grupo6/issues/96) | 4 | [Bruno](https://github.com/bruno743) | <ul><li>- [ ] Não </li></ul> |


## Avaliação do Desempenho

| Membro | Desempenho | Avaliação |
| ---- | ------ | ------ |
| [Bruno Felipe](https://github.com/bruno743) | Executou com êxito as atividades. | 1.0 |
| [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) | Executou com êxito as atividades. | 1.0 |
| [Uriel Pinheiro Mori](https://github.com/Mori-Uri) | Executou com êxito as atividades. | 1.0 |


## Sprint Review

### Planejado

* Finalizar a implantação do sistema de notificações do site.
* Campo de dúvidas: Implementar o campo onde as dúvidas serão realizadas e seus sistema lógico.
* Cancelamento de Pedidos: Realizar a implantação dos botões de cancelamento e de mesnagem e seu funcionamento lógico.
* Categorias Populares: Implementação da parte lógica das categorias mais populares do site.
* Anúncios Populares: A implementação do local e como esses anúncios são apresentados no site e seu funcionamento lógico a partir do comportamento de cada usuário.
* Cadastro de Usuário e Login: Criação das páginas de realização de cadastro e login, realizar a integração com o sistema de autenticação e sua implementação lógica.

### Implementado

* Das issues propostas somente a camada lógica do cancelamento de um pedido e a autenticação para login e cadastro não foram implementadas. As demais foram implementadas com sucesso no protótipo.


## Testes

| Membro | Issue | Commit |
| ---- | ------ | ------ |
| [Bruno Felipe](https://github.com/bruno743) |  |  |
| [Helder de Melo Sérvio Filho](https://github.com/heldersrvio) | | [861e9ceca771b23e3b54d49801fb6c77942d7a1d](https://github.com/ES2-UFPI/Grupo6/commit/861e9ceca771b23e3b54d49801fb6c77942d7a1d) |
| [Uriel Pinheiro Mori](https://github.com/Mori-Uri) | [#107](https://github.com/ES2-UFPI/Grupo6/issues/107) | [bfca389d3c11eebf1c42c6242835a3338c5d3034](https://github.com/ES2-UFPI/Grupo6/commit/bfca389d3c11eebf1c42c6242835a3338c5d3034)|

## Sprint Retrospective

### Problemas

* Ter realizado os testes depois que as funcionalidades foram implementadas.
* Realizar o login direto pelo banco de dados.
* Dificuldades de adaptar a parte de visual do site para várias telas de resoluções diferentes.


### Ações

* Realizar os testes antes de implementar as funcionalidades.
* Utilizar os mecanismos de autenticação do Firebase.
* Utilizar os simuladores de visualização em dispositivos móveis durante o desenvolvimento.
