# Configurando e iniciando o ambiente de desenvolvimento (Linux)

As instruções de instalação aqui apresentadas estão usando como base sistemas operacionais Linux, em específico Arch Linux. Caso você utilize outro sistema operacional, adapte as instruções para o seu sistema de escolha.

Não serão dadas instruções detalhadas de como instalar todas as ferramentas, apenas direcionamentos para instruções presentes nas respectivas documentações.

### Instalando php, composer e NodeJS localmente

1. Caso ainda não tenha instalado, Instale o php e o composer usando o comando
    `sudo pacman -Sy php composer nodejs`

### Instalando o docker

1. Para instalar o docker, siga as instruções da [wiki do arch linux](https://wiki.archlinux.org/title/Docker).

2. Instale o comando [docker-compose](https://wiki.archlinux.org/title/Docker#Docker_Compose).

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

5. Abra o projeto no visual studio code ou outra IDE de sua preferência.

6. Abra um terminal, recomendo o terminal do vscode, pois já abre na pasta do projeto, onde você irá executar o comando para instalar as dependências do composer:

```
composer install
```

7. Esse projeto usa componentes com tailwind css, portanto, você deve rodar também os comandos:

```
npm install

npm run dev
```
**Obs.: Caso o comando não execute no docker, abra um novo terminal na pasta do projeto e execute os comandos num terminal local da sua máquina (você deve ter o nodeJS instalado).**

8. Para compilar os dados de css do Tailwind CSS, use o comando:

`npm run watch`

O projeto ficará sendo monitorado caso ocorram alterações e fará a recompilação do CSS.

9. Para abrir o servidor web integrado do laravel use o comando:

`php artisan serve`

10. Agora experimente acessar localhost:8000. A aplicação deve estar funcionando para você começar a desenvolver.

11. Quando for executar os comandos de criação de componentes do composer e do php artisan, use esse terminal do contêiner.

12. Ao finalizar seus trabalhos, feche todos os serviços rodando no terminal usando control + c. Caso for voltar a desenvolver basta abrir o projeto e rodar os comandos dos itens 3, 8 e 9 para ligar os serviços novamente.