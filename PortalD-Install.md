# Instalação com **Docker**

Iniciamos configurando o arquivo variáveis de ambiente, para isso copie o arquivo 
``.env.example`` para ``.env``, em seguida preencha com as informações
necessárias. **tanto no root do projeto quanto na pasta /portald/**

Deverá ser copiado os arquivos com variáveis de ambiente nos caminhos a partir do root do projeto:

* ``./.env``
* ``./portald/.env``
*``./portald/config/my.cnf``

```
cp .env.example .env && \
cp portald/.env.example portald/.env && \
cp portald/config/my.cnf.example portald/config/my.cnf
```

Você pode gera-los copiando os arquivos templates ``.env.example``.

Para criar os contêineres você pode executar o comando:
```
docker-compose build
# para executa-lo
docker-compose up # utilize o parâmetro -d caso queira executa-lo em background
```

Para criar um usuário super admin na primeira vez que subir a aplicação você deve executar o comando na máquina que está executando:
```
docker exec -it CONTAINER python3 manage.py createsuperuser
```
*CONTAINER* pode ser o ID ou nome do container 

## INFORMAÇÕES SOBRE CONTAINERS

* **ports**
  * 3306 (``MySQL``)
  * 8080:80 (``PortalD``)
  * 8100:8100 (``PortalD``)

* **volumes**
  * /var/lib/mysql (``MySQL``)
  * /var/www/portald/ (``PortalD``)

* **network**: us-east-1:bridge

# Instalação do projeto para desenvolvimento em LINUX/WINDOWS

Você deve ter previamente instalado o **Python3.8.5*** (versão utilizada no desenvolvimento) e um banco de dados MySQL (atualmente com SQLite).

> Se sua distribuição Linux for Ubuntu deverar instalar o pacote ``libmysqlclient-dev`` para que não dê erro na instalação do conector MySQL.

Após fazer o clone do projeto, instale as bibliotecas do python com o ``pip`` que o projeto depende: ``pip install -r ./portald/requirements.txt``

> **ATENÇÃO** se você estiver usando ``windows`` deve instalar o ``mysqlclient``, faça download [nesse site](https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysqlclient)

```
[client]
host = 
database = 
user = 
password = 
default-character-set = utf8
```

Realize as migrações com os comandos:

```
python manage.py makemigrations
python manage.py migrate
```

> você deve está na pasta ``portald/``

E agora só subir o servidor com o comando ``python manage.py runserver``