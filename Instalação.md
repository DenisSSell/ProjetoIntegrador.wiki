# Guia de Instalação

## Requisitos

- Docker 4.32 ou superior: Pode ser o Docker Desktop ou o Docker instalado via terminal (para usuários Linux).

## Passo a Passo

### 1. Clone o repositório:

`git clone https://github.com/JoanMateus/Automacao-Backup-Banco-de-dados-`

### 2. Construa as imagens dos containers e prepare o ambiente:

Navegue até cada diretório do Docker (por exemplo, docker_worker) e execute o seguinte comando:

`docker build -t nome_do_container .`

Substitua nome_do_container pelo nome do container correspondente ao diretório. Por exemplo, se o diretório for docker_worker, o nome do container deve ser worker. Certifique-se de que todos os caracteres estejam em minúsculas.

Além disso, crie um volume chamado Samba, que será utilizado para compartilhar uma pasta entre todos os containers, garantindo que todos tenham acesso ao mesmo conteúdo. Para isso, execute o comando:

`docker volume create Samba`

Alternativamente, você pode criar o volume diretamente na interface do Docker Desktop, se estiver utilizando essa ferramenta.

### 3. Execute as imagens dos containers:

Para executar as imagens do Docker individualmente, use o seguinte comando:

`docker run --name nome_do_container -it nome_da_imagem`

No entanto, o arquivo docker-compose.yml já contém todas as informações necessárias para executar todas as imagens simultaneamente. Basta usar o comando:

`docker compose up -d`

O parâmetro -d executa todo o processo em segundo plano. Após isso, todos os containers serão iniciados e estarão em execução.

### 4. Acesse a aplicação através do navegador:

Digite a seguinte URL na barra de endereços do seu navegador:

`http://localhost:8080`

## Uso

O uso do programa é simples, após acessar a URL referente a interface gráfica do projeto, será bem intuitivo o que se deve fazer. Na interface gráfica haverá a opção de escolher o host ao qual está o servidor de Banco, em seguida qual tipo de banco e qual banco será feito o backup, após isso haverá a opção de qual dia da semana será feito os backups e de que horas.

![Web](https://github.com/user-attachments/assets/da6a3e57-6a54-474d-8c65-4f730d269c85)

Essas informações serão enviadas para o container o worker, que irá tratar as informações e quando for o dia e a hora de fazer o backup, ele fará tudo automaticamente.
