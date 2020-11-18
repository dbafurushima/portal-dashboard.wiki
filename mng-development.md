A ferrementa ``mng`` está organizada no seguinte esquema:

```
> mng
    > examples   <- Documentação dos comandos e subcomandos
      > command_name
        > create
        > list
        > update
    > topics     <- Comandos e subcomandos
      > command_name
  filename.py    <- Arquivos base
```

A pasta ``examples`` contém uma pasta com nome do comando que ela irá documentar, pode conter subpastas com o nome dos subcomandos, os nomes default são [``_description.rst``, ``_examples.rst``, ``_synopsis.rst``] que é bastante intuitivo para seu propósito.

Sempre que um novo tipo de erro for identificado você deve "documenta-lo" no *struct* ``Erros`` com um nome, código e descrição. Ex:
```
HTTP_401_UNAUTHORIZED = Error(
  401, 
  ('you are not allowed to access this feature'
   'or perform this operation')
)
```

Sempre que você for lançar uma nova versão um correção de bug na ferramenta você deve incrementar em um a versão do arquivo ``mng/version.py``.

Todos os novos comandos devem implementar a classe ``BasicCommand``, conferir o arquivo ``mng/commands.py`` para mais informações das variáveis e métodos que vem implementar