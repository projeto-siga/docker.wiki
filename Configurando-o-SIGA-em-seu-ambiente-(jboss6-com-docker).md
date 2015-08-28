Caso necessite utilizar a imagens com arquivos de configurações otimizados para seu ambiente, tona-se necessário a criação de uma estrutura de diretório com permissão de acesso adequada. Para isso você deverá executar as seguintes tarefas:

 1.       Definir arquivos de configuração.
 2.       Definir permissões.
 3.       Configurar o SELinux.
 
## 1. Definir arquivos de configuração

O objetivo desta etapa é criar um diretório e colocar seus arquivos de configuração otimizados dentro dele.

1- Acesse o sistema operacional como root e crie, pro exemplo, um diretório chamado siga_conf.
```
mkdir siga_conf
```
2- Copie o arquivo para dentro do diretório criado.
```
cp arquivo.xxx /siga_conf
```
 
## 2. Definir permissões

O objetivo desta etapa é dar a permissão adequada em todo o diretório que foi criado na etapa anterior para um ID de usuário específico que foi criado dentro da imagem. Você deve usar **exatamente o número 52677**, conforme os exemplos abaixo!

a.  Defina o usuário e grupo 52677 (**use esse mesmo número**) como dono do diretório criado
```
chown -Rf 52677.52677 siga_conf
```
b. Defina as permissões no diretório criado
```
chmod -Rf 775 siga_conf
```

## 3. Configurar o SELinux

O objetivo desta etapa é desabilitar ou configurar o SELinux no diretório criado.
 
### Caso queira desabilitar o SElinux

a. Edite o arquivo 
```
vim /etc/selinux/config/
```

b. Altere o parâmetro SELINUX para disabled.
```
SELINUX=disabled
```

c. Salve o arquivo e execute um shutdown no servidor.
```
shutdown -r now
```

### Caso queira manter o SELinux habilitado.

a. Verificar o contexto do diretório

```
ls -Z | grep siga_conf

O resultado deve ser:
drwxrwxr-x. 52677 52677 unconfined_u:object_r:admin_home_t:s0 siga_conf
```

b. Alterar o contexto do diretório siga_conf.

```
semanage fcontext -a -t svirt_sandbox_file_t "/root/siga_conf(/.*)?"
``` 
c. Aplicar a configuração acima.

```
restorecon -R -v /root/siga_conf
```
d. Verificar a criação
```
ls -Z | grep siga_conf

O resultado deve ser:
drwxrwxr-x. 52677 52677 unconfined_u:object_r:svirt_sandbox_file_t:s0 siga_conf
```
 