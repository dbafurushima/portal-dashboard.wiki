Aqui vão algumas notas para o desenvolvedor que for implementar/corrigir/melhorar funcionalidades na aplicação *PortalD*

* Utilize o ``Typehit`` em novas funções e de preferência em novos tipos de dados.
* Sempre que possível documente funções que realizam funções específicas "fora da lógica do negócio" com o ``Docstring``.
* Os ``app`` da aplicação estão na pasta ``apps`` no root do projeto, caso venha criar um novo *app* crie nesta pasta.
* Os novos *assets* *css* e *js* devem ficar na pasta ``assets/css`` e ``assets/js`` respectivamente já que a pasta ``assets/assets`` é reservado apenas para arquivos do *template*.
* A pasta ``config`` armazena o arquivo ``my.cnf.example`` que contém as informações de acesso ao banco de dados ``MySQL``, caso não queira usar basta não copiar copiar o arquivo de exemplo para ``my.cnf`` e a aplicação automaticamente utilizara o ``SQLite``.
