# Projeto siga (Docker)

## Informações sobre a imagem do banco de desenvolvimento (db.server)

### Executar com as portas 22, 1521 e 8080 abertas:  

docker run -d -p 49160:22 -p 49161:1521 -p 49162:8080 siga/db.server

### Configurações do banco de dados (db.server):

porta: 49161 

sid: xe 

usuário: system 

senha: oracle 

### Senha para SYS 
oracle 

### Conectar ao Oracle Application Express web management console:  

url: http://servidor:49162/apex 

workspace: INTERNAL 

usuário: ADMIN 

senha: oracle 

### Login através do SSH  

ssh root@servidor -p 49160 

senha: admin

### Conectar ao Console de Gerenciamento do jboss:  

url: http://servidor:9990

usuario: sigadoc

senha: sigadoc@123


### Diagramas

