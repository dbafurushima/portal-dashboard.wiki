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
    init           inicializar ferramenta, criar arquivo de configuração e atualizado com as informações necessárias.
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

## init

Inicialia a ferramenta, criar arquivo de configuração no *home* do usuário que está sendo executado, no caminho ``~/.config/mng/mng.yml`` e pede ao usuário que insira as informações necessárias:
  * endereço da API
  * porta que a API está em execução
  * usuário para acesso a API
  * senha do usuário

## configure

Reconfigura editando as credenciais e informações do arquivo de configuração da ferramenta. São as mesmas enumerado no sub comando ``init``.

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
