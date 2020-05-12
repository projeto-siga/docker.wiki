
# Instalando Docker no Windows

**Data da Criação/Alteração deste Documento:**  12/05/2020

O objetivo deste documento é servir como uma base para quem quiser utilizar o DOCKER no Windows utilizando o WSL2.

O WSL versão 2 está previsto para lançamento na versão do Windows 10 2004, caso ainda não esteja disponibilizado será necessário deixar o Windows como Insider, ou seja, é uma disponibilização da Microsoft para que desenvolvedores possam receber atualizações antes do lançamento.

A versão WSL 2 está mais rápida e tem algumas facilidades como acesso via localhost, sem a necessidade de encontrar o endereço IP da máquina virtual, testes foram efetuados com uma máquina Intel Core i7 4500, 8Gb de memória e disco SSD e os resultados são bons sem engasgos no sistema.

# Instalando o WSL2

Com o seu Windows e com direito de Administrador, caso a versão 2004 já esteja disponibilizada, verifique se está instalada, caso não esteja, entre em Atualizações e faça todas as atualizações até estar na versão 2004.

Caso ainda não esteja disponível, você deve se cadastrar no [Windows Insider](https://insider.windows.com/).
-   Ao entrar no programa é necessário escolher qual será o anel, neste caso escolha o lento que normalmente é a versão mais estável;
-   Se solicitar que reinicie a máquina, faça-o;
-   Faça as atualizações do Windows, reinicie a máquina quando pedir;
-   É provável que demore um pouco até acabar as atualizações.

Verifique se está na versão 2004, e abra um powershell, com direito de administrador
Para habilitar o WSL execute:
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
Habilite a máquina virtual, ainda no powershell
```
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```
Agora vamos instalar um sistema operacional, escolhi o Ubuntu 18.04, para isso vá no Windows Store, e procure por Ubuntu
Clique no Ubuntu 18.08 e em seguida clique no botão instalar/download

Após terminar de baixar, caso não inicie, procure o Ubuntu no seu Windows e execute, como é a primeira vez que está sendo executado, a máquina rodará alguns setups iniciais, e irá pedir o usuário e senha.

Neste momento a sua máquina já estará com o WSL 1 funcionando, mas vamos atualizar para a versão 2.

Baixe a atualização do WSL 2 [aqui](https://docs.microsoft.com/pt-br/windows/wsl/wsl2-kernel). E execute como administrador para o download.

Vá no powershell novamente ( com direito de administrador), vamos mudar para WSL 2 por padrão
```
wsl --set-default-version 2
```
Agora vamos atualizar a máquina instalada, ainda no powershell:
```
wsl --set-version Ubuntu-18.04 2
```
Agora você já possui o WSL 2 instalado na sua máquina Windows, vamos ao Ubuntu para finalizar a instalação do DOCKER e DOCKER-COMPOSE

As vezes vem a pergunta onde está, se você acabou de instalar ao clicar no símbolo do windows irá aparecer o símbolo do Ubuntu, então basta clicar nele, caso não encontre na pesquisa digite ubuntu e irá aparecer, agora basta clicar, se você utilizar muito, fixe na barra de tarefas no menu ou na área de trabalho para facilitar.

Ao clicar no Ubuntu irá abrir uma janela, similar a janela DOS, neste momento a sua máquina "virtual" já está ativa.

Agora vamos atualizar e iniciar a instalação do DOCKER e DOCKER COMPOSE, seguindo as seguintes etapas:
(*) Tudo é executado com sudo, e a primeira vez irá pedir a senha do usuário
(**) Execute como está abaixo, não tente executar tudo de uma vez faça passo a passo.

Atualizar repositórios:
```
sudo apt update
```
Instalar pacotes comuns para a instalação do docker:
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
Instalar pacote build-essentials:
```
sudo apt install build-essential
```
Baixar a chave do apt do DOCKER:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add
```
Instalar o repositório do DOCKER:
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```
Atualizar repositórios:
```
sudo apt update
```
Instalar o DOCKER:
```
sudo apt install docker-ce
```
Inicie DOCKER:
```
sudo service docker start
```
Testar o serviço do DOCKER:
```
sudo docker run hello-world
```
Se funcionou irá parecer um texto razoavelmente grande.

Neste momento o DOCKER está instalado, aogra os passos da instalação do COMPOSE:
Baixar o pacote do DOCKER-COMPOSE:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
Atribuir direito de execução do docker-compose:
```
sudo chmod +x /usr/local/bin/docker-compose
```
Para ver se está instalado:
```
docker-compose --version
```
O resultado será algo assim: docker-compose version 1.24.0, build 0aa59064

Pronto agora é possível executar o DOCKER no Windows, para continuar a instalação do SIGADOC, continue a partir [deste link](https://github.com/projeto-siga/docker/wiki/Utilizar-o-SIGADOC-com-MySQL-para-fazer-uma-POC#utilizando-o-docker-compose).

Uma das facilidades do WSL 2 é que para acessar a máquina é só usar o localhost, ou seja, após o SIGADOC instalado e ativo vá no navegador e digite: http://localhost/ e o sistema estará pronto para testes.