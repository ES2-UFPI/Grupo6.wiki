# Diagrama de Implantação

![Diagrama Completo](https://i.imgur.com/KACv4P9.png)

O Brechonline é implantado em dois espaços principais: o servidor _GitHub Pages_, no qual é feito o _deploy_ e que se encarregará de hospedar o _front-end_ da aplicação, e o servidor _Firebase_, o qual abrigará o _back-end_ da aplicação.

No _front-end_, hospedado no servidor _GitHub Pages_, a camada de dados usa a API RESTful fornecida pelo _Firebase_ para comunicar-se com o _back-end_ da aplicação. A manipulação de funções dessa API é feita apenas na camada de dados — as outras camadas devem, direta ou indiretamente, passar suas requisições a essa camada caso necessitem de ler ou escrever algum dado do _back-end_. Como é padrão nas APIs RESTful, a comunicação ocorre pelo protocolo HTTP.

No _back-end_, o servidor _Firebase_, por meio de seu serviço _Cloud Firestore_, garante à aplicação a persistência dos dados e é responsável por atender às requisições feitas a partir do _front-end_ por meio da API.