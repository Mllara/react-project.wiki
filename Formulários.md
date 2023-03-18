Na pasta Form.js

function Form(){

    function cadastrarUsuario(e){

        e.preventDefault()

        console.log('Cadastrou o usuario')

    }

    return (

        <div>

            <h1>Meu cadastro</h1>

            <form onSubmit={cadastrarUsuario}>

                <div>

                    <input type="text" placeholder="Digite o seu nome" />

                </div>

                <div>

                    <input type="submit" value="Cadastrar" />

                </div>

            </form>

        </div>

    )

}

export default Form



Na pasta App.js

import './App.css';

import Evento from './Components/Eventos'

import Form from './Components/Form'


function App() {

  const nome = 'Maria'

  return (

    <div className="App">

      <h1>Testando Eventos</h1>

      <Evento numero="1"/>

      <Evento numero="2"/>

      <Form />

    </div>

  );

}

export default App;