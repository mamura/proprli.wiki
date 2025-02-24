1. Visão Geral do Projeto
O objetivo do projeto é fornecer uma ferramenta para clientes do setor imobiliário gerenciarem tarefas em edifícios. Essa ferramenta permite que os proprietários de edifícios criem tarefas para suas equipes e adicionem comentários a essas tarefas para rastrear o progresso. Além disso, as tarefas podem ser atribuídas a membros específicos da equipe e possuem status que indicam seu progresso.

2. Requisitos Funcionais
2.1. Gestão de Tarefas
Funcionalidade: O sistema permitirá que o proprietário de um edifício crie, visualize e gerencie tarefas associadas aos edifícios que ele gerencia.
Descrição: O proprietário ou usuário com permissões adequadas deve ser capaz de criar tarefas para os membros da equipe, atribuindo responsáveis e definindo o status da tarefa (Aberto, Em andamento, Concluído, Rejeitado).
Campos necessários:
Título da tarefa
Descrição da tarefa
Edifício ao qual a tarefa pertence
Status da tarefa (Aberto, Em andamento, Concluído, Rejeitado)
Membro da equipe responsável
Data de criação
Data de vencimento (opcional)
2.2. Gestão de Comentários
Funcionalidade: Os membros da equipe podem adicionar comentários às tarefas para fornecer atualizações ou observações.
Descrição: O sistema deve permitir que comentários sejam adicionados a uma tarefa específica. Esses comentários devem ser visíveis para todos os membros da equipe e poderem ser usados para rastrear o progresso da tarefa.
Campos necessários:
Conteúdo do comentário
Usuário que fez o comentário
Data e hora do comentário
2.3. Filtros
Funcionalidade: O sistema deve permitir que os usuários filtrem as tarefas com base em critérios específicos.
Filtros disponíveis:
Intervalo de datas de criação: Permitir a filtragem das tarefas baseadas no período de criação (exemplo: de 01/01/2025 a 31/01/2025).
Usuário atribuído: Filtrar tarefas baseadas no membro da equipe responsável.
Status da tarefa: Filtrar tarefas de acordo com seu status (Aberto, Em andamento, Concluído, Rejeitado).
Edifício associado: Filtrar tarefas pelo edifício ao qual estão vinculadas.
2.4. Endpoints REST
GET /tasks: Retorna uma lista de tarefas de um edifício, com seus comentários e filtros aplicáveis.
Parâmetros:
building_id: ID do edifício
assigned_user: ID do usuário atribuído
status: Status da tarefa (Aberto, Em andamento, Concluído, Rejeitado)
date_range: Intervalo de datas (data_inicial, data_final)
POST /tasks: Criação de uma nova tarefa.
Corpo da solicitação:
Título, descrição, edifício, status, responsável, data de vencimento (opcional).
POST /comments: Criação de um novo comentário em uma tarefa.
Corpo da solicitação:
task_id: ID da tarefa
comment: Conteúdo do comentário
3. Requisitos Não Funcionais
Tecnologias: O aplicativo será desenvolvido em Laravel 10, utilizando arquitetura REST.
Testes: O código deve incluir testes unitários para garantir a funcionalidade e integridade do sistema.
Documentação: O repositório do GitHub deve incluir um README detalhado com instruções de instalação, além de PHPDoc para clareza no código.
Codificação: O código deve seguir os padrões PSR-12 para garantir legibilidade e manutenção.
Contêinerização (Bônus): O sistema deve ser contêinerizado usando Docker para facilitar a implantação.
4. Casos de Uso
4.1. Caso de Uso 1: Criação de Tarefa
Ator Principal: Proprietário do edifício
Objetivo: Criar uma nova tarefa para a equipe.
Descrição:
O proprietário acessa a interface de tarefas.
Preenche os campos obrigatórios (título, descrição, edifício, membro responsável, status).
Clica em "Criar Tarefa".
A tarefa é salva no sistema e pode ser visualizada posteriormente.
4.2. Caso de Uso 2: Atribuição de Tarefa
Ator Principal: Proprietário do edifício
Objetivo: Atribuir uma tarefa a um membro da equipe.
Descrição:
O proprietário cria uma tarefa.
Durante a criação da tarefa, ele seleciona um membro da equipe para ser responsável.
O sistema registra o responsável e atualiza o status da tarefa de "Aberto" para o status correspondente.
4.3. Caso de Uso 3: Comentário em Tarefa
Ator Principal: Membro da equipe
Objetivo: Adicionar um comentário para atualizar o progresso da tarefa.
Descrição:
O membro da equipe acessa a tarefa atribuída.
Clica em "Adicionar Comentário" e escreve sua atualização ou observação.
O comentário é armazenado e exibido na lista de comentários da tarefa.
4.4. Caso de Uso 4: Filtragem de Tarefas
Ator Principal: Proprietário do edifício ou qualquer usuário autorizado
Objetivo: Filtrar tarefas por diversos critérios (status, responsável, intervalo de datas, edifício).
Descrição:
O usuário acessa a lista de tarefas e aplica filtros.
O sistema retorna as tarefas correspondentes aos filtros aplicados.
5. Requisitos Técnicos
Framework: Laravel 10
Arquitetura: RESTful
Banco de Dados: Estrutura relacional, com tabelas para tarefas, usuários, edifícios e comentários.
Testes Unitários: Garantir a cobertura dos principais fluxos de criação de tarefas, adição de comentários e filtros.
Docker: O aplicativo deve ser executado em containers Docker para facilitar a implementação e escalabilidade.