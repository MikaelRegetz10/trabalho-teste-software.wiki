## Introdução

A Análise de Modos e Efeitos de Falha (FMEA) foi aplicada ao sistema VôLembrar com o objetivo de identificar possíveis falhas relacionadas às funcionalidades do produto, seus impactos para os usuários e ações preventivas para reduzir os riscos.

### Critérios de Avaliação

| Índice | Descrição |
|----------|----------|
| Severidade (S) | Impacto da falha para o usuário (1 a 10) |
| Ocorrência (O) | Probabilidade da falha ocorrer (1 a 10) |
| Detecção (D) | Dificuldade de detectar a falha (1 a 10) |
| RPN | S × O × D |

---

## Tabela FMEA

| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação Recomendada |
|----|---------|--------------|---------|--------|----|----|----|-----|------------------|
| F01 | Cadastro de Idoso | Cadastro sem nome | Identificação incorreta | Validação ausente | 8 | 3 | 3 | 72 | Validar campos obrigatórios |
| F02 | Cadastro de Idoso | Cadastro sem data de nascimento | Dados incompletos | Erro de validação | 6 | 4 | 3 | 72 | Tornar campo obrigatório |
| F03 | Cadastro de Idoso | Duplicação de cadastro | Informações inconsistentes | Ausência de verificação | 7 | 4 | 5 | 140 | Validar registros existentes |
| F04 | Cadastro de Idoso | Exclusão acidental de idoso | Perda de histórico | Falta de confirmação | 9 | 2 | 4 | 72 | Solicitar confirmação |
| F05 | Cadastro de Idoso | Dados não salvos | Perda de informações | Erro de persistência | 8 | 3 | 5 | 120 | Testar gravação de dados |
| F06 | Cadastro de Familiar | Familiar não recebe convite | Não participa do grupo | Falha de envio | 7 | 5 | 4 | 140 | Testar serviço de convite |
| F07 | Cadastro de Familiar | Convite duplicado | Confusão para usuário | Falha de controle | 4 | 5 | 4 | 80 | Bloquear duplicidade |
| F08 | Cadastro de Familiar | Convite enviado para e-mail inválido | Usuário não acessa sistema | Falha de validação | 6 | 4 | 3 | 72 | Validar formato de e-mail |
| F09 | Cadastro de Familiar | Usuário acessa sem aceitar convite | Violação da RN07 | Falha de autenticação | 8 | 3 | 4 | 96 | Validar aceite obrigatório |
| F10 | Cadastro de Familiar | Familiar removido incorretamente | Perda de acesso | Erro de permissão | 7 | 3 | 4 | 84 | Validar permissões |
| F11 | Agenda Compartilhada | Tarefa criada sem idoso associado | Violação da RN06 | Falha de validação | 9 | 3 | 3 | 81 | Exigir associação obrigatória |
| F12 | Agenda Compartilhada | Tarefa criada com data inválida | Compromisso incorreto | Falha de validação | 7 | 4 | 4 | 112 | Validar datas |
| F13 | Agenda Compartilhada | Tarefa duplicada | Atividades redundantes | Erro de cadastro | 5 | 5 | 5 | 125 | Verificar duplicidade |
| F14 | Agenda Compartilhada | Tarefa desaparece da agenda | Falha operacional | Erro de sincronização | 9 | 3 | 6 | 162 | Testar persistência |
| F15 | Agenda Compartilhada | Horário incorreto exibido | Execução inadequada | Erro de fuso horário | 8 | 3 | 5 | 120 | Testar horários |
| F16 | Responsabilidades | Tarefa sem responsável | Atividade não executada | Falha de validação | 8 | 5 | 5 | 200 | Exigir responsável |
| F17 | Responsabilidades | Responsável incorreto atribuído | Falha no cuidado | Erro de seleção | 7 | 4 | 4 | 112 | Validar atribuição |
| F18 | Responsabilidades | Dupla atribuição indevida | Conflito entre familiares | Falha de regra | 5 | 4 | 5 | 100 | Testar regras de negócio |
| F19 | Responsabilidades | Alteração sem autorização | Violação da RN08 | Falha de permissão | 9 | 4 | 4 | 144 | Testar controle de acesso |
| F20 | Responsabilidades | Exclusão indevida de tarefa | Perda de atividade | Falha de autorização | 9 | 3 | 5 | 135 | Restringir permissões |
| F21 | Notificações | Notificação não enviada | Tarefa esquecida | Falha do serviço | 10 | 4 | 6 | 240 | Monitorar envio |
| F22 | Notificações | Notificação enviada atrasada | Atraso na atividade | Erro de agendamento | 9 | 4 | 5 | 180 | Testar horários |
| F23 | Notificações | Notificação duplicada | Incômodo ao usuário | Falha de lógica | 4 | 5 | 5 | 100 | Testar disparo |
| F24 | Notificações | Notificação enviada para pessoa errada | Confusão operacional | Erro de vínculo | 8 | 3 | 5 | 120 | Validar destinatário |
| F25 | Notificações | Notificação enviada em horário incorreto | Falha de planejamento | Erro de cálculo | 8 | 3 | 5 | 120 | Testar agendamento |
| F26 | Atualização em Tempo Real | Alterações não sincronizadas | Dados desatualizados | Falha de comunicação | 9 | 5 | 6 | 270 | Testar sincronização |
| F27 | Atualização em Tempo Real | Atualização parcial dos dados | Informações inconsistentes | Erro de transmissão | 8 | 4 | 5 | 160 | Testar integridade |
| F28 | Histórico | Conclusão não registrada | Perda de rastreabilidade | Falha de gravação | 8 | 4 | 5 | 160 | Validar persistência |
| F29 | Histórico | Histórico exibido incompleto | Informação incorreta | Erro de consulta | 7 | 4 | 5 | 140 | Testar consultas |
| F30 | Histórico | Histórico associado ao idoso errado | Dados incorretos | Erro de relacionamento | 9 | 2 | 5 | 90 | Testar relacionamentos |

---

## Matriz de Risco FMEA

### Riscos Altos (RPN > 180)

- F16 – Tarefa sem responsável (200)
- F21 – Notificação não enviada (240)
- F26 – Alterações não sincronizadas (270)

### Riscos Médios (RPN entre 100 e 180)

- F03, F06, F12, F13, F14, F15, F17, F19, F20, F22, F24, F25, F27, F28, F29

### Riscos Baixos (RPN abaixo de 100)

- F01, F02, F04, F05, F07, F08, F09, F10, F11, F18, F23, F30

---

## Matriz Severidade x Ocorrência

| Severidade \ Ocorrência | Baixa (1-3) | Média (4-6) | Alta (7-10) |
|------------------------|-------------|-------------|-------------|
| Alta (8-10) | F04, F11, F15, F20, F24, F25, F30 | F05, F16, F19, F21, F22, F26, F27, F28 | - |
| Média (5-7) | F01, F02, F10 | F03, F06, F08, F12, F13, F17, F29 | - |
| Baixa (1-4) | - | F07, F18, F23 | - |