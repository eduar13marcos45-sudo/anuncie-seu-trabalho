```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Anuncie Aqui Seu Trabalho</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f4f4f4;
}

header{
background:#0a63ff;
color:white;
text-align:center;
padding:20px;
}

.container{
width:90%;
margin:auto;
padding:20px;
}

.box{
background:white;
padding:20px;
border-radius:10px;
margin-top:20px;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

input{
width:100%;
padding:10px;
margin-top:10px;
margin-bottom:10px;
border-radius:5px;
border:1px solid #ccc;
}

button{
background:#0a63ff;
color:white;
padding:10px 20px;
border:none;
border-radius:5px;
cursor:pointer;
}

button:hover{
background:#084bcc;
}

.pix{
text-align:center;
background:#e8f8f5;
padding:20px;
border-radius:10px;
}

.anuncio{
background:white;
padding:15px;
border-radius:8px;
margin-top:10px;
box-shadow:0 0 5px rgba(0,0,0,0.2);
}

footer{
background:#111;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

</style>
</head>

<body>

<header>
<h1>Anuncie Aqui Seu Trabalho</h1>
<p>Anuncie seu serviço por apenas <b>R$19,99</b></p>
</header>

<div class="container">

<div class="box">
<h2>Criar Conta</h2>

<input type="text" id="cadastroNome" placeholder="Seu nome">
<input type="email" id="cadastroEmail" placeholder="Seu email">
<input type="password" id="cadastroSenha" placeholder="Senha">

<button onclick="criarConta()">Criar conta</button>

</div>

<div class="box">
<h2>Login</h2>

<input type="email" id="loginEmail" placeholder="Email">
<input type="password" id="loginSenha" placeholder="Senha">

<button onclick="login()">Entrar</button>

<p id="status"></p>

</div>

<div class="box pix">

<h2>Pagamento para anunciar</h2>

<p><b>Valor:</b> R$19,99</p>

<p><b>Chave PIX:</b> 11982505924</p>

<img src="https://chart.googleapis.com/chart?chs=250x250&cht=qr&chl=00020126580014BR.GOV.BCB.PIX013611982505924520400005303986540519.995802BR5920ANUNCIE%20SEU%20TRABALHO6009SAO%20PAULO62070503***6304ABCD">

<p>Escaneie o QR Code para pagar</p>

</div>

<div class="box">

<h2>Criar anúncio</h2>

<input type="text" id="profissao" placeholder="Profissão">

<input type="text" id="cidade" placeholder="Cidade">

<input type="text" id="telefone" placeholder="Telefone ou WhatsApp">

<input type="text" id="descricao" placeholder="Descrição do serviço">

<button onclick="criarAnuncio()">Publicar anúncio</button>

</div>

<h2>Anúncios</h2>

<div id="listaAnuncios"></div>

</div>

<footer>

<p>Pagamento PIX: 11982505924</p>

<p>Suporte: (11) 98250-5924</p>

<p>© 2026 Anuncie Aqui Seu Trabalho</p>

</footer>

<script>

let usuarios = []
let logado = false

function criarConta(){

let nome = document.getElementById("cadastroNome").value
let email = document.getElementById("cadastroEmail").value
let senha = document.getElementById("cadastroSenha").value

usuarios.push({nome,email,senha})

alert("Conta criada com sucesso!")

}

function login(){

let email = document.getElementById("loginEmail").value
let senha = document.getElementById("loginSenha").value

let usuario = usuarios.find(u => u.email == email && u.senha == senha)

if(usuario){

logado = true
document.getElementById("status").innerText = "Login realizado!"

}else{

document.getElementById("status").innerText = "Email ou senha incorretos"

}

}

function criarAnuncio(){

if(!logado){

alert("Você precisa fazer login primeiro")

return

}

let profissao = document.getElementById("profissao").value

let cidade = document.getElementById("cidade").value

let telefone = document.getElementById("telefone").value

let descricao = document.getElementById("descricao").value

let anuncio = `

<div class="anuncio">

<p><b>Profissão:</b> ${profissao}</p>

<p><b>Cidade:</b> ${cidade}</p>

<p>${descricao}</p>

<p><b>Contato:</b> ${telefone}</p>

</div>

`

document.getElementById("listaAnuncios").innerHTML += anuncio

}

</script>

</body>
</html>
```
