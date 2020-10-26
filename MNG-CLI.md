```
usage: usage: mng [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  mng help
  mng <command> help
  mng <command> <subcommand> help
```

# Comandos

## configure

Configure as opções do MNG CLI. Ao chamar esse comando diretamente
será pedido para que informe as informações necessárias para que
a ferramenta funcione corretamente. Caso já tenha configurado os
valores anteriores serão usado como default. Ex: ``User Api [None]``
é exibido na primeira interação, se for preencido com *api* quando
o comando for invocado novamente irá aparecer ``User Api [api]``.

Nota: Todas as informações de configuração serão escritas no arquivo:
(``~/.aws/mng.ini``).

### Variáveis de configuração

As seguintes variáveis de configuração são compatíveis com o arquivo de configuração:

* **address_api** - Endereço IPv4 ou nome de domínio do servidor da API.
* **port_api** - Porta em que a API está utilizando.
* **user_api** - Usuário para acessar a API da página web.
* **passwd_api** - Senha do usuário para login na API.
* **base64auth** - string em base64 para basic authetication. Apenas leitura, será gerado
automaticamente ao preencher usuário e senha da API.

### Available Commands

  * list

  * set

To create a new configuration::

    $ mng configure
    IP API [None]: localhost
    Port API [None]: 8080
    Username API [None]: user_api
    Password API [None]: ********

To update just the region name::

    $ mng configure
    IP API [localhost]: 192.168.1.2
    Port API [8080]: 8080
    Username API [user_api]: api
    Passwd API [****]: ********

#### set

Defina um valor de configuração do arquivo de configuração.

O comando ``mng configure set`` pode ser usado para definir uma única configuração
valor no arquivo de configuração do MNG.

Para definir um único valor, forneça o nome da configuração seguido pelo
valor de configuração.

Se o arquivo de configuração não existir, um será criado automaticamente. Se o
valor de configuração já existe no arquivo de configuração, ele será atualizado com o
novo valor de configuração.

Dado um arquivo de configuração vazio, os seguintes comandos::

    $ mng configure set address_api 10.0.1.100
    $ aws configure set port_api 8080

irá produzir o seguinte arquivo de configuração ``~/.config/mng.ini``::

    [default]
    address_api = 10.0.1.100
    port_api = 8080

#### list

Liste os dados de configuração MNG CLI. Este comando mostrará os dados de configuração atuais. Para cada item de configuração, ele mostrará o valor, onde o valor de configuração foi recuperado e o nome da variável de configuração.

Para mostrar seus valores de configuração atuais::
```
  $ mng configure list
        Name                    Value             Type    Location
        ----                    -----             ----    --------
 address_api               10.0.0.100              str    ~/.config/mng.ini
    port_api                     8080              int    ~/.config/mng.ini
username_api                      api              str    ~/.config/mng.ini
password_api     ****************ABCD              str    ~/.config/mng.ini
  base64auth     ****************ABCD              str    ~/.config/mng.ini
```
