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

Além disso, para lidar com múltiplas páginas, que é o caso do Brechonline, é necessário instalar a biblioteca _react-router-dom_:

```
npm install react-router-dom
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

## React

O React é uma biblioteca de código aberto para interfaces gráficas (GUI) que tem como foco tornar a experiência do usuário com a interface mais eficiente. Também conhecido como React JS, o componente do React é fácil de escrever porque ele usa JSX, uma extensão de sintaxe opcional para JavaScript. Ela permite que você combine HTML com JavaScript.

```javascript
function Component(props){
    return(
        <div>
            <h1>
                <p>{props.parametro_1}</p>
            </h1>
            <h2>
                <p>{props.parametro_2}</p>
            </h2>
            <div>
                <button>Botão</button>
            </div>
        </div>
    )
}
```

A função acima é um componente, componentes são o que baseiam o React, e o que se encontra em return é o JSX. Em React os componentes são chamados por alguma entidade que será responsável por renderizar seu conteúdo.

```javascript
ReactDOM.render(
    <Component parametro_1='0' parametro_2='1' />,
    document.getElementById('root')
)
```

Isso pode ser visto nos arquivos gerados na criação da aplicação React.

![react-app](https://i.imgur.com/aVhpqbj.png)

Para visualizar o que está sendo feito é preciso usar o seguinte comando:

```
npm start
```

![react-run](https://i.imgur.com/UxFFLhX.jpg)

De início é isso que é gerado para ser visto, por padrão na porta 3000.

Conceitos importantes para se conhecer: hooks e props.
Os Hooks nos ajudam a organizar a lógica que será usada em um componente. Podemos até criar nossos próprios Hooks para reutilizar a lógica em vários componentes.
Os dois principais Hooks são: useState e useEffect.
O useState nos permite criar estados em um componente criado a partir de uma função. O useState() cria uma variável que controlará o estado do componente.

```javascript
function Contador (){
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>{nome}</p>
            <button onClick={() => setCount(count+1)} >CLICK</button>
        </div>
    )
}
```

Para este Hook nós passamos o valor inicial do estado, em nosso exemplo, 0. Como retorno temos a variável com o valor do estado, que demos o nome de count, e uma função que serve unicamente para atualizar o valor desta variável, que demos o nome de setCount.
Veja que no clique do botão apenas chamamos esta função setCount(), passando o novo valor.
Por estar tudo declarado dentro da própria função, não temos mais a necessidade de utilizar o this, que pode ser complicado de ser compreendido no JavaScript para iniciantes, causando erros no código.

O useEffect é um Hook que serve para lidar com os efeitos.

```javascript
function Busca (){
    const [produto, setProduto] = useState('Leite');

    useEffect(() => {
        Produtos.buscar(produto);
    })

    return (
        <div>
            <p>{produto}</p>
            <button onClick={() => setProduto('Chocolate')} >CLICK</button>
        </div>
    )
}
```

O useEffect() recebe como primeiro parâmetro uma função que será executada assim que o componente renderizar.
Dessa maneira como está escrito, a função passada ao useEffect() será executada sempre que o componente for atualizado.
É possível definir facilmente quando que esta função será executada novamente. Basta passar como segundo parâmetro ao useEffect() um Array com as variáveis que controlarão esse Hook.

```javascript
useEffect(() => {
    Produtos.buscar(produto);
}, [produto])
```

Dessa maneira a função é executada apenas quando a variável produto for alterada.

```javascript
useEffect(() => {
    Produtos.buscar(produto);
}, [])
```

E para que a função seja executada apenas uma vez, que é quando o componente é inserido na tela, basta passar um Array vazio.

As props são como argumentos de funções, e podem ser enviadas para os componentes como atributos.

```javascript
function Hi(props){
    return(
        <div>
            <p>Bom dia, {props.subject}.</p>
        </div>
    )
}
```

```javascript
ReactDOM.render(
    <Hi subject='pessoal' />,
    document.getElementById('root')
)
```

O resultado disso seria:
```
Bom dia, pessoal.
```

Tutorial em vídeo: https://youtu.be/BojafEY9DtE
[TutorialReact](https://youtu.be/BojafEY9DtE)

## Jest

Jest é uma biblioteca de JavaScript para criar, executar e estruturar testes.
Jest é um dos executores de teste mais populares atualmente e a escolha padrão para projetos React.

Como criar testes?
Para isso é bom pensar nos testes como partes do código que verificam se uma determinada função produz o resultado esperado.
Esta é a aparência de um fluxo de teste típico:
•	import da função a ser testada
•	dar uma entrada para a função
•	definir o que esperar como saída
•	verificar se a função produz a saída esperada

Um exemplo de teste:

```javascript
function soma(a, b){
    return(a+b)
}

describe('Casos de teste', ()=>{
    test(('primeiro teste', ()=>{
        expect(soma(1, 2)).toBe(3)
    }))
})
```

Para executar o teste, usar o seguinte comando:

```
npm test
```

Resultado:

![result-test](https://i.imgur.com/vFifvbz.png)

O Jest a princípio era usado apenas para testes em aplicações React, mas com o tempo foi se tornando a principal ferramenta para plataformas JavaScript, uma vez que torna os testes mais flexíveis e simples.

Tutorial em vídeo: https://youtu.be/LrFMb31hY4o
[TutorialJest](https://youtu.be/LrFMb31hY4o)

## Firebase
O Firebase é um conjunto de serviços do Google que funciona principalmente como um serviço backend completo e pronto para uso, feito para aplicações mobile e web. Nesse serviço é possível realizar autenticação, armazenamento e leitura de dados com o Firestore, e também o uso de machine learning. No caso da nossa aplicação o foco será na parte de autenticação e no Firebase.
Após realizar a criação de um projeto no Firebase, é preciso baixar todas as ferramentas necessárias para poder utilizá-lo em sua aplicação. No Windows Power Shell é necessário executar a seguinte linha de comando:

```
npm install firebase -tools -g
```

Depois de ter executado esse comando e realizado o download e instalação de todas as ferramentas necessárias, iremos para o Visual Studio Code, escolhemos uma pasta vazia e realizaremos o download de todos os arquivos base para iniciar o projeto. Para isso é necessário digitar no prompt de comando:

```
firebase init hosting
```

Após confirmar todas as opções fornecidas e todos os arquivos essenciais baixados, criaremos um arquivo JavaScript na pasta public. Após isso executaremos o seguinte comando para poder exibir a página html em uma porta local no navegador:


```
firebase serve
```

Agora iremos implementar o serviço de autenticação do firebase, para isso colocaremos um botão no nosso index.html com referência a autenticação:

```html
<button onclick="googleLogin()">
                  Login com o Google
            </button>
```

E no arquivo javascript ficaria assim a função de execução da autenticação:

```javascript
function googleLogin() {
            const provider = new firebase.auth.GoogleAuthProvider();
firebase.auth().signInWithPopup(provider)
.then(result => {
            const user = result.user;
           document.write(`Seja bem-vindo${user.displayName} !`);
            console.log(user)
        })
            .catch(console.log)
    
   }:

```

Com esta função é possível agora realizar logins com autenticação nesta aplicação.
Agora para o Firestore, é necessário criar sua coleção e documentos como demonstrado abaixo:

![Firestore](https://i.imgur.com/NSwH1tS.jpg)

Podemos ir para o código do JavaScript adicionar a seguinte função para podermos ler esses dados do Firestore e podemos exibi-los no nosso site:

```javascript
const db = firebase.firestore();
constmyProduct=db.collection('Produtos').doc('firstProduct');

    myProduct.get()
        .then(doc => {
            const data = doc.data();
            document.write( data.title + `<br>`)
            document.write( data.value + `<br>`)
            document.write( data.description + `<br>`)
    })
```

E para podermos alterar o valor destes dados no Firebase podemos adicionar as seguintes linhas de código no index.html e no arquivo JavaScript:

```html
<body>
<h1 id = "title"></h1>
<input onchange="updatePost(event)">
<script src = "app.js"> </script>
</body>
```

```javascript
document.addEventListener("DOMContentLoaded", event => {

    const app = firebase.app();

    const db = firebase.firestore();

    const myProduct = db.collection('products').doc('firstProduct');

    myProduct.onSnapshot(doc => {

        const data = doc.data();
        document.querySelector('#title').innerHTML = data.title
    })
});

function updatePost(e) {
    const db = firebase.firestore();
    const myProduct = db.collection('products').doc('firstProduct');
    myProduct.update({ title: e.target.value })
}
```
Com isso é possível realizar o básico utilizando o Firebase. Aqui está um vídeo explicando todo esse processo com mais detalhes e informações:

Vídeo Exemplo - https://www.youtube.com/watch?v=K6jxecQ5EVY

## Redux

Na maioria dos casos dentro da aplicação, os estados são locais. Isso quer dizer que, por exemplo, o estado de 'exibindo uma mensagem de erro' na página de registro de um novo produto só é relevante para aquela página; nenhuma outra página ou componente da aplicação precisa ter conhecimento desse estado. Contudo, existem alguns estados que necessitam serem conhecidos por vários lugares dentro da aplicação. Esses são os estados relacionados ao usuário e à manipulação dos itens do carrinho. Por exemplo, tanto a página de registro de um novo produto quanto a página de finalização de compra precisam saber se há um usuário logado (já que, se não houver, o usuário não terá a permissão de adicionar ou comprar produtos).

Para esses casos, usa-se o _Redux_. O _Redux_ é um padrão e uma biblioteca que permite à aplicação possuir um estado global, compartilhado por todos os componentes e páginas. Além disso, o _Redux_ define regras para a criação e atualização desse estado, garantindo que ele seja gerenciado de uma forma segura.

![Redux Diagram](https://blog.codecentric.de/files/2017/12/Bildschirmfoto-2017-12-01-um-08.53.32.png)

### Instalação

Em vários projetos que fazem uso do _Redux_, é costumeiro instalá-lo na forma do _Redux Toolkit_, acompanhado de outros pacotes que facilitam o desenvolvimento. Contudo, como o uso do _Redux_ nesse projeto é bastante simples e focado apenas no estado de _login_, nos dados do usuário e no carrinho, não se fará o uso desses pacotes extras.

Primeiramente, instala-se a biblioteca _react-redux_, responsável pela integração entre o _React_ e o _Redux_ no projeto, da seguinte forma:

```
npm install react-redux
```

Feito isso, passa-se à instalação do _Redux_:

```
npm install redux
```

### Conceitos Básicos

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

O código acima cria um estado inicial, representado pela constante _initialState_, no qual o campo _loggedInUser_ é null, ou seja, não há nenhum usuário logado. O **reducer** _userReducer_ recebe como parâmetros _state_, que será igual ao estado inicial caso o chamador não passar nenhum argumento, e _action_, o objeto **action** representando a ação a ser executada. Se a ação tiver como _type_ 'LOGIN', então o **reducer** retornará um novo estado com o nome de usuário do objeto **action**. Caso contrário, o **reducer** apenas retornará o estado anterior.

**Stores** são os objetos nos quais fica guardado o estado global da aplicação. Elas possuem um método _getState_ que retorna o estado atual, conforme exemplificado no código abaixo.

```javascript
const store = createStore(reducer.userReducer);
console.log(store.getState());
// { loggedInUser: null }
```

Para atualizar o estado da aplicação, usa-se o método **dispatch**. Esse método pertence à **store** e recebe um objeto **action** que será passado ao **reducer** da **store**.

```javascript
store.dispatch(login('abc12')); // Usando o action creator definido acima para criar um objeto action de tipo 'LOGIN' com o nome de usuário 'abc12'
console.log(store.getState());
// { loggedInUser: 'abc12' }
```

Para extrair uma parte específica do estado da aplicação, usam-se as funções **selectors**. Elas recebem o estado e retornam apenas os campos de que se precisa.

```javascript
const selectUserName = useSelector((state) => state.loggedInUser); // useSelector é um hook de react-redux
console.log(selectUserName(store.getState()));
// 'abc12'
```

### Fluxo de Dados

A maneira como os dados fluem no _Redux_ é bastante similar ao fluxo de dados dentro dos componentes _React_: a interface da aplicação reflete o estado corrente e, quando o usuário dispara algum evento, o estado é atualizado conformemente e a interface muda de acordo com as alterações sofridas pelo estado. A diferença maior está no fato de que isso se dá de forma global no caso do _Redux_, compreendendo toda a aplicação.

Inicialmente, uma **store** é criada usando um **reducer** raiz. O estado inicial será o resultado da chamada do **reducer** pela **store**. A interface, nas partes da aplicação em que o estado global for utilizado, é renderizada, então, de acordo com o estado inicial.

Quando o usuário dispara um evento que pode influenciar o estado global, a aplicação usa o método **dispatch** (e geralmente um **action creator** para a geração da **action** apropriada) para despachar uma ação à **store**. A **store**, então, executa o **reducer** novamente com o estado anterior e a **action** recebida pelo **dispatch**, atualizando o estado de acordo com o retorno do **reducer**. As partes da interface que estão observando mudanças no estado global serão, a seguir, notificadas da mudança de estado pela **store** e serão atualizadas de acordo com o novo estado.

![Example](https://redux.js.org/assets/images/ReduxDataFlowDiagram-49fa8c3968371d9ef6f2a1486bd40a26.gif)

A animação acima ilustra como ocorre o fluxo de dados em uma aplicação na qual os usuários podem depositar ou sacar de um saldo global. A sequência ocorre da seguinte forma:

* A interface reflete o estado inicial de saldo $0
* O usuário clica em um botão para realizar um depósito de $10
* O tratador de eventos chama o método **dispatch** com uma **action** de tipo 'deposit' e _payload_ 10
* A **store** passa a **action** recebida, junto com o estado anterior ao **reducer**
* O **reducer** retorna um novo estado

### Exemplo

Vídeo: https://drive.google.com/file/d/1b2MUYIDjuk1HT7F4dcl37fjk8Kb0JvbM/view?usp=sharing