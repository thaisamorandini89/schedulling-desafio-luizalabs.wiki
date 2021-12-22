### Bem-vindo ao schedulling-desafio-luizalabs! 🚀

A linguagem utilizada para o desenvolvimento do microserviço foi a linguagem node.js e o banco de dados postgresql

Para baixar o projeto do github basta colocar o comando:

git clone https://github.com/thaisamorandini89/schedulling-desafio-luizalabs

Depois para instalar as dependências basta digitar o seguinte comando:

npm install

O desafio proposto foi criar um microserviço a envio de comunicação da empresa

Para testar as rotas : basta usar aplicação client api como postman

Tem que ter 3 rotas 

A 1º Agendamento de envio de comunicação acessar: usando o verbo http POST e a url http://localhost:3000/schedullings e passar no body 
{
    "estimateAt": "2021-12-23 10:55:00",
    "destination": "thaisamorandini@gmail.com",
    "messenger": "Teste do envio e-mail"
}

Lembrando que o destination pode ser um e-mail ou telefone porque a parte de envio que não precisava ser implementada no momento tem que aceitar um email, telefone para receber sms, email, whatshapp.Todos os campos são obrigatórios.

A 2º Consulta de envio de comunicação acessar: usando o VERBO http GET e a url http://localhost:3000/schedullings

Também foi implementada a rota para consultar por id o agendamento para isto basta usar o o VERBO http GET e a url http://localhost:3000/schedullings/:id
e passar como parametro o id do agendamento

A º Cancelamento de envio de comunicação acessar: usando o VERBO http DELETE e a url http://localhost:3000/schedullings/:id e passar como parametro o id do agendamento


