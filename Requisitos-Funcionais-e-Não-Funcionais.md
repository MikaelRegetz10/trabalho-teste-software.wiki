# Requisitos Funcionais

## Alta Prioridade

### RF1: Gerenciamento de Tarefas

* **Descrição:** O sistema deve permitir criar, editar e excluir tarefas diárias (título, horário, descrição) e vinculá-las a um membro da família responsável.

* **Classificação:** Funcional

* **Referência:** HdU01, RN02

* **Critério de Aceitação (Gherkin):**

     **Dado** que o usuário está na tela de "Nova Tarefa"

     **Quando** ele preenche os campos obrigatórios de título, horário e responsável, e clica em "Salvar"

     **Então** o sistema deve registrar a tarefa no banco de dados

     **E** exibi-la imediatamente na agenda visível para todo o grupo familiar.

### RF2: Disparo de Notificações

* **Descrição:** O sistema deve enviar alertas automatizados para o dispositivo do usuário responsável quando chegar o horário da tarefa.

* **Classificação:** Funcional

* **Referência:** HdU02

* **Critério de Aceitação (Gherkin):**

     **Dado** que existe uma tarefa de "Dar remédio de pressão" agendada para as 14:00 atribuída ao usuário João

     **Quando** o relógio do sistema marcar exatas 14:00

     **Então** o sistema deve enviar uma notificação push para o celular de João com o texto da tarefa.

## Média Prioridade

### RF3: Confirmação de Conclusão de Tarefa

* **Descrição:** O sistema deve possuir um botão para alterar o status da tarefa de "Pendente" para "Concluída", registrando a data e hora da ação.

* **Classificação:** Funcional

* **Referência:** HdU03, RN03

* **Critério de Aceitação (Gherkin):**

    **Dado** que o usuário João visualiza o alerta de sua tarefa pendente

    **Quando** ele clica no botão "Marcar como Concluída"

    **Então** o sistema deve atualizar o status visual da tarefa para verde (concluída)

    **E** registrar que foi o João quem realizou a ação, parando o envio de novos alertas.

# Requisitos Não Funcionais

## Alta Prioridade

### RNF1: Disponibilidade e Estabilidade do Sistema

* **Descrição:** O aplicativo deve ter uma alta taxa de disponibilidade (ex: 99,9% de uptime). Como o sistema gerencia tarefas críticas, como o horário de medicamentos, o backend deve ser escalável e não pode apresentar quedas, garantindo que os alertas em tempo real sempre cheguem aos familiares.

* **Classificação:** Não funcional (Disponibilidade/Confiabilidade)

* **Referência:** RN03 (Tratamento de Tarefas Críticas)

* **Critério de Aceitação (Gherkin):**

     **Dado** que o serviço de monitoramento e agendamento está em execução no servidor

     **Quando** houver um pico de acessos simultâneos de diferentes grupos familiares (ex: horário de pico matinal)

     **Então** o sistema deve processar e enviar as notificações push sem atrasos, e o tempo de resposta da API não deve ultrapassar 2 segundos.

### RNF2: Segurança e Privacidade de Dados Sensíveis

* Descrição: As informações armazenadas (nomes dos medicamentos, dosagens, condições de saúde e rotina do idoso) são dados sensíveis. O sistema deve garantir que o banco de dados utilize criptografia ponta a ponta e que apenas usuários autenticados e vinculados ao "Grupo Familiar" específico tenham acesso a essas informações.

* **Classificação:** Não funcional (Segurança)

* **Referência:** RN01 (Privacidade Familiar)

* **Critério de Aceitação (Gherkin):**

     **Dado** que o sistema armazena o histórico de saúde e tarefas do idoso no banco de dados

     **Quando** houver uma tentativa de acesso aos dados por um usuário não autorizado ou através de uma interceptação de rede
     
     **Então** o sistema deve bloquear a requisição com erro de autorização
      
     **E** os dados no banco devem permanecer ilegíveis devido à criptografia aplicada.

## Média Prioridade

### RNF3: Usabilidade e Acessibilidade na Interface

* **Descrição:** A interface do aplicativo (seja ela construída com tecnologias web ou frameworks mobile) deve ser intuitiva, apresentar alto contraste e possuir botões grandes. Isso é necessário para acomodar familiares de diferentes idades e níveis de familiaridade com tecnologia, incluindo o próprio idoso, caso ele interaja com o sistema.

* **Classificação:** Não funcional (Usabilidade)

* **Referência:** HdU03 (Marcar tarefa como concluída)

* **Critério de Aceitação (Gherkin):**

    **Dado** que um usuário de idade avançada abre o aplicativo para confirmar uma tarefa

    **Quando** ele navega pela tela principal da agenda

    **Então** os textos devem respeitar as configurações de acessibilidade de tamanho de fonte do sistema operacional

    **E** os botões principais de ação devem ter uma área de toque mínima e espaçamento adequado para evitar cliques acidentais.