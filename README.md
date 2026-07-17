## Configuração da API

Verifique se o Docker está instalado em sua máquina

1. [Docker](https://www.docker.com/).
2. Crie o arquivo .env com o comando ```.env (cp .env.example .env)``` e adicione as configurações do banco de dados
3. Rode os comandos ```composer install```
4. Rode o comando ```php artisan key:generate```
5. Na pasta do projeto, rode o comando ```./vendor/bin/sail up```
6. Acesse o container onde está o projeto ```docker exec -it container-name sh``` e rode os comandos ```php artisan migrate``` e ```php artisan db:seed```
7. Dê permissão na pasta storage
8. Rode os comandos ```npm install``` e ```npm run dev``` (dentro do container)

