# Configurando e iniciando o ambiente de desenvolvimento (Windows)

As instruções de instalação aqui apresentadas estão usando como base sistemas operacionais Windows, caso você utilize outro sistema operacional, adapte as instruções para o seu sistema de escolha.

Não serão dadas instruções detalhadas de como instalar todas as ferramentas, apenas direcionamentos para instruções presentes nas respectivas documentações.

### Instalando php, composer e NodeJS localmente
Para instalar o php, o composer e o NodeJS, podemos usar duas formas:

1. Usando [chocolatey](https://chocolatey.org/install)
    - Instale o chocolatey
    - Instale o php e o composer usando o comando
    `choco install -y php composer nodejs`

2. Instalando manualmente
    - Acesse o site do [PHP](https://windows.php.net/download#php-8.0), baixe e o instale.
    - Acesse o site do [composer](https://getcomposer.org/download/), baixe e o instale.
    - Acesse o site do [NodeJS] (https://nodejs.org/pt-br/), baixe e o instale.

### Instalando o docker

1. Para instalar o docker, o Windows Subsystem for Linux deve estar instalado previamente. Instruções de instalação do WSL estão disponíveis [aqui](https://docs.microsoft.com/pt-br/windows/wsl/install).

2. Após instalar o WSL, instale o [docker](https://www.docker.com/get-started).

### Executando o ambiente

1. Crie uma cópia do arquivo '.env.example' com o nome '.env' na pasta raiz do projeto.

2. Na região de conexão com o banco de dados, coloque o código abaixo:
```
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=gerenciamento_estagio
DB_USERNAME=root
DB_PASSWORD=
```

3. Acesse o diretório de arquivos do projeto num terminal e execute o comando:
`docker-compose-up -d`

4. Caso o comando tenha sido bem sucedido, você deve ser capaz e encontrar uma saída como abaixo ao executar o comando `docker ps`:

![resultado-docker-ps](https://github.com/walttsm/gerenciamento-estagios/blob/main/readme-images/docker-ps-result.png).

5. Alternativamente, você pode checar a criação do contêiner no aplicativo docker desktop.

6. Abra o projeto no visual studio code ou outra IDE de sua preferência.

7. Abra um terminal, recomendo o terminal do vscode, pois já abre na pasta do projeto, onde você irá executar o comando para instalar as dependências do composer:

```
composer install
```

8. Esse projeto usa componentes com tailwind css, portanto, você deve rodar também os comandos:

```
npm install

npm run dev
```
**Obs.: Caso o comando não execute no docker, abra um novo terminal na pasta do projeto e execute os comandos num terminal local da sua máquina (você deve ter o nodeJS instalado).**

9. Para compilar os dados de css do Tailwind CSS, use o comando:

`npm run watch`

O projeto ficará sendo monitorado caso ocorram alterações e fará a recompilação do CSS.

10. Para abrir o servidor web integrado do laravel use o comando:

`php artisan serve`

11. Agora experimente acessar localhost:8000. A aplicação deve estar funcionando para você começar a desenvolver.

12. Quando for executar os comandos de criação de componentes do composer e do php artisan, use esse terminal do contêiner.

11. Ao finalizar seus trabalhos, feche todos os serviços rodando no terminal usando control + c. Caso for voltar a desenvolver basta abrir o projeto e rodar os comandos dos itens 3, 9 e 10 para ligar os serviços novamente.