Apache utilizando certificado SSL com o Let’s Encrypt
==================================

**Atualizado em:** 02/02/2022


Sistema operacional
-------------------

O sistema operacional utilizado para esse exemplo foi Ubuntu 20.04.3 LTS.

```
lsb_release -a
```

```
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.3 LTS
Release:        20.04
Codename:       focal

```

Instalação do Apache
--------------------
```
sudo apt install apache2
```

Criação virtualhost
--------------------
```
cd /etc/apache2/sites-available
sudo nano siga.conf
```

O conteúdo do siga.conf deve ser parecido com isso:

```
<VirtualHost *:80>

    ServerName siga.nomedominio.uf.gov.br

    ProxyPreserveHost On
    ProxyRequests     Off


    <Proxy *>
        Require all granted
    </Proxy>

    ProxyPass         / http://siga.nomedominio.uf.gov.br:8080/siga
    ProxyPass         /sigaex https://siga.nomedominio.uf.gov.br:8080/sigaex
    ProxyPass         /sigawf https://siga.nomedominio.uf.gov.br:8080/sigawf
    ProxyPass         /ckeditor https://siga.nomedominio.uf.gov.br:8080/ckeditor

    <Location /siga>
        ProxyPass        http://localhost:8080/siga connectiontimeout=5 timeout=300
        ProxyPassReverse http://localhost:8080/siga
    </Location>

    <Location /ckeditor>
        ProxyPass        http://localhost:8080/ckeditor connectiontimeout=5 timeout=300
        ProxyPassReverse http://localhost:8080/ckeditor
    </Location>

    <Location /sigaex>
        ProxyPass        http://localhost:8080/sigaex connectiontimeout=5 timeout=300
        ProxyPassReverse http://localhost:8080/sigaex
     </Location>

    ErrorLog /var/log/sgia_apache.error.log
    CustomLog /var/log/siga_apache.access.log combined

</VirtualHost>


```
Criação link simbólico
----------------------
```
sudo ln -s /etc/apache2/sites-available/siga.conf /etc/apache2/sites-enabled/
```

Ativar a configuração criada
----------------------------
```
sudo a2ensite siga
```

Ativar os módulos apache
-------------------------
```
a2enmod rewrite
a2enmod headers
a2enmod proxy
a2enmod proxy_http
```

Reiniciar o apache
------------------
```
sudo service apache2 restart
```




Certificados SSL
----------------
Instalação do pacote certbot e do pacote que faz a integração do certbot com o apache

```
sudo apt install certbot python3-certbot-apache
```

Verificar a versão instalada
----------------------------
certbot 0.40.0

```
certbot --version
```

Obter o certificado SSL
-----------------------
O script solicitará um endereço de email, se está de acordo com os serviços, se o seu endereço de email poderá ser usado e se deseja que o trafego http seja direcionado para https ou não.

```
sudo certbot --apache -d siga.nomedominio.uf.gov.br
```

Verificar se o serviço de renovação do certificado está ativo
-------------------------------------------------------------
A saída do comando deve ser algo parecido com isso
```
 certbot.timer - Run certbot twice daily
     Loaded: loaded (/lib/systemd/system/certbot.timer; enabled; vendor preset: enabled)
     Active: active (waiting) since Tue 2022-02-01 16:03:36 -03; 17h ago
    Trigger: Wed 2022-02-02 13:28:10 -03; 4h 10min left
   Triggers: ● certbot.service

fev 01 16:03:36 siga systemd[1]: Started Run certbot twice daily.
```
```
sudo systemctl status certbot.timer
```

Testar a renovação automática do certificado
--------------------------------------------
```
sudo certbot renew --dry-run
```