-As props são valores passados para componentes;
 
-Podemos deixá-los dinâmicos;
 
-Mudando a execução por causa do valor da prop;
 
-O valor é passado como um atributo na chamada do componente;

-E precisa ser resgatado dentro de uma propriedade/argumento chamada props na função de definição do componente

-As props são somente de leitura

 *******Criar uma props:

-Criar arquivo dentro da pasta components respeitando aquele padrão, por ex: SayMyName

-Criar uma função e entre os () escrever props
function SayMyName(props){

function SayMyName(props){
 
    return(

        <div>

            <p> Fala ai {props.nome}, suave?</p>

        </div>
    )
}

export default SayMyName


- Na pasta App.js vai importar e colocar no return:

import HelloWord from './Components/HelloWorld';

import './App.css';

import SayMyName from './Components/SayMyName';

function App() {

  return (

    <div className="App">

        <HelloWord/>

        <SayMyName nome="Márcia"/> //neste caso eu já passo o "valor" da props

    </div>

  );

}

export default App;




Referência: https://www.youtube.com/watch?v=ZLtBdpwg8tI