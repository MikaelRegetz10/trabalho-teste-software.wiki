## Objetivo
Esta página apresenta os casos de teste baseados na técnica de Análise de Valor de Borda (AVB), verificando as transições de comportamento do sistema nos limites críticos mínimos e máximos das entradas do sistema VôLembrar.

---

# Cadastro de Idoso

## CT-VB-01 Cadastro de Idoso com Nome no Limite Mínimo

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-01 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R01 (Cadastro de Idoso) |
| **Prioridade** | Alta |

### Cenário
Verificar o comportamento do sistema ao inserir um nome com o comprimento mínimo permitido de 3 caracteres (Limite inferior válido).

### Pré-condições
* Usuário autenticado no sistema.

### Entradas
* **Nome:** "Ana" (Exatamente 3 caracteres)
* **Data de Nascimento:** 15/05/1950

### Passos
1. Acessar a tela de cadastro de idoso.
2. Inserir no campo "Nome" uma string com 3 caracteres.
3. Preencher os demais campos obrigatórios.
4. Clicar em "Salvar".

### Resultado Esperado
O sistema deve aceitar a entrada, realizar o cadastro com sucesso e exibir a mensagem de confirmação.

### Critério de Aprovação
O registro é gravado com sucesso no banco de dados com 3 caracteres no campo de nome.

---

## CT-VB-02 Cadastro de Idoso com Nome no Limite Máximo

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-02 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite / Controle de Falha |
| **Requisito** | R01 (Cadastro de Idoso) |
| **Prioridade** | Alta |

### Cenário
Verificar o comportamento do sistema nos limites do tamanho máximo permitido para o nome (Exemplo: 100 caracteres).

### Pré-condições
* Usuário autenticado no sistema.

### Entradas
* **Nome Válido (Limite exato):** String com exatamente 100 caracteres.
* **Nome Inválido (Acima do limite):** String com 101 caracteres.

### Passos
1. Acessar a tela de cadastro de idoso.
2. Tentar inserir e salvar um nome com 100 caracteres.
3. Limpar o campo e tentar inserir/salvar um nome com 101 caracteres (ou observar se a interface bloqueia a digitação).

### Resultado Esperado
O sistema deve salvar com sucesso o nome de 100 caracteres. Para a entrada de 101 caracteres, o sistema deve impedir o salvamento exibindo mensagem de erro ou truncar o campo visualmente no limite de 100.

### Critério de Aprovação
Nenhum dado é salvo além do limite de 100 caracteres e nenhum erro de estouro de coluna (SQL Exception) ocorre no banco de dados.

---

# Agenda de Tarefas

## CT-VB-03 Criação de Tarefa com Descrição no Limite Mínimo

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-03 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 (Agenda de Tarefas) |
| **Prioridade** | Média |

### Cenário
Verificar a criação de uma tarefa onde a descrição possui o tamanho mínimo aceito pelo sistema (Exemplo: 5 caracteres).

### Pré-condições
* Idoso previamente selecionado para o vínculo da tarefa.

### Entradas
* **Título/Descrição:** "Banho" (Exatamente 5 caracteres)

### Passos
1. Acessar a agenda de tarefas e clicar em "Nova Tarefa".
2. Preencher a descrição com exatamente 5 caracteres.
3. Salvar a tarefa.

### Resultado Esperado
O sistema deve validar a descrição curta como aceitável, salvando o lembrete na agenda.

### Critério de Aprovação
Tarefa exibida no calendário com a descrição "Banho" sem alertas de validação pendente.

---

## CT-VB-04 Criação de Tarefa com Descrição no Limite Máximo

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-04 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite / Controle de Falha |
| **Requisito** | R06 (Agenda de Tarefas) |
| **Prioridade** | Média |

### Cenário
Testar a estabilidade do sistema ao submeter uma descrição de tarefa na fronteira máxima permitida (Exemplo: 250 caracteres).

### Pré-condições
* Usuário autenticado.

### Entradas
* **Entrada 1:** Descrição contendo exatamente 250 caracteres.
* **Entrada 2:** Descrição contendo 251 caracteres.

### Passos
1. Abrir o formulário de criação de tarefas.
2. Colar um texto de exatamente 250 caracteres no campo e salvar.
3. Tentar realizar a mesma operação com um texto de 251 caracteres.

### Resultado Esperado
O texto de 250 caracteres deve ser processado normalmente. A tentativa com 251 caracteres deve disparar uma validação em tela de "Limite de caracteres excedido".

### Critério de Aprovação
O sistema rejeita a entrada que ultrapassa a borda máxima de 250 caracteres.

---

# Grupo Familiar

## CT-VB-05 Quantidade Mínima de Membros no Grupo Familiar

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-05 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite / Controle de Falha |
| **Requisito** | R02 (Grupo Familiar) |
| **Prioridade** | Alta |

### Cenário
Validar as bordas de quantidade mínima permitida de integrantes em um grupo (Mínimo: 1 administrador dono da conta).

### Pré-condições
* Grupo familiar recém-criado.

### Entradas
* **Quantidade:** 1 usuário logado.
* **Ação:** Tentar excluir o único membro (Administrador dono).

### Passos
1. Acessar as configurações do Grupo Familiar.
2. Identificar que o grupo possui 1 integrante.
3. Tentar remover este único integrante do grupo.

### Resultado Esperado
O sistema deve impedir a exclusão, mantendo a borda mínima estável (um grupo não pode ter 0 usuários ativos).

### Critério de Aprovação
A ação de exclusão do último membro é bloqueada e uma mensagem de segurança é exibida.

---

## CT-VB-06 Quantidade Máxima de Membros no Grupo Familiar

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-06 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Controle de Falha |
| **Requisito** | R02 (Grupo Familiar) |
| **Prioridade** | Alta |

### Cenário
Testar o comportamento de adição de familiares na borda limite permitida pelo plano/sistema (Exemplo: Limite de 10 membros).

### Pré-condições
* Grupo familiar já preenchido com 9 membros ativos.

### Entradas
* **Ação 1:** Adicionar o 10º membro (Limite exato).
* **Ação 2:** Tentar adicionar um 11º membro (Fora do limite).

### Passos
1. Convidar um usuário para atingir a marca exata de 10 membros.
2. Após o aceite, tentar enviar mais um convite (11º membro).

### Resultado Esperado
O 10º membro deve entrar no grupo sem problemas. O pedido de inserção do 11º membro deve ser bloqueado, instruindo o usuário sobre o limite do grupo.

### Critério de Aprovação
O sistema bloqueia novas associações assim que o contador de membros ativos atinge o topo da fronteira estipulada (10).

---

# Datas

## CT-VB-07 Agendamento de Tarefa com Data Atual (Hoje)

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-07 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 / R07 |
| **Prioridade** | Alta |

### Cenário
Garantir que a borda de início temporal do sistema aceite agendamentos de tarefas para o dia corrente (Data Atual).

### Pré-condições
* Sistema operando na data atualizada.

### Entradas
* **Data da Tarefa:** Data de Hoje (ex: 01/06/2026).
* **Data Inválida:** Ontem (ex: 31/05/2026).

### Passos
1. Criar uma tarefa configurando a data de execução para o dia de "Hoje". Salvar.
2. Tentar criar outra tarefa configurando a data retroativa de "Ontem". Salvar.

### Resultado Esperado
A tarefa de "Hoje" deve ser agendada perfeitamente. A tarefa configurada com a data de "Ontem" deve ser rejeitada pelo sistema.

### Critério de Aprovação
O sistema valida a linha do tempo atual como o limite inferior permitido para o agendamento de novas atividades futuras.

---

## CT-VB-08 Agendamento de Tarefa com Data Limite (Futuro Distante)

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-08 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite / Controle de Falha |
| **Requisito** | R06 |
| **Prioridade** | Baixa |

### Cenário
Avaliar a borda máxima de anos/meses permitidos para agendamento recorrente de tarefas futuras (Exemplo limite do sistema: +2 anos a partir de hoje).

### Pré-condições
* Data base atual calculada dinamicamente.

### Entradas
* **Data Limite Válida:** Data de hoje + 2 anos exatos.
* **Data Limite Inválida:** Data de hoje + 2 anos e 1 dia.

### Passos
1. Acessar o formulário de tarefa com repetição de longo prazo.
2. Definir o término da recorrência para exatamente 2 anos no futuro. Salvar.
3. Tentar estender a recorrência para além da fronteira de 2 anos.

### Resultado Esperado
O sistema deve aceitar e criar o calendário de repetições até o limite de 2 anos, mas bloquear ou emitir alerta restritivo se passar desta borda.

### Critério de Aprovação
Impedimento de inserções infinitas no banco que possam degradar o desempenho do calendário do idoso.

---

# Notificações

## CT-VB-09 Tempo de Antecedência Mínima de Notificação

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-09 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite / Controle de Falha |
| **Requisito** | R07 (Notificações) |
| **Prioridade** | Média |

### Cenário
Testar o menor intervalo de tempo permitido de antecedência para disparo de alertas (Mínimo: 0 minutos - Notificação na hora exata).

### Pré-condições
* Tarefa agendada para horário fixo.

### Entradas
* **Intervalo de Antecedência:** 0 minutos (Imediato).
* **Intervalo Inválido:** -1 minuto.

### Passos
1. Configurar o lembrete de um medicamento para avisar "0 minutos antes" (na hora exata). Salvar.
2. Tentar salvar uma configuração de lembrete com valor negativo (-1 minuto).

### Resultado Esperado
A configuração de 0 minutos deve ser gravada com sucesso. O valor negativo deve ser travado pelas regras de negócio da interface.

### Critério de Aprovação
A fronteira zero (na hora do evento) funciona perfeitamente e valores negativos são invalidados.

---

## CT-VB-10 Tempo de Antecedência Máxima de Notificação

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-10 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R07 (Notificações) |
| **Prioridade** | Média |

### Cenário
Testar a maior janela de antecedência permitida pelo sistema para disparar um lembrete (Exemplo: 24 horas antes / 1440 minutos).

### Pré-condições
* Evento configurado com prazo distante.

### Entradas
* **Antecedência Limite:** 1440 minutos (24 horas).
* **Antecedência Inválida:** 1441 minutos.

### Passos
1. Abrir a customização de avisos da tarefa.
2. Digitar/selecionar o tempo de aviso correspondente a 24 horas antes do evento. Salvar.
3. Tentar configurar um tempo maior que 24 horas de antecedência.

### Resultado Esperado
O sistema armazena o lembrete de 24 horas anteriores. Bloqueia ou exibe aviso pedagógico para entradas que ultrapassam essa janela máxima de atenção diária.

### Critério de Aprovação
O parâmetro é limitado de forma segura, evitando que notificações antigas confundam os cuidadores.

---

# Histórico de Atividades

## CT-VB-11 Consulta com Histórico Vazio (Zero Registros)

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-11 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R11 (Histórico / Logs) |
| **Prioridade** | Baixa |

### Cenário
Avaliar a resposta visual e estrutural do sistema na borda zero do histórico de um idoso recém-cadastrado (Sem atividades concluídas).

### Pré-condições
* Conta de idoso criada recentemente e sem nenhuma interação efetuada.

### Entradas
* **Ação:** Clicar na aba "Histórico de Atividades".

### Passos
1. Selecionar o idoso sem histórico.
2. Clicar e carregar a tela de Histórico/Linha do Tempo.

### Resultado Esperado
O sistema não deve quebrar ou apresentar erro de ponteiro nulo (NullPointer). Deve renderizar uma tela limpa contendo um feedback visual amigável (ex: "Nenhuma atividade registrada até o momento").

### Critério de Aprovação
A resposta da API retorna um array vazio `[]` com Status HTTP 200 (OK) e a interface trata a ausência de dados graciosamente.

---

## CT-VB-12 Paginação no Limite Máximo do Histórico

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-VB-12 |
| **Técnica** | Análise de Valor de Borda (AVB) |
| **Tipo** | Teste de Aceite |
| **Requisito** | R11 (Histórico / Logs) |
| **Prioridade** | Média |

### Cenário
Testar o comportamento da borda máxima de paginação por tela do histórico antes da quebra de página (Exemplo: limite de 50 registros por carregamento).

### Pré-condições
* Banco de dados populado com mais de 100 registros de atividades passadas.

### Entradas
* **Parâmetro de busca:** Primeira página do Histórico.

### Passos
1. Acessar a tela de Histórico.
2. Rolar a página até o final do primeiro bloco carregado.
3. Contar as atividades exibidas e observar o comportamento do botão "Carregar Mais" ou paginação numérica.

### Resultado Esperado
O sistema deve renderizar de forma performática exatamente o limite de borda de 50 registros e congelar o lote, aguardando a chamada da próxima página.

### Critério de Aprovação
A renderização em tela respeita exatamente o limite máximo de paginação configurado no back-end, sem lentidão na interface.

---
