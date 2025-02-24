# Documento de Levantamento de Requisitos

## Informações Gerais
- **Projeto:** Proprli
- **Versão:** 1.0
- **Data:** 17/02/2025
- **Responsáveis:** Marcio Mota
- **Aprovadores:**  [h.lima@proprli.com](mailto:h.lima@proprli.com), [p.barros@proprli.com](mailto:p.barros@proprli.com) e [c.barros@proprli.com](mailto:c.barros@proprli.com)

## Objetivo do documento
Este documento tem como objetivo definir e detalhar os requisitos do sistema de gerenciamento de tarefas para o setor imobiliário, a ser utilizado pelos proprietários e suas equipes. Ele aborda as funcionalidades necessárias, requisitos técnicos, não funcionais, restrições e casos de uso do sistema, além de fornecer uma base para o desenvolvimento e a validação da solução.
## Descrição do Projeto
O projeto visa oferecer uma plataforma para que os clientes do setor imobiliário possam gerenciar tarefas relacionadas aos edifícios sob sua responsabilidade. O sistema permitirá a criação, visualização e acompanhamento de tarefas, com possibilidade de adicionar comentários e aplicar filtros para facilitar a gestão. O sistema será baseado em uma arquitetura RESTful, utilizando o framework Laravel 10, e permitirá que as tarefas sejam atribuídas a membros da equipe com status configuráveis.

## Requisitos Funcionais
| ID   | Descrição do Requisito                                               | Prioridade | Dependências | Critérios de Aceitação                                                                 |
| ---- | -------------------------------------------------------------------- | ---------- | ------------ | -------------------------------------------------------------------------------------- |
| [[RF01]] | O sistema deve permitir a criação de tarefas para os edifícios.      | Alta       | Nenhuma      | A tarefa deve ser criada com título, descrição, status e membro responsável.           |
| [[RF02]] | O sistema deve permitir a atribuição de tarefas a membros da equipe. | Alta       | RF01         | A tarefa criada deve poder ser atribuída a um membro da equipe.                        |
| [[RF03]] | O sistema deve permitir a adição de comentários nas tarefas.         | Alta       | [[RF01]], [[RF02]]   | O comentário deve ser registrado e visível na tela de detalhes da tarefa.              |
| [[RF04]] | O sistema deve permitir a filtragem das tarefas.                     | Alta       | [[RF01]]         | O sistema deve aplicar filtros por status, responsável, intervalo de datas e edifício. |
| [[RF05]] | O sistema deve exibir uma lista de tarefas por edifício.             | Alta       | [[RF04]]         | A lista deve ser filtrada pelo edifício associado a cada tarefa.                       |


## Requisitos Não Funcionais
| ID    | Descrição do Requisito                                         | Prioridade | Critérios de Aceitação                                                                          |
| ----- | -------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------- |
| [[RNF01]] | O sistema deve ser desenvolvido utilizando Laravel 10 com REST | Alta       | O sistema deve ser desenvolvido no framework Laravel 10 utilizando uma arquitetura RESTful.     |
| [[RNF02]] | O código deve seguir os padrões PRS-12 de codificação.         | Alta       | O código deve ser organizado e legível, com uso de PSR-12 para garantir consistência.           |
| [[RNF03]] | O sistema deve wer contêinerizado com Docker                   | Média      | O sistema deve ser capaz de rodar em contêineres Docker para facilitar a implantação.           |
| [[RNF04]] | O sistema deve incluir testes unitários                        | Alta       | O código deve ter cobertura de testes unitários para garantir sua confiabilidade.               |
| [[RNF05]] | O sistema deve ser escalável e de fácil manutenção             | Alta       | O código deve ser modular e fácil de escalar conforme o aumento de usuários ou funcionalidades. |


## Restrições

- **Tecnológicas**: O sistema deve ser desenvolvido utilizando o Laravel 10 e a arquitetura REST. O uso de outras tecnologias ou frameworks não será permitido.
- **Legais e Regulamentares**: O sistema deve cumprir com as regulamentações de privacidade e proteção de dados, como a Lei Geral de Proteção de Dados (LGPD).
- **Orçamentárias**: O orçamento está limitado ao custo de desenvolvimento do sistema, incluindo os custos de infraestrutura e testes. O uso de ferramentas e soluções de código aberto será priorizado.
- **Tempo**: A entrega inicial do sistema deve ocorrer dentro de uma semana a partir do início do desenvolvimento, com uma versão funcional mínima.
## Funcionalidades Prioritárias 
Aqui são destacadas as funcionalidades mais importantes para o sucesso do projeto, com base na priorização de stakeholders.

- **Funcionalidade 1**: Criação e atribuição de tarefas aos membros da equipe.
- **Funcionalidade 2**: Capacidade de adicionar comentários nas tarefas para rastrear o progresso.
- **Funcionalidade 3:** Implementação de filtros para visualizar tarefas por status, responsável, intervalo de datas e edifício.

## Casos de Uso 
Descrever os principais casos de uso do sistema, com seus fluxos de trabalho.

Exemplo de Caso de Uso:

- **Caso de Uso**: Cadastro de Usuário
    - **Ator**: Usuário
    - **Fluxo Principal**:
        1. O usuário entra na página de cadastro.
        2. O usuário preenche os dados obrigatórios.
        3. O sistema valida os dados.
        4. O sistema confirma o cadastro.
    - **Fluxo Alternativo**:
        1. O usuário não preenche um campo obrigatório.
        2. O sistema exibe mensagem de erro.

## Glossário
- **Tarefa**: Uma atividade ou ação a ser realizada por um membro da equipe dentro de um edifício. 
- **Comentário**: Uma nota ou atualização relacionada a uma tarefa, geralmente usada para informar o progresso ou fazer observações sobre a tarefa. 
- **Status da Tarefa**: Indicador que representa o estado atual de uma tarefa. Pode ser: Aberto, Em andamento, Concluído ou Rejeitado. 
- **Filtragem**: Processo de exibição de uma lista de tarefas com base em critérios específicos, como data, status ou responsável.