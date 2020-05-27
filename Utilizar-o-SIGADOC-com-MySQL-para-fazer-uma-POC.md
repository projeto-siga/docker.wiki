# Fazendo uma POC com o Sigadoc MySQL!

**Data da Criação/Alteração deste Documento:**  27/05/2020 **branch:**  nato_jflow

O objetivo deste documento é servir como um passo a passo para todos que quiserem ver como funciona e não precisar ter o trabalho de ficar buscando em outras fontes como fazer, este WIKI é focado na infra estrutura para criar um ambiente operacional.

Tem um segundo WIKI que é focado na operação, isto é, foca em criar os modelos, tipos e configurar o sistema para teste para ver mais clique aqui

# Criando um ambiente operacional

## Instalando o Sistema Operacional

Baixe o CentOS 7 64 bits, você poderá baixar está versão  [7.7.1908](http://ftp.unicamp.br/pub/centos/7.7.1908/isos/x86_64/). Após baixar a imagem, comece a instalar:

-   Utilize a instalação mínima;
-   Atribua o nome da máquina;
-   Atribua o endereço IP;
-   Crie um usuário, não é o root.

**Após a instalação inicial, a máquina será reiniciada, caso não aconteça reinicie** 
Agora, para finalizar instalação, deve-se seguir os seguintes passos:
(*) Lembre-se de estar com o usuário root logado

-   Atualizar o sistema operacional, execute:

```
yum update; yum upgrade
```

-   Configurar arquivo sudoers, para evitar acessos diretamente com o root Editar o arquivo de permissão dos usuários que tem acesso ao sudo:

```
vi /etc/sudoers
```

Vá até a linha 92, ou próximo a está linha e inclua o usuário criado, como no exemplo:

```
usuario ALL=(ALL)       ALL
```

Salve o arquivo.

-   Agora vamos remover o acesso root do SSH Edite o arquivo /etc/ssh/sshd_config

```
vi /etc/ssh/sshd_config
```

Procure o texto PermitRootLogin, caso esteja: #PermitRootLogin yes, você deve retirar o caracter # e substituir o texto yes por no e ficará assim

```
PermitRootLogin no
```

Salve o arquivo. Execute o comando:

```
passwd root -l
```

Isto irá impedir e utilizar o root diretamente.

-   Remover o iptables (FIREWALL) Execute o comando:

```
systemctl disable firewalld
```

Caso prefira manter ativo o firewall, não esqueça de liberar as portas.

Antes de reiniciar a máquina abra um novo terminal SSH e faça um teste para ver se o usuário tem acesso utilizando o sudo. Após logar com o usuário digite:

```
sudo ls -la 
```

Digite a sua senha, se aparecer a lista de arquivo é que está funcionando.

Agora reinicie o servidor, digitando:

```
sudo reboot
```

Pronto agora já está com o sistema operacional pronto para uso.

## Instalando o DOCKER

Agora com o seu usuário instale o DOCKER:

```
sudo yum install docker -y
```

Caso queira sempre deixar o DOCKER ativo, digite:

```
systemctl enable docker
```

Reinicie a máquina e verifique se o serviço do DOCKER está ativo.

## Alguns ajustes antes de carregar o SIGADOC

Crie um diretório para armazenar os arquivos para o SIGADOC

```
sudo mkdir -p sigadoc/siga_conf
```

Este comando irá criar o diretório sigadoc e o conf dentro do sigadoc

Agora deve-se alterar o dono do diretório, como o seguinte comando:

```
sudo chown -Rf 52677.52677 /sigadoc/siga_conf
```

Altere agora os atributos do diretório:

```
chmod -Rf 755 /sigadoc/siga_conf
```

Desabilitar o SELINUX Edite o arquivo /etc/selinux/config

```
sudo vi /etc/selinux/config
```

Altere o parâmetro SELINUX para:

```
SELINUX=disabled
```

Reinicie o servidor novamente. Após a máquina subir, entre novamente e execute os comandos:

```
sudo semanage fcontext -a -t svirt_sandbox_file_t "/sigadoc/siga_conf(/.*)?"
```

Em seguida:

```
sudo restorecon -R -v /sigadoc/siga_conf
```

## Métodos de execução do docker

Para executar o docker existem 2 maneiras criadas:

1. Com o Docker Compose
2. Com um script para executar container a container

As 2 formas são operacionais, porém o docker compose é a forma mais atualizada, nos tópicos abaixo tem as 2 formas escolha a que achar melhor.

## Utilizando o Docker Compose
Caso prefira utilizar o docker-compose instale o docker compose na máquina:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

Certifique se a versão é o release atual em [Release docker compose](https://github.com/docker/compose/releases).

Atribua direito de execução do arquivo docker-compose, da seguinte forma:

```
sudo chmod +x /usr/local/bin/docker-compose
```

Para verificar se está funcionando, teste com o comando a seguir:
```
docker-compose --version
```

No diretório do sigadoc criado, baixe o docker-compose.yml
```
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/scripts/docker-compose.yml
```

Verifique o arquivo e configure o que for preciso para rodar.

## Utilizando o arquivo de Inicialização do SIGADOC

Baixe o arquivo de carga dos containers do DOCKER, para isso vá no diretório sigadoc

```
cd /sigadoc
```

Baixe o arquivo siga-mysql-start.sh

```
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/scripts/siga-mysql-start.sh
```

Após o arquivo baixar, atribua direito e execução para o arquivo.

```
sudo chmod +x siga-mysql-start.sh
```

Execute o arquivo:

```
sudo /sigadoc/siga-mysql-start.sh
```

Caso seja a primeira vez, o processo irá demorar pois todos os containers DOCKER serão baixados para a máquina e como depende da internet isto irá demorar algum tempo. E mesmo que já tenha baixado tudo o start do JBOSS demora mais uns 3 minutos até tudo ficar operacional. Agora basta acessar do navegador e irá funcionar, caso a sua máquina esteja configurada na rede é só digitar o endereço IP seguindo de /siga que irá aparecer a tela inicial do SIGADOC.

Se possível configure o DNS para ficar mais fácil o uso, imagine ficar passando o endereço IP para os usuários que irão fazer a POC.

```
http://[endereço IP]/siga
```

Lembre-se que o usuário é  **ZZ99999**  e a senha é  **Password1**.

Para aceesar o mysql do docker será necessário, instalar o client:
```
sudo yum install mysql-client
```
Para acessar o mysql, basta utilizar o comando:
```
mysql -u root -h 127.0.0.1 -p
```

## Customizando o SIGADOC

Primeiramente baixe o arquivo standalone.xml no diretório /sigadoc/siga_conf
```
cd /sigadoc/siga_conf
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/jboss/standalone.xml
```

### Configurar o sistema de Correio Eletrônico próprio

Caso queira utilizar o Mailcatcher na sua POC, basta acessar a url: http://[endereço IP/DNS]:49163 e você terá acesso ao sistema de email, esté não é um servidor de correio eletrônico ele apenas salva as mensagens para que possam ser lidas.

Para alterar o sistema de correio eletrônico. No arquivo standalone.xml edite os campos abaixo:

```
        <property name="servidor.smtp" value="seusmtp"/>
        <property name="servidor.smtp.porta" value="587"/>
        <property name="servidor.smtp.auth" value="true"/>
        <property name="servidor.smtp.auth.usuario" value="seu.email"/>
        <property name="servidor.smtp.auth.senha" value="senha.do.usuario"/>
        <property name="servidor.smtp.debug" value="false"/>
        <property name="servidor.smtp.usuario.remetente" value="Administrador do Siga&lt;seu.email>"/>
```

Para que o arquivo standalone.xml que você alterou passe a funcionar são necessários algumas alterações no arquivo siga-mysql-start.sh, conforme segue:

```
docker run -d --name app.server -h app.server -m=2g --dns=seu.dns --dns-search=seu.dominio --link db.server:db.server --link bluc.server:bluc.server --link viz.server:viz.server -e init_db=on -e flyway_run=auto -p 50000:8080 -p 9990:9990 -v /sigadoc/siga_conf/standalone.xml:/home/jboss/jboss-eap-7.2/standalone/configuration/standalone.xml -t -i --rm siga/app.server
```

As alterações que foram feitas são:

-   Retirado o texto "--link email.server:email.server", que é a referência do container do email catcher;
-   Incluído a referência do arquivo standalone.xml que está na sua máquina.

Além desta alteração, é necessário mas não obrigatório que a execução do docker mailcatcher pare de executar, para isso comente a linha:

```
#docker run -d --name email.server -h email.server -p 49163:1080 -p 49164:25 schickling/mailcatcher
```

Comentar a linha, significa incluir um # no início da linha.

### Configurar Banco de Dados próprio
Para está configuração são necessários mais alguns detalhes para fazer a migração, que são:

-   Copiar o arquivo standalone.xml
-   Copiar os arquivos de DDL do flyway
-   Alterar o arquivo siga-mysql-start.sh

No arquivo standalone.xml todas as referências mysql.server, como abaixo:

```
        jdbc:mysql://mysql.server
```

E altere o mysql.server pelo nome do seu servidor Mais abaixo no arquivo de cada uma das linhas, você encontrará o usuário e senha do banco de dados, que você irá alterar para o usado em seu banco de dados

```
<user-name>root</user-name>
<password>siga</password>
```

Após alterar todas as referências, agora deverá baixar os arquivos de configuração do flyway: Baixe o arquivo flyway.corporativo.properties

```
cd /sigadoc/siga_conf
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/flyway/flyway.corporativo.properties
```

Este arquivo contém os seguintes dados:

```
flyway.url=jdbc:mysql://mysql.server:3306/information_schema?useSSL=false&characterEncoding=UTF-8&useUnicode=true
flyway.user=root
flyway.password=siga
flyway.schemas=corporativo
flyway.sqlMigrationPrefix=CORPORATIVO_UTF8_V
flyway.placeholderPrefix=flyway${
```

Deve alterar:

-   mysql.server - nome do servidor/IP do seu MySQL
-   password - senha do usuário root (do MySQL)

Baixe o arquivo flyway.siga.properties

```
cd /sigadoc/siga_conf
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/flyway/flyway.siga.properties
```

Este arquivo contém os seguintes dados:

```
flyway.url=jdbc:mysql://mysql.server:3306/information_schema?useSSL=false&characterEncoding=UTF-8&useUnicode=true
flyway.user=root
flyway.password=siga
flyway.schemas=siga
flyway.sqlMigrationPrefix=SIGA_UTF8_V
flyway.placeholderPrefix=flyway${
```

Deve alterar:

-   mysql.server - nome do servidor/IP do seu MySQL
-   password - senha do usuário root (do MySQL)

Baixe o arquivo flyway.sigawf.properties

```
cd /sigadoc/siga_conf
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/flyway/flyway.sigawf.properties
```

Este arquivo contém os seguintes dados:

```
flyway.url=jdbc:mysql://mysql.server:3306/information_schema?useSSL=false&characterEncoding=UTF-8&useUnicode=true
flyway.user=root
flyway.password=siga
flyway.schemas=sigawf
flyway.sqlMigrationPrefix=SIGAWF_UTF8_V
flyway.placeholderPrefix=flyway${
```

Deve alterar:

-   mysql.server - nome do servidor/IP do seu MySQL
-   password - senha do usuário root (do MySQL)

Para que o arquivo standalone.xml que você alterou passe a funcionar são necessários algumas alterações no arquivo siga-mysql-start.sh, conforme segue:

```
docker run -d --name app.server -h app.server -m=2g --dns=seu.dns --dns-search=seu.dominio --link email.server:email.server --link db.server:db.server --link bluc.server:bluc.server --link viz.server:viz.server -e init_db=on -e db_server_name=nome_servidor_mysql -e db_server_check_user=nome_usuario_mysql -e db_server_check_pass=senha_do_usuario_mysql -e db_server_check_url=jdbc:mysql://nome_do_servidor_mysql:3306 -e flyway_run=auto -p 50000:8080 -p 9990:9990 -v /sigadoc/siga_conf/flyway.siga.properties:/siga/flyway-3.0/conf/flyway.siga.properties -v /sigadoc/siga_conf/flyway.sigawf.properties:/siga/flyway-3.0/conf/flyway.sigawf.properties -v /sigadoc/siga_conf/flyway.corporativo.properties:/siga/flyway-3.0/conf/flyway.corporativo.properties -v /sigadoc/siga_conf/standalone.xml:/home/jboss/jboss-eap-7.2/standalone/configuration/standalone.xml -t -i --rm siga/app.server
```

(*) Uma vez que já tenha executado a primeira vez altere o parâmetro init_db=on para init_db=off, se você mantiver on, toda vez que subir o container a base será removida.

## Comandos no DOCKER

Alguns comandos uteis para usar o DOCKER

-   docker ps -a - lista os containers que estão na máquina
-   docker stop  **nome do container**  - para um container
-   docker rm  **nome do container**  - remove o container
-   docker start  **nome do container**  - sobe um container

## Customizações

### Alterar o nome do orgão

Para isso no arquivo standalone.xml deve-se alterar:

```
<property name="siga.cabecalho.titulo" value="Justiça Federal"/>
```

Altere o texto  **Justiça Federal**  pelo nome que desejar

### Incluir brasão e cabeçalho

Vá em SIGA > Ferramentas > Cadastro de Modelos Em edição de Modelo: Geral, insira o texto:

```
	[#assign _pathBrasao = "" /]
	[#assign _tituloGeral = "" /]
	[#assign _subtituloGeral = "" /]
```

O caminho do brasão pode ser uma URL pois ainda é uma POC. Em tituloGeral coloque o nome Em subtituloGeral este campo pode ficar em branco.

Para alterar também nos relatórios, deve editar o arquivo standalone.xml, incluindo as seguintes variaveis:
```
<property name="siga.relat.titulo" value="<<Título de desejar>>"/>
<property name="siga.relat.subtitulo" value="<<Subtítulo de desejar>>"/>
<property name="siga.relat.brasao" value="http://localhost:8080/sigaex/imagens/brasao.png"/>
```

Caso queira utilizar uma imagem que já está no SIGADOC siga o exemplo acima quando estiver dentro do docker, caso esteja em outro lugar, coloque a referência.

(*) É possível ao invés de modelo geral colocar no orgão que você criou.

Caso ainda não tenha o logo do orgão na compilação do SIGADOC, é possível colocar o arquivo no diretório do container do apache.
Para isto basta seguir os seguintes passos:

- Copiar o arquivo para o diretório do servidor: /sigadoc/siga_conf
- Alterar o arquivo siga-mysql-start.sh na seguinte linha:
```
docker run -d --name web.server -h web.server -p 80:80 --link app.server:app.server siga/web.server
```
- Deverá acrescentar o volume com o nome do arquivo conforme abaixo:
```
-v /sigadoc/siga_conf/logo.png:/var/www/html/logo.png
```
(*) Neste exemplo uso como nome do arquivo logo.png

A linha para subir o docker web será:
```
docker run -d --name web.server -h web.server -p 80:80 -v /sigadoc/siga_conf/logo.png:/var/www/html/logo.png --link app.server:app.server siga/web.server
```
### URL para verificar autenticidade do documento
Ao criar um documento e assinar, na parte inferior do documento irá aparecer uma URL para que seja possível verificar a autenticidade do documento no sistema, quando assinado com senha. Para que a URL apareça corretamente, vá no arquivo standalone.xml e altere a linha:
```
<property name="siga.ex.enderecoAutenticidadeDocs" value="http://localhost:8080/sigaex/app/public/app/autenticar"/>
```
Altere o **localhost:8080** pelo endereço IP ou DNS do seu servidor.

### Algumas dicas
Como muitas vezes precisamos mexer apenas no arquivo standalone.xml, o que é preciso fazer para somente para e subir alguns containers.
No caso do SIGADOC é possível fazer isso:
```
docker stop app.server web.server
```
Este comando irá para os container de aplicação e o web
```
docker rm app.server web.server
```
Este comando irá remover os containers da "memória"

Feito isso execute novamente o arquivo siga-mysql-start.sh e irá subir novamente os container app.server e web.server sem perder os dados do mysql.

Para mais informações de customizações do sistema, tem este [WIKI](https://github.com/projeto-siga/docker/wiki/Customiza%C3%A7%C3%A3o-do-SIGADOC-para-a-POC-com-MySQL)