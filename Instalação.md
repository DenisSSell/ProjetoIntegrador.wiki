# Guia de Instalação

## Requisitos

- Docker 4.32 ou superior ( Docker Desktop ou o docker instalado através do terminal caso for linux)
- 

## Passo a Passo

###  1. Clone o repositório:

git clone https://github.com/JoanMateus/Automacao-Backup-Banco-de-dados-

### 2. Construa as imagens dos container e prepare o ambiente:

Em cada pasta Docker (ex.: docker_worker) execute o seguinte comando

docker build -it container .

Após o "-it" substitua o "container" pelo nome do container referente ao diretório.
Se o diretório se chama Docker_worker, então o container se chamará worker, importante que seja escrito em minúsculo todos os caracteres.

Crie também um volume chamado Samba, que será utilizado para compartilhar uma pasta entre todos os containers, aonde todos vão ter as mesmas coisas dentro dessa mesma pasta. Para isso, utilize o comando:

docker volume create Samba

Ou apenas criando diretamente na aplicação Docker Desktop caso esteja utilizando-a.

### 3. Rodas as imagens dos containers:

Para rodar todas as imagens do container docker pode-se usar o comando " docker run --name nome-do-container -it imagem-do-container "
Porém o arquivo docker-compose.yml possui e tem todas as informações necessárias para poder rodar todas as imagens juntas simultaneamente basta apenas usar o seguinte comando:

docker compose up -d

O parâmetro "-d" tem apenas o objetivo de rodar todo o processo em segundo plano. Após isso, todos os containers serão iniciados e estarão rodando.

### 4. Acesse a aplicação através do seu navegador:

Digite na barra do navegador a seguinte url:

http://localhost:8080

Nessa pagina Web, haverá onde acontecerá tudo. Da parte de escolher o servidor de banco de dados, qual tipo de banco de dados será escolhido para backup e quando o backup será utilizado.