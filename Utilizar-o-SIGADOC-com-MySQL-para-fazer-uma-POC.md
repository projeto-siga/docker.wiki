# Fazendo uma POC com o Sigadoc MySQL!

**Data da Criação deste Documento:** 31/03/2020
**branch:** nato_jflow

O objetivo deste documento é servir como um passo a passo para todos que quiserem ver como funciona e não precisar ter o trabalho de ficar buscando em outras fontes como fazer.

# Criando um ambiente operacional

## Instalando o Sistema Operacional 

Baixe o CentOS 7 64 bits, você poderá baixar está versão [7.7.1908](http://ftp.unicamp.br/pub/centos/7.7.1908/isos/x86_64/).
Após baixar a imagem, comece a instalar:

- Utilize a instalação mínima;
- Atribua o nome da máquina;
- Atribua o endereço IP;
- Crie um usuário, não é o root.

**Após a instalação inicial, a máquina será reiniciada, caso não aconteça reinicie**
Agora, para finalizar instalação, deve-se seguir os seguintes passos:
(*) Lembre-se de estar com o usuário root logado
- Atualizar o sistema operacional, execute:
```
yum update; yum upgrade
``` 
- Configurar arquivo sudoers, para evitar acessos diretamente com o root
Editar o arquivo de permissão dos usuários que tem acesso ao sudo:
```
vi /etc/sudoers
```
 Vá até a 92, ou próximo a está linha e inclua o usuário criado, como no exemplo:
```
usuario ALL=(ALL)       ALL
```
Salve o arquivo.
- Agora vamos remover o acesso root do SSH
Edite o arquivo /etc/ssh/sshd_config
```
vi /etc/ssh/sshd_config
```
Procure o texto PermitRootLogin, caso esteja: #PermitRootLogin yes, você deve retirar o caracter # e substituir o texto yes por no e ficará assim
```
PermitRootLogin no
```
Salve o arquivo.
Execute o comando:
```
passwd root -l
```
Isto irá impedir e utilizar o root diretamente.

- Remover o iptables (FIREWALL)
Execute o comando:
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
Desabilitar o SELINUX
Edite o arquivo /etc/selinux/config
```
sudo vi /etc/selinux/config
```
Altere o parâmetro SELINUX para:
```
SELINUX=disabled
```
Reinicie o servidor novamente.
Após a máquina subir, entre novamente e execute os comandos:
```
sudo semanage fcontext -a -t svirt_sandbox_file_t "/sigadoc/siga_conf(/.*)?"
```
Em seguida:
```
sudo restorecon -R -v /sigadoc/siga_conf
```
## Carregar Arquivo de Inicialização do SIGADOC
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
Caso seja a primeira vez, o processo irá demorar pois todos os containers DOCKER serão baixados para a máquina e como depende da internet isto irá demorar algum tempo.
E mesmo que já tenha baixado tudo o start do JBOSS demora mais uns 3 minutos até tudo ficar operacional. 
Agora basta acessar do navegador e irá funcionar, caso a sua máquina esteja configurada na rede é só digitar o endereço IP seguindo de /siga que irá aparecer a tela inicial do SIGADOC.
```
http://[endereço IP]/siga
```
Lembre-se que o usuário é **ZZ99999** e a senha é **Password1**.

## Customizando o SIGADOC
Primeiramente baixe o arquivo standalone.xml no diretório /sigadoc/siga_conf
```
cd /sigadoc/siga_conf
sudo curl -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/jboss/standalone.xml
```

### Configurar o sistema de Correio Eletrônico próprio
No arquivo standalone.xml edite os campos abaixo:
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

- Retirado o texto "--link email.server:email.server", que é a referência do container do email catcher;
- Incluído a referência do arquivo standalone.xml que está na sua máquina.

Além desta alteração, é necessário mas não obrigatório que a execução do docker mailcatcher pare de executar, para isso comente a linha:
```
#docker run -d --name email.server -h email.server -p 49163:1080 -p 49164:25 schickling/mailcatcher
```
Comentar a linha, significa incluir um # no início da linha.

###Configurar Banco de Dados próprio
Para está configuração são necessários mais alguns detalhes para fazer a migração, que são:

- Copiar o arquivo standalone.xml
- Copiar os arquivos de DDL do flyway
- Alterar o arquivo siga-mysql-start.sh

No arquivo standalone.xml todas as referências mysql.server, como abaixo:
```
        jdbc:mysql://mysql.server
```
E altere o mysql.server pelo nome do seu servidor
Mais abaixo no arquivo de cada uma das linhas, você encontrará o usuário e senha do banco de dados, que você irá alterar para o usado em seu banco de dados
```
<user-name>root</user-name>
<password>siga</password>
```

Após alterar todas as referências, agora deverá baixar os arquivos de configuração do flyway:
Baixe o arquivo flyway.corporativo.properties
```
cd /sigadoc/siga_conf
sudo culr -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/flyway/flyway.corporativo.properties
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

- mysql.server - nome do servidor/IP do seu MySQL
- password - senha do usuário root (do MySQL)

Baixe o arquivo flyway.siga.properties
```
cd /sigadoc/siga_conf
sudo culr -O https://raw.githubusercontent.com/projeto-siga/docker/mysql/src/main/resources/ctxs/jboss72.mysql/conf/flyway/flyway.siga.properties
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

- mysql.server - nome do servidor/IP do seu MySQL
- password - senha do usuário root (do MySQL)

Para que o arquivo standalone.xml que você alterou passe a funcionar são necessários algumas alterações no arquivo siga-mysql-start.sh, conforme segue:
```
docker run -d --name app.server -h app.server -m=2g --dns=seu.dns --dns-search=seu.dominio --link email.server:email.server --link db.server:db.server --link bluc.server:bluc.server --link viz.server:viz.server -e init_db=on -e flyway_run=auto -p 50000:8080 -p 9990:9990 -v /sigadoc/mysql/flyway.siga.properties:/siga/flyway-3.0/conf/flyway.siga.properties -v /sigadoc/mysql/flyway.corporativo.properties:/siga/flyway-3.0/conf/flyway.corporativo.properties -v /sigadoc/siga_conf/standalone.xml:/home/jboss/jboss-eap-7.2/standalone/configuration/standalone.xml -t -i --rm siga/app.server
```
## Comandos no DOCKER
Alguns comandos uteis para usar o DOCKER

- docker ps -a - lista os containers que estão na máquina
- docker stop **nome do container** - para um container
- docker rm **nome do container** - remove o container
- docker start **nome do container** - sobe um container

## Customizações
### Alterar o nome do orgão
Para isso no arquivo standalone.xml deve-se alterar:
```
<property name="siga.cabecalho.titulo" value="Justiça Federal"/>
```
Altere o texto **Justiça Federal** pelo nome que desejar
### Incluir brasão e cabeçalho
Vá em SIGA > Ferramentas > Cadastro de Modelos
Em edição de Modelo: Geral, insira o texto:
```
	[#assign _pathBrasao = "" /]
	[#assign _tituloGeral = "" /]
	[#assign _subtituloGeral = "" /]
```
O caminho do brasão pode ser uma URL pois ainda é uma POC.
Em tituloGeral coloque o nome
Em subtituloGeral este campo pode ficar em branco.

(*) É possível ao invés de modelo geral colocar no orgão que você criou.

### Criando uma massa de dados
Para evitar duplicar textos usarei sempre as referências dos WIKI já criados.

### Criando o Orgão
Para criar um novo Orgão basta seguir os passos deste [link](https://github.com/projeto-siga/siga/wiki/ImportacaoXML#criando-o-seu-%C3%B3rg%C3%A3o-no-banco-de-dados).

Neste link basicamente será a inserção de um registro na tabela cp_orgao_usuario. Para acessar o banco de dados do docker basta digitar:
```
mysql -u root -h 127.0.0.1 -p corporativo
``` 
Digite a senha, que por padrão é siga e faça a inserção.
### Criando e mantendo pessoas, lotação, cargo e função
Para isto basta seguir este [link](https://github.com/projeto-siga/siga/wiki/ImportacaoXML#utilizando-o-webservice-de-importa%C3%A7%C3%A3o), para criar o arquivo XML e executar o comando para sincronizar a base.

Lembre-se que é possível executar quantas vezes quiser pois os dados são analisados e alterados conforme as suas atualizações.