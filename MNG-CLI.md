```
usage: mngcli.py [-h] [-j] [-d] COMMAND ...

MNG CLI é um utilitário linha de comando multiplataforma
escrito em python, utilizado para auxiliar a aplicação web *portald* para
trazer uma máxima flexibilidade.
instruções de instalação em: https://github.com/dbafurushima/portal-dashboard

positional arguments:
  COMMAND          O comando está relacionado a um item do sistema,
                        selecione um da listagem a baixo e em seguida
                        escolha uma operação.
    init           inicializar ferramenta, criando um arquivo de configuração com as informações necessárias.
    configure      reconfigurar, editar configurações da ferramenta.

    charts         operações relacionadas aos gráficos e dados do mesmo. [create, put, list]

    note           adicionar anotação.
    comment        adicionar comentário a anotação.

    env            operações relacionadas aos Ambientes (Envronment). [create, list]
    host           operações relacionadas aos hosts. [create, update, list]
    instance       operações relacionadas as Instâncias. [create, list]
    service        operações relacionadas aos Serviços. [create, list]

optional arguments:
  -h, --help       show this help message and exit
  -j, --show-json  exibir json do data_post da requisição para API.
  -d, --debug      enable debug messages.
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

## charts

Este comando é responsável por operações relacionadas aos gráficos para os clientes. Nele você pode criar um gráfico customizado para um cliente e atualiza-lo com dados diretamente pelo CLI ou automatizar a alimentação de dados com scripts.

### create

Cria um gráfico customizado para um cliente. Para maior praticidade foram definidos apenas dois parâmetros obrigatórios, mas com os parâmetros opcionais pode obter maior customização.

Obrigatórios:
* `-cid` `or` `--clientid-to-chart`
* `-chn` `or` `--chart-name`

Exemplo:

Cria um gráfico do tipo linha para o cliente com **ID** 1 que informará o uso da CPU por segundo.

```
mng charts create -cid 1 -chn "usage_cpu" -t "Usage CPU per/s" \
    --prefix "%" -fmt "Y-m-d H:M:S" --type-chart line --type-data number \
    --about "USAGE CPU" --columns 12
```

### put

Alimenta um gráfico com novos dados passado pelo *CLI*. Você deve se ater ao formato dos dados, sempre deverá está acompanhado de uma data no formato predefinido na criação do gráfico, exemplo, para alimentar o gráfico criado no exemplo a cima você pode usar o seguinte comando:

Obrigatórios:

* `--chartid`
* `--value` `OR` `--file`

```
mng charts put --chartid CHART_ID --value "2020-10-19 18:16:00,20;2020-10-19 18:16:01,26"
```
Repare que são enviados dois dados, um com valor **20** e o outro com valor **26** na data *2020-10-19 18:16* em segundos diferentes, separado pelo carácter de ponto e virgula `;` mas também poderia ser apenas um espaço ` `

Outra forma poderia ser por um arquivo de texto, para isso crie um arquivo de exemplo com o nome `example-usege-cpu-data.txt` e insira os dados nele:

```
2020-10-19 18:16:02,30;2020-10-19 18:16:03,20
2020-10-19 18:16:04,35
2020-10-19 18:16:05,44
```
e utilize o comando:

```
mng charts put --chartid CHART_ID --file example-usege-cpu-data.txt
```

O separador nesse caso pode ser uma quebra de linha `\n`, o `;` ou um espaço em branco ` `

### list

Faz a listagem de todos os gráficos de todos os clientes, a consulta trás todos atributos, se você quer um filtro recomendo a utilização do comando `grep` ou `less` como pipeline já até no dia que foi escrito está wiki não existe um filtro na consulta.
