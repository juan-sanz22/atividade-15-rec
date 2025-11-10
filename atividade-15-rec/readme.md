Sistema Kanban - Gerenciamento de Tarefas

Este projeto é um sistema web simples para cadastrar usuários e gerenciar tarefas em um quadro Kanban (A Fazer, Fazendo e Concluído).

Arquivos do Projeto

index.php
Tela de login. Só entra quem já estiver cadastrado no sistema.

cadastrar.php
Página para cadastrar novos usuários. Usa a API ViaCEP para buscar o endereço pelo CEP.

atribuir_tarefa.php
Permite criar novas tarefas, informando setor, descrição e prioridade.

gerenciar_tarefas.php
Mostra todas as tarefas em formato Kanban. É possível editar, mudar o status ou excluir tarefas.

editar_tarefa.php
Usado para alterar as informações de uma tarefa existente.

excluir_tarefa.php
Remove uma tarefa do banco de dados.

style.css
Arquivo de estilo que define o visual do sistema.

Funções Principais

Cadastro de usuários

Login e controle de acesso

Criação, edição e exclusão de tarefas

Quadro Kanban (A Fazer, Fazendo, Concluído)

Integração com a API ViaCEP