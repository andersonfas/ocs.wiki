# AJUSTE O ENCODE DO SISTEMA OPERACIONAL PARA: pt_BR.UTF-8 UTF-8
> `dpkg-reconfigure locales`

# AJUSTE O TIMEZONE
> `dpkg-reconfigure tzdata`

# ATUALIZE OS PACOTES E A DISTRIBUICAO
> `apt-get update && apt-get upgrade && apt-get dist-upgrade`

# INSTALE OS PROGRAMAS NECESSARIOS
> `apt install -y wish build-essential mlocate nano unzip net-tools bsdtar bzip2 curl apache2 mariadb-server openjdk-8-jdk libapache2-mod-php7.0 libmariadbd-dev libmariadbd18 php-soap php7.0 php7.0-apcu php7.0-cli php7.0-common php7.0-curl php7.0-gd php7.0-imap php7.0-ldap php7.0-mysql php7.0-snmp php7.0-xmlrpc php7.0-xml php7.0-mbstring php7.0-bcmath php-zip libapache-dbi-perl libnet-ip-perl libsoap-lite-perl libapache2-mod-perl2 libxml-simple-perl libcompress-zlib-perl libdbi-perl libdbd-mysql-perl libarchive-zip-perl libmojolicious-perl libplack-perl`

# INSTALE MANUALMENTE O MODULO CPAN QUE NAO ESTA NOS REPOSITORIOS DO DEBIAN
> `perl -e shell -MCPAN`

> `install CPAN`

> `reload CPAN`

> `install XML::Entities`

> `exit`

# BAIXANDO E INSTALANDO O OSCINVENTORY
> `cd /opt && wget https://github.com/OCSInventory-NG/OCSInventory-ocsreports/releases/download/2.4/OCSNG_UNIX_SERVER_2.4.tar.gz`

> `tar -zxvf OCSNG_UNIX_SERVER_2.4.tar.gz`

> `cd OCSNG_UNIX_SERVER_2.4`

> `chmod 777 setup.sh`

> `./setup`

_**digite ENTER em todas as opcoes**_

# CRIANDO BANCO DE DADOS E USUARIO
> `mysql -u root -p`

**ENTER**

> `CREATE USER ocs IDENTIFIED BY 'SUA_SENHA';`

> `CREATE DATABASE ocsweb CHARACTER SET UTF8;`

> `GRANT ALL PRIVILEGES ON *.* TO ocs@localhost IDENTIFIED BY 'SUA_SENHA' WITH GRANT OPTION;`

> `quit`

# CASO PRECISE ALTERAR A SENHA DE UM USUARIO DO BANCO

> `UPDATE mysql. user SET password = PASSWORD ( 'SUA_SENHA' ) WHERE user = 'ocs' ; FLUSH PRIVILEGES ;`


# AJUSTE DE SENHA DE BANCO NOS ARQUIVOS DE CONFIGURACAO:
**nano /usr/share/ocsinventory-reports/ocsreports/dbconfig.inc.php**

> `alterar senha na linha ("PSWD_BASE","SUA_SENHA");` 

**nano /etc/apache2/conf-available/z-ocsinventory-server.conf**

> `Alterar senha na linha: PerlSetVar OCS_DB_PWD SUA_SENHA`

# AJUSTES DO APACHE
> `chown www-data:www-data -R /var/lib/ocsinventory-reports`

> `chmod 775 -R /var/lib/ocsinventory-reports`

> `mv /etc/apache2/conf-available/ocsinventory-reports.conf /etc/apache2/sites-enabled/`

> `mv /etc/apache2/conf-available/z-ocsinventory-server.conf /etc/apache2/sites-enabled/`

**nano /etc/apache2/sites-enabled/000-default.conf**

Encontre a linha DocumentRoot "/var/www/html" e adicione em baixo:
* Alias /ocsreports /usr/share/ocsinventory-reports/ocsreports/

**nano /etc/php/7.0/apache2/php.ini**
* max_execution_time = 300

* max_input_time = 300

* memory_limit = 1024M

* post_max_size = 300M

* upload_max_filesize = 300M

# AJUSTES DE VARIAVEIS DO OCSINVENTORY
**nano /etc/apache2/sites-enabled/ocsinventory-reports.conf**
* php_value post_max_size 300m
* php_value upload_max_filesize 300m

# REINICIE OS SERVICOS
> `systemctl restart mariadb && systemctl restart apache2`

# ACESSE O ENDERECO DO SERVIDOR E INSTALE
http://SEUIP/ocsreports

# APOS A INSTALACAO RENOMEIE OU REMOVA ARQUIVO DE INSTALACAO
> `mv /usr/share/ocsinventory-reports/ocsreports/install.php /usr/share/ocsinventory-reports/ocsreports/install.php.bkp`

***
