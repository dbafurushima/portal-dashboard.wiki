**PortalD** é uma aplicação web escrito em *Python* com o framework *Django* com a finalidade dentre outras coisas de auxiliar na disponibilização de informações para clientes. Atualmente o *PortalD* disponibiliza as seguintes funcionalidades:

* Criação/Listagem de clientes.
* Dashboard com informações sobre projeto no *Github*.
* App de anotações.
* Cofre de senhas para gerir credenciais de acesso dos clientes ao *PortalD*.
* Criar de inventários que representam os ambientes dos clientes. Com os seguintes itens:
  * ``Environment`` (Ambiêntes)
  * ``Host`` (Máquinas físicas ou virtuais)
  * ``Instance`` (Instâncias de *Hosts*)
  * ``Service`` (Serviços finais)
* Visualizações de gráficos do *Zabbix*.
* Criar, visualizar e disponibilizar gráficos dinâmicos.
* Visualização de gráficos restritos para cada cliente.

**MNG** é uma ferramenta linha de comando para facilitar e disponibilizar funcionalidades que complementam o *PortalD*:

* Criar/Editar/Listar *objetos* dos inventários dos clientes.
  * Environment
  * Host
  * Instance
  * Service
* Criar notas e adicionar comentários.
* Criar gráficos avulsos e atualizados com dados.