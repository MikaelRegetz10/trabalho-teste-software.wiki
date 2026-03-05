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