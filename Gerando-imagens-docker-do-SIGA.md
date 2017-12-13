# Passo 1: Preparando arquivos .tar para imagens

## Usando o maven (o processo manual é mais rápido se você já possui o repositório do projeto-siga na sua máquina)
1. Clone o repositório
  * git clone https://github.com/projeto-siga/docker.git
2. Execute o maven
  * mvn scm:checkout 
  * mvn clean package -P build-siga -Dmaven.test.skip -Dsiga.versao=5.0.1.10

## Sem usar o maven (manualmente)
A. Preparando os repositórios

1. Faça clone do projeto-siga/siga
  * git clone https://github.com/projeto-siga/siga.git
2.	Clone do projeto-siga/docker
  * git clone https://github.com/projeto-siga/docker.git
3. (verificar se ainda é necessário)	Copie a pasta apps e libs do arquivo abaixo para o diretório src\main\resources\ctxs\jboss do projeto-siga/docker
  * Os arquivos estão em https://drive.google.com/folderview?id=0B_WTuFAmL6ZEVFNZaFIwajh5djg&usp=sharing


B. Criando os arquivos de imagem

1. Faça checkout na versão desejada (no repositório siga)
  * Exemplo: git checkout 3.15.0.17
2. Faça o build do projeto-siga/siga
  * mvn clean install -Dsiga.versao=numero_da_versao
3. Copie os arquivos target/*.war gerados no passo anterior e copie-os para a pasta deploy do projeto-siga/docker
  * docker\src\main\resources\ctxs\jboss\deploy
4.	Faça o build do projeto-siga/docker
  * mvn clean package
5. O resultado é a presença dos arquivos .tar na pasta target
  * apache.tar (arquivo para montar o apache web server)
  * jboss.tar (arquivo para montar o jboss aplication server)
  * bluc.tar (arquivo para montar o blue crystal server)

# Passo 2: Criando as imagens
1. Copie os arquivos .tar para o servidor que tem o docker rodando
2. Gere a imagem do siga (a partir do terminal do servidor que tem o docker em execução)
  * docker build --rm=true -t siga/app.server:3.15.0.17  - < jboss.tar
3. Gere a imagem do apache
  * docker build --rm=true -t siga/web.server:3.15.0.17 - < apache.tar
4. Gere a imagem do bluc
  * docker build --rm=true -t siga/bluc.server:3.15.0.17 - < bluc.tar

Obs.: Se ao executar o comando `docker build` descrito acima,  ocorrer o erro "_unable to prepare context: unable to extract stdin to temporary context directory: lchown /tmp/docker-build-context-597406853/apps: operation not permitted_", execute-o com o privilégio de super usuário, fazendo `sudo docker build --rm=true -t siga/bluc.server - < bluc.tar`, por exemplo.


# Passo 3: Enviando as imagens para o repositório da internet
1. Faça o push da imagem para o repositório do docker (a partir do terminal do servidor que tem o docker em execução)
  * docker push siga/app.server:3.15.0.17
2. Atualize a tag latest
  * docker images
  * localize o id da imagem (ex: e8fdaf286453)
  * docker tag e8fdaf286453 siga/app.server:latest
3. Faça o push da imagem latest também
 * docker push siga/app.server:latest
4. Repita o push para os outros servidores