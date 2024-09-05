# Visão geral da arquitetura

![Diagrama](https://github.com/user-attachments/assets/89581a97-e38c-485b-947e-cc19c997f739)

Na imagem acima temos a arquitetura do projeto, nela sendo utilizada 5 containers com funcionalidades diferentes

***

## Containers Banco de dados

Os containers `PostgreSQL` e `MySQL` tem como objetivo, no projeto, simular bancos de dados para demonstração do funcionamento do projeto. Em um ambiente de trabalho não haveria necessidade de tais bancos, já que a rede já teria os bancos de dados prontos e em funcionamento.

## Container Worker

O container worker tem como grande objetivo iniciar os backups agendados, aonde haverá um serviço rodando de hora em hora executando um `python` que confere se haverá backup naquela hora ou não. Se houver, o worker iniciará o processo de backup automaticamente para o banco escolhido na hora, seja ele `PostgreSQL` ou `Mysql`. Essas informações serão fornecidas pelo container Dashboard

## Container Dashboard

O grande objetivo do container Dashboard é mostrar e facilitar o gerenciamento do sistema mostrando armazenamento do Storage, desempenho do sistema como a CPU e a memoria utilizada e livre do sistema. Além disso, o container dashboard e também responsável pela `interface Web` do projeto, ao qual nela que terá as opções de qual servidor de dados, e quais bancos desse servidor, serão feitos os backups e quando serão feitos. Tendo opções de backup do `MySQL` e do `PostgreSQL`.

## Container Storage

Assim como os container de Banco de Dados, o container storage tem como objetivo simular um local de armazenamento da rede. Esse podendo ser um `Samba, Nuvem, Local`. No projeto se está utilizando do serviço `Samba` como demonstração de funcionamento.

***

# Fluxo de dados: Explicação sobre como os dados fluem através do sistema.

O começo do fluxo iniciará no `container Dashboard`, já que nele possui a `interface gráfica Web`. Sendo acessada pelo navegador, nela se escolhe qual servidor, bancos e qual tipo de banco (` MySQL ou PostgreSQL `), além da hora e data do backup.

Após isso, as informações serão enviadas para o container Worker, no qual irá tratar as informações fornecidas pelo sistema Web e fará backups dos bancos escolhidos na hora desejada informada pelo usuário. No container worker, possui um serviço chamado `cron`, nesse serviço se configura um agendamento de tarefas em intervalos de tempos desejado. Esse `cron` está configurado para rodar o programa python de hora em hora, no qual esse programa em `python` confere se há backups para serem feitos naquela hora e quais seriam, rodando em seguida os comandos para backup do banco desejado na hora ( `MySQL ou PostgreSQL` ). Uma funcionalidade a mais futura, seria subir vários workers em função do desempenho, quando 1 worker estiver tendo gargalos, outro worker subir para ajudar _compartilhando o processamento entre os containers_.

Após isso, o worker, através do programa `python`, irá mandar para o servidor de banco de dados o comando de backup. O dados dos backups serão enviados e armazenados no container Storage, onde sua função é apenas armazenar os dados do projeto simulando um armazenamento de uma rede. Esses dados de armazenamento dos bancos serão monitorados pelo container Dashboard.