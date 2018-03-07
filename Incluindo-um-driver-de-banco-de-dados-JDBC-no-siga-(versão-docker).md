Para incluir um driver de banco de dados JDBC siga os seguintes passos:

1. Inclua o arquivo de driver e o arquivo module.xml no diretório de módulos do jboss
2. Inclua o driver no standalone.xml
3. Inclua o datasource no standalone.xml

Exemplo de comando para iniciar o app.server com mysql

docker run -d --name app.server -h app.server -m=2g --link db.server:db.server --link email.server:email.server --link bluc.server:bluc.server -e init_db=on -e flyway_run=auto -p 50000:8080 -p 9990:9990 -v /home/usuario/jboss/com/mysql/main/module.xml:/opt/jboss/modules/com/mysql/main/module.xml:Z -v /home/usuario/jboss/com/mysql/main/mysql-connector-java-5.1.42-bin.jar:/opt/jboss/modules/com/mysql/main/mysql-connector-java-5.1.42-bin.jar:Z -v /home/usuario/standalone.xml:/opt/jboss/sigadoc/configuration/standalone.xml:Z siga/app.server

