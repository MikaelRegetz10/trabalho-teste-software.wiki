# Partição de Equivalência — Casos de Teste

---

# CT-PE-01 Cadastro de Idoso com Dados Válidos

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-01 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R01 |
| **Prioridade** | Alta |

## Cenário
Verificar o cadastro de um idoso utilizando dados válidos (Classe Válida).

## Pré-condições
* Usuário autenticado no sistema.
* Acesso liberado ao módulo de gerenciamento de idosos.

## Entradas
* **Nome:** João Silva
* **Data de Nascimento:** 01/01/1945

## Passos
1. Acessar a tela de cadastro de idoso.
2. Preencher os campos obrigatórios com dados válidos.
3. Confirmar o cadastro clicando em "Salvar".

## Resultado Esperado
O sistema deve processar as informações, cadastrar o idoso com sucesso e exibir mensagem de confirmação.

## Critério de Aprovação
Cadastro registrado na base de dados sem erros e usuário redirecionado para a listagem ou tela de perfil do idoso.

---

# CT-PE-02 Cadastro de Idoso com Nome Vazio

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-02 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R01 |
| **Prioridade** | Alta |

## Cenário
Validar o comportamento do sistema ao tentar cadastrar um idoso sem preencher o campo obrigatório "Nome" (Classe Inválida).

## Pré-condições
* Usuário autenticado no sistema.

## Entradas
* **Nome:** (vazio)
* **Data de Nascimento:** 01/01/1945

## Passos
1. Acessar a tela de cadastro de idoso.
2. Deixar o campo "Nome" totalmente vazio.
3. Preencher a data de nascimento válida.
4. Tentar salvar o cadastro.

## Resultado Esperado
O sistema deve impedir o cadastro, manter o usuário na mesma página e exibir uma mensagem de validação destacando o campo "Nome".

## Critério de Aprovação
O cadastro não é inserido no banco de dados e a mensagem "O campo Nome é obrigatório" (ou equivalente) é exibida na interface.

---

# CT-PE-03 Cadastro de Familiar com E-mail Válido

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-03 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R02 |
| **Prioridade** | Alta |

## Cenário
Validar o cadastro de um familiar com e-mail estruturado em formato válido (Classe Válida).

## Pré-condições
* Usuário autenticado no sistema.

## Entradas
* **Nome:** Maria Souza
* **E-mail:** maria@email.com

## Passos
1. Acessar a tela de cadastro de familiar.
2. Informar dados válidos e um e-mail com estrutura correta.
3. Confirmar o envio do convite/cadastro.

## Resultado Esperado
O convite de vinculação deve ser enviado com sucesso e o familiar deve ser registrado na plataforma.

## Critério de Aprovação
Familiar cadastrado corretamente com o status pendente ou ativo, e registro de log de disparo do e-mail.

---

# CT-PE-04 Cadastro de Familiar com E-mail Inválido

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-04 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R02 |
| **Prioridade** | Alta |

## Cenário
Validar a rejeição de cadastro de familiar quando o e-mail não possui o caractere de domínio necessário (Classe Inválida).

## Pré-condições
* Usuário autenticado no sistema.

## Entradas
* **Nome:** Maria Souza
* **E-mail:** mariaemail.com

## Passos
1. Acessar a tela de cadastro de familiar.
2. Preencher o campo de e-mail sem o caractere `@` ou sem o provedor.
3. Tentar finalizar o cadastro.

## Resultado Esperado
O sistema deve bloquear o cadastro, apontar erro de formato no campo de e-mail e não disparar nenhuma notificação externa.

## Critério de Aprovação
O sistema impede a gravação dos dados e sinaliza visualmente que o formato do e-mail digitado é inválido.

---

# CT-PE-05 Criação de Tarefa com Idoso Associado

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-05 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 |
| **Prioridade** | Alta |

## Cenário
Criar uma nova tarefa vinculando-a obrigatoriamente a um idoso cadastrado ativo (Classe Válida).

## Pré-condições
* Usuário autenticado.
* Pelo menos um idoso previamente cadastrado no perfil do usuário.

## Entradas
* **Título da Tarefa:** Ministrar Medicamento X
* **Idoso Selecionado:** João Silva (ID: 01)

## Passos
1. Acessar o módulo de tarefas do sistema.
2. Clicar em "Criar Nova Tarefa".
3. Preencher o título e selecionar um idoso válido na lista de seleção.
4. Salvar a tarefa.

## Resultado Esperado
A tarefa deve ser criada com sucesso, exibindo a associação correta com o idoso no painel ou agenda.

## Critério de Aprovação
Registro inserido com chave estrangeira válida apontando para o ID do idoso correspondente.

---

# CT-PE-06 Criação de Tarefa sem Idoso Associado

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-06 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R06 |
| **Prioridade** | Alta |

## Cenário
Validar o bloqueio do sistema ao tentar criar uma tarefa de cuidado sem especificar o idoso alvo (Classe Inválida).

## Pré-condições
* Usuário autenticado no sistema.

## Entradas
* **Título da Tarefa:** Ministrar Medicamento X
* **Idoso Selecionado:** (Nenhum selecionado / Nulo)

## Passos
1. Acessar o formulário de criação de nova tarefa.
2. Preencher a descrição da tarefa.
3. Deixar o campo de seleção do idoso em branco.
4. Tentar salvar a tarefa.

## Resultado Esperado
O sistema deve impedir a criação do registro e exibir um alerta informando que a tarefa precisa estar associada a um idoso.

## Critério de Aprovação
A operação é abortada sem persistência de dados nulos no banco e a interface orienta a correção.

---

# CT-PE-07 Tarefa com Responsável Definido

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-07 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 |
| **Prioridade** | Alta |

## Cenário
Validar a criação de uma tarefa atribuindo um responsável cadastrado para sua execução (Classe Válida).

## Pré-condições
* Usuário autenticado.
* Pelo menos um cuidador/familiar ativo associado à conta.

## Entradas
* **Título da Tarefa:** Acompanhar na Fisioterapia
* **Responsável Atribuído:** Maria Souza

## Passos
1. Acessar a tela de criação de tarefas.
2. Definir os detalhes da atividade.
3. No campo "Responsável", selecionar um usuário válido da lista.
4. Salvar a atividade.

## Resultado Esperado
Tarefa criada com sucesso e o responsável configurado deve ser notificado ou ter a atividade listada em sua respectiva fila de trabalho.

## Critério de Aprovação
A atividade armazena corretamente o ID do responsável e o fluxo segue sem exceções.

---

# CT-PE-08 Tarefa sem Responsável Definido

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-08 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R06 |
| **Prioridade** | Alta |

## Cenário
Garantir que o sistema exija obrigatoriamente a atribuição de um responsável ao criar uma tarefa (Classe Inválida).

## Pré-condições
* Usuário autenticado no sistema.

## Entradas
* **Título da Tarefa:** Acompanhar na Fisioterapia
* **Responsável Atribuído:** (Não selecionado / em branco)

## Passos
1. Abrir o formulário de nova tarefa.
2. Preencher todos os dados, com exceção do campo de atribuição de responsabilidade.
3. Tentar finalizar o processo de salvamento.

## Resultado Esperado
O sistema deve rejeitar o salvamento e emitir uma instrução clara exigindo a definição de um responsável para a tarefa.

## Critério de Aprovação
A tarefa não é listada na agenda e o sistema valida o campo obrigatório em tela.

---

# CT-PE-09 Notificação Configurada Corretamente

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-09 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R07 |
| **Prioridade** | Média |

## Cenário
Verificar o agendamento de uma notificação com antecedência válida de tempo em relação ao evento configurado (Classe Válida).

## Pré-condições
* Tarefa/Evento previamente existente no calendário do sistema.

## Entradas
* **Tempo de Antecedência:** 15 minutos antes do evento
* **Canal:** Push Notification / Aplicativo

## Passos
1. Acessar as configurações de alerta de um evento/medicamento.
2. Ativar a opção de notificação prévia.
3. Escolher um tempo de aviso padrão válido (ex: 15 min).
4. Salvar as configurações de alerta.

## Resultado Esperado
A configuração deve ser salva com sucesso e o trigger de disparo deve ser incluído na fila do servidor para execução no momento exato.

## Critério de Aprovação
O alerta dispara exatamente 15 minutos antes da hora marcada para o evento simulado no ambiente de testes.

---

# CT-PE-10 Notificação sem Configuração / Parâmetros Inválidos

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-10 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R07 |
| **Prioridade** | Média |

## Cenário
Impedir a gravação de rotinas de notificação caso os parâmetros de tempo ou canal estejam zerados ou corrompidos (Classe Inválida).

## Pré-condições
* Usuário autenticado tentando editar alertas.

## Entradas
* **Tempo de Antecedência:** -5 minutos (ou em branco)
* **Canal:** Nenhum selecionado

## Passos
1. Abrir a aba de configuração de notificações de uma atividade.
2. Inserir valores inválidos/inconsistentes de tempo de alerta ou desmarcar todos os canais de envio.
3. Clicar em salvar.

## Resultado Esperado
O sistema não deve processar a gravação e deve alertar o usuário que as diretrizes informadas da notificação são inválidas.

## Critério de Aprovação
Nenhum registro quebrado ou agendamento sem destino é adicionado à fila do servidor de mensageria.

---

# CT-PE-11 Atualização Sincronizada (Tempo Real)

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-11 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Teste de Aceite |
| **Requisito** | R09 |
| **Prioridade** | Alta |

## Cenário
Garantir que modificações em tarefas por um usuário propaguem em tempo real para outros usuários conectados na mesma conta (Classe Válida).

## Pré-condições
* Dois usuários diferentes (ex: Cuidador A e Familiar B) logados simultaneamente visualizando o mesmo idoso em dispositivos diferentes.

## Entradas
* **Ação do Cuidador A:** Marcar tarefa "Dar Banho" como Concluída.

## Passos
1. O Usuário A acessa a atividade e altera seu status para "Concluído".
2. O Usuário B permanece observando a própria tela sem interagir fisicamente com o app.

## Resultado Esperado
As alterações de status realizadas pelo Usuário A devem aparecer instantaneamente na tela do Usuário B sem necessidade de recarregamento manual da página (F5/Refresh).

## Critério de Aprovação
O WebSocket ou mecanismo de sincronização atualiza o componente visual do Usuário B em tempo menor ou igual ao estabelecido no requisito de desempenho.

---

# CT-PE-12 Atualização Não Sincronizada (Prevenção de Inconsistência)

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-PE-12 |
| **Técnica** | Partição de Equivalência |
| **Tipo** | Controle de Falha |
| **Requisito** | R09 |
| **Prioridade** | Alta |

## Cenário
Validar o tratamento do sistema ao interceptar ações conflitantes simultâneas na mesma tarefa em estado offline ou dessincronizado (Classe Inválida).

## Pré-condições
* Usuário A e Usuário B em telas concorrentes; Usuário B perde temporariamente a conexão com a internet.

## Entradas
* **Usuário A (Online):** Altera horário da tarefa para 15:00h.
* **Usuário B (Instável/Offline):** Tenta editar a mesma tarefa antiga para as 16:00h.

## Passos
1. O Usuário A atualiza a tarefa com sucesso na nuvem.
2. O Usuário B (com dados desatualizados em cache local devido à queda) tenta sobrescrever a mesma tarefa antiga.
3. A conexão do Usuário B retorna no momento exato do clique.

## Resultado Esperado
O sistema deve detectar o conflito de versões (concorrência), rejeitar a alteração cega do Usuário B para evitar a inconsistência dos dados e apresentar opção para mesclar ou atualizar com os dados mais recentes do servidor.

## Critério de Aprovação
Os dados do Usuário A são preservados contra sobrescritas acidentais incorretas e uma mensagem explicativa de conflito de concorrência é disparada para o Usuário B.