# Fazendo o deploy da aplicação

Para o deploy da aplicação, atente-se que foi usado o sistema Ubuntu Server 20.04, caso for usar outro sistema, talvez seja necessário adaptar comandos. É suposto que seu servidor esteja com conexão com a internet já configurada e um ip fixo para que não seja necessário configurar o DHCP para buscar a máquina.

## Dependências a instalar no server:

* PHP >= 8.0
* BCMath PHP Extension
* Ctype PHP Extension
* cURL PHP Extension
* DOM PHP Extension
* Fileinfo PHP Extension
* JSON PHP Extension
* Mbstring PHP Extension
* OpenSSL PHP Extension
* PCRE PHP Extension
* PDO PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* ZIP PHP Extension

## Instalando pacotes extras necessários
Há alguns pacotes extras que devem ser instalados para que o projeto funcione corretamente. Instale os pacotes abaixo:
* libgdm-dev
* libasound2

Para instalar os pacotes, utilize o comando `sudo apt install <pacote>`

## Instalando o Banco MySQL:

Use o comando `sudo apt install mysql-server

Acesse o banco com o comando `sudo mysql -uroot`

Execute então as queries abaixo para criar um usuário para a aplicação e o banco de dados:

```
CREATE DATABASE IF NOT EXISTS gerenciamento_estagio;
CREATE USER IF NOT EXISTS gerenciamento_estagio@localhost identified by '<senha>';
GRANT ALL PRIVILEGES ON gerenciamento_estagio.* TO gerenciamento_estagio@localhost;
FLUSH PRIVILEGES;
```

## Clonando o projeto para o servidor e limitando o acesso dos usuários.
Crie o diretório '/var/www/laravel' com o comando `sudo mkdir /var/www/laravel` e acesse a pasta com `cd /var/www/laravel`.

Então use o git para clonar o projeto para dentro dessa pasta usando `git clone <caminho do projeto git>`.

Copie o arquivo .env.example para um arquivo chamado .env, e altere seus dados para os dados abaixo.

```
APP_NAME='Gerenciamento de estágios'
APP_ENV=production
APP_KEY=base64:ws9YCkWSe8SkKMsR+xsb15Yzpiehu56lQFwYbMYzBXU=
APP_DEBUG=false
APP_URL=<ip ou domínio da máquina>

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gerenciamento_estagio
DB_USERNAME=gerenciamento_estagio
DB_PASSWORD=<senha do usuário criado antes>

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT=<domínio da máquina>/callback

```

Lembre-se que os três últimos itens devem ser configurados conforme seu painel google cloud e suas informações de cliente OAuth 2.0.

Instale o composer e o nodejs no servidor com o comando:

`sudo apt install composer nodejs`

Na pasta do projeto execute:

`sudo composer install && sudo npm install`

Em seguida, para gerar os arquivos css do site execute `npm run build`.

Por fim, vamos dar acesso ao usuário de web server para essa pasta usando o comando:

`sudo chown -R www-data /var/www/laravel/gerenciamento-estagios` 

## Instalando o Nginx:

Para instalar o nginx, rode o comando `sudo apt update && sudo apt install nginx`.

O serviço do Nginx deve iniciar logo após a instalação. É possível verificar seu estado usando o comando `systemctl status nginx`.

Caso não esteja rodando, você deve ligá-lo com o comando `sudo systemctl start nginx`.

## Configurando o Nginx:

Para configurar o Nginx, você pode usar o template de arquivo disponibilizado na documentação do laravel, segue modelo abaixo:

```
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /var/www/laravel/gerenciamento-estagios/public;
 
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
 
    index index.php;
 
    charset utf-8;
 
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
 
    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }
 
    error_page 404 /index.php;
 
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
 
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

**Lembre-se!!! Altere a linha 'fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;' para a versão do php que está instalado no servidor.**

Agora sua aplicação deve estar sendo servida no domínio da máquina ou em `<ip da máquina>:80`.