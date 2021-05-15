## Preparação do Ambiente de Trabalho

Inicialmente, para começar a trabalhar no projeto, é necessário instalar o _Node.js_ e o _npm_. O _Node.js_ é um ambiente _runtime_ para JavaScript que permite o uso desse linguagem tanto no _front-end_ quanto no _back-end_. Já _npm_ é um gerenciador de pacotes para o _Node.js_ que é responsável por cuidar de todas as dependências do projeto. Com a ferramenta da linha de comando do _npm_, é possível baixar qualquer pacote publicado no registro e usá-lo no projeto como uma dependência.

Primeiramente, deve-se checar se o _Node.js_ e o _npm_ já estão instalados executando os seguintes comandos na interface de linha de comando:

```
node -v  
npm -v
```

A versão do _npm_ deve ser maior ou igual a 4.4.0. Se o _Node.js_ ou o _npm_ não tiver sido instalado, pode-se instalá-los com o _nvm_, que constitui um modo mais seguro de gerenciar as versões do _Node_. Para o Linux e o OSX, o _nvm_ pode ser instalado com o comando:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```
E depois, verifica-se se a instalação ocorreu como previsto com o comando:

```
command -v nvm
```

Para quaisquer problemas durante a instalação do _nvm_ no Linux ou OSX, favor consultar o [o repositório oficial do _nvm_](https://github.com/nvm-sh/nvm).

A seguir, a instalação do _Node_ e do _npm_ com os seguintes comandos:

```
nvm install node
nvm install-latest-npm
``` 

No Windows, pode-se usar o _nvm-windows_. O instalador pode ser baixado [aqui](https://github.com/coreybutler/nvm-windows/releases). Se houver uma versão do _Node.js_ ou do _npm_ já instalada, é necessário deletá-las antes da instalação do _nvm-windows_.

Após instalado o _nvm-windows_, deve-se verificar quais versões estáveis do _Node.js_ estão disponíveis com o comando:

```
nvm list available
```

As versões estáveis estarão listadas na coluna 'LTS'. Em seguida, executa-se o comando
`
nvm install <version>
`
substituindo `<version>` pelo número da última versão estável do _Node_. Com o mesmo número de versão, utiliza-se o comando `nvm use <version>` para especificar a versão a ser usada. A versão corrente do _npm_ pode ser verificada com `npm --version`.

Para _debugging_ da instalação usando o _nvm-windows_, [consultar o repositório oficial](https://github.com/coreybutler/nvm-windows).

Feito isso, é hora de instalar e usar o _create-react-app_. O _create-react-app_ é um pacote que torna bem simples a criação de uma nova aplicação _React_, instalando consigo vários outros pacotes úteis, como o _Jest_, para testes, o _webpack_, que gerencia os módulos da aplicação, e o _Babel_, um 'transpirador de código' que garante a compatibilidade da aplicação com navegadores que fazem uso de versões mais antigas do JavaScript. Para criar uma nova aplicação React usando o _create-react-app_, basta executar o seguinte comando:

```
npx create-react-app <nome_da_aplicacao>
```

O _create-react-app_ será instalado localmente e um diretório novo para a aplicação será criado com o nome fornecido em `<nome_da_aplicacao>`. Para ver a aplicação sendo executada localmente, faz-se:

```
npm start
```

Se se estiver utilizando uma versão baixada deste repositório para realizar testes ou contribuir, a criação de uma nova aplicação com _create-react-app_ evidentemente não se aplica. Nesse caso, basta usar o comando `npm install` para instalar as dependências especificadas em _package-lock.json_.

Por fim, a aplicação faz uso da biblioteca _Prettier_ para padronizar e automatizar a estilização do código. Qualquer contribuição ao código do repositório deve ser feita apenas após ser submetida à avaliação de _Prettier_. A biblioteca pode ser instalada com o comando:

```
npm install --save-dev --save-exact prettier
```

Para submeter o código à avaliação e à formatação de _Prettier_, usa-se o comando:

```
npx prettier --write .
```


## Redux

Na maioria dos casos dentro da aplicação, os estados são locais. Isso quer dizer que, por exemplo, o estado de 'exibindo uma mensagem de erro' na página de registro de um novo produto só é relevante para aquela página; nenhuma outra página ou componente da aplicação precisa ter conhecimento desse estado. Contudo, existem alguns estados que necessitam serem conhecidos por vários lugares dentro da aplicação. Esses são os estados relacionados ao usuário. Por exemplo, tanto a página de registro de um novo produto quanto a página de finalização de compra precisam saber se há um usuário logado (já que, se não houver, o usuário não terá a permissão de adicionar ou comprar produtos).

Para esses casos, usa-se o _Redux_. O _Redux_ é um padrão e uma biblioteca que permite à aplicação possuir um estado global, compartilhado por todos os componentes e páginas. Além disso, o _Redux_ define regras para a criação e atualização desse estado, garantindo que ele seja gerenciado de uma forma segura.

![Redux Logo](https://redux.js.org/img/redux-logo-landscape.png)

### Instalação

Em vários projetos que fazem uso do _Redux_, é costumeiro instalá-lo na forma do _Redux Toolkit_, acompanhado de outros pacotes que facilitam o desenvolvimento. Contudo, como o uso do _Redux_ nesse projeto é bastante simples e focado apenas no estado de _login_ e nos dados do usuário, não se fará o uso desses pacotes extras.

Primeiramente, instala-se a biblioteca _react-redux_, responsável pela integração entre o _React_ e o _Redux_ no projeto, da seguinte forma:

```
npm install react-redux
```

Feito isso, passa-se à instalação do _Redux_:

```
npm install redux
```

### Conceitos básicos

Há seis conceitos principais que se deve ter em mente ao trabalhar em uma aplicação _Redux_: **actions**, **action creators**, **reducers**, **stores**, **dispatch** e **selectors**.

**Actions** são objetos que representam ações e são compostos por um tipo _type_ e outros campos opcionais.

```javascript
const loginUser = {
  type: 'LOGIN',
  username: 'abc12',
};
```

No exemplo acima, _loginUser_ é uma **action**.

**Action creators** são funções que retornam um objeto **action**. Dessa forma, não é necessário escrever manualmente um novo objeto **action** a cada vez que se precisar de um, apenas passar os parâmetros necessários à função **action creator** e ela retornará o objeto desejado. No exemplo abaixo, a função _login_ cria uma **action** diferente baseado no nome de usuário passado a ela.

```javascript
const login = (username) => {
  type: 'LOGIN',
  username,
};
```

**Reducers** são funções que retornam um novo estado baseado apenas no estado anterior e na **action** recebida. Elas não podem executar operações assíncronas e também não devem modificar o estado diretamente: as atualizações são feitas por meio de cópias do estado anterior e são essas cópias (ou simplesmente um novo objeto representando o novo estado) que serão retornadas.

```javascript
const initialState = {
  loggedInUser: null,
};

const userReducer = (state = initialState, action) => {
  if (action.type === 'LOGIN') {
    return {
      loggedInUser: action.username,
    };
  }
  return state;
};
```