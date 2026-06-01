## Objetivo
Esta página apresenta os casos de teste baseados na técnica de Tabela de Decisão, avaliando regras de negócio complexas e combinações de condições lógicas no sistema VôLembrar.

---

# Controle de Tarefas

## CT-TD-01 Edição de Tarefa

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-01 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite / Negócio |
| **Requisito** | R06 (Controle de Tarefas) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário é o criador ou Administrador do grupo? | Sim | Não | Sim |
| A tarefa possui data/hora futura? | Sim | Sim | Não |
| **Ações (Resultados)** | | | |
| **Permitir alteração dos dados?** | **Sim** | **Não** | **Não** |
| **Exibir mensagem de erro / bloqueio?** | **Não** | **Sim** | **Sim** |

### Cenário
Verificar as permissões e regras temporais ao tentar editar uma tarefa existente.

### Pré-condições
* Tarefa cadastrada no sistema.

### Passos
1. Tentar editar a tarefa simulando cada uma das regras da matriz acima.
2. Salvar as alterações e validar a resposta do sistema.

---

## CT-TD-02 Exclusão de Tarefa

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-02 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite / Negócio |
| **Requisito** | R06 (Controle de Tarefas) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário possui perfil de Administrador? | Sim | Não | Não |
| Usuário é o criador direto da tarefa? | Irrelevante | Sim | Não |
| **Ações (Resultados)** | | | |
| **Excluir a tarefa do calendário?** | **Sim** | **Sim** | **Não** |
| **Exibir alerta de "Acesso Negado"?** | **Não** | **Não** | **Sim** |

### Cenário
Avaliar a segurança na deleção de registros por diferentes papéis de usuários.

---

# Convites

## CT-TD-03 Aceite de Convite Familiar

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-03 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R02 (Convites) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Token do convite é válido/ativo? | Sim | Não | Sim |
| O e-mail aceito é o mesmo do convite? | Sim | Irrelevante | Não |
| **Ações (Resultados)** | | | |
| **Vincular usuário ao Grupo Familiar?** | **Sim** | **Não** | **Não** |
| **Exibir erro "Convite Inválido"?** | **Não** | **Sim** | **Sim** |

### Cenário
Validar o fluxo de segurança quando um familiar clica no link de convite recebido por e-mail.

---

## CT-TD-04 Criação de Tarefa após Convite

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-04 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R02 / R06 |
| **Prioridade** | Média |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário aceitou o convite do grupo? | Sim | Não (Pendente) | Sim |
| Administrador deu permissão de escrita? | Sim | Irrelevante | Não (Apenas Leitura) |
| **Ações (Resultados)** | | | |
| **Habilitar botão "Nova Tarefa"?** | **Sim** | **Não** | **Não** |

### Cenário
Controlar as ações de novos membros que entram na conta compartilhada de gerenciamento do idoso.

---

# Notificações

## CT-TD-05 Envio de Notificação

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-05 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R07 (Notificações) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Notificações globais ativadas no app? | Sim | Não | Sim |
| Alerta específico da tarefa está ligado? | Sim | Irrelevante | Não |
| Dispositivo do cuidador está online? | Sim | Irrelevante | Sim |
| **Ações (Resultados)** | | | |
| **Enviar Push Notification imediatamente?** | **Sim** | **Não** | **Não** |
| **Reter na fila / não enviar?** | **Não** | **Sim** | **Sim** |

### Cenário
Mapear o comportamento do motor de notificações com base nas preferências do usuário.

---

## CT-TD-06 Reenvio de Notificação (Tarefas Críticas)

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-06 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R07 (Notificações) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| A tarefa é classificada como crítica (Remédio)? | Sim | Não | Sim |
| O cuidador marcou como "Concluída"? | Não | Não | Sim |
| Passaram-se 10 minutos do horário fixado? | Sim | Sim | Sim |
| **Ações (Resultados)** | | | |
| **Disparar Alerta de Reenvio (Insistência)?** | **Sim** | **Não** | **Não** |

### Cenário
Garantir o reenvio de alertas persistentes para rotinas vitais do idoso que ainda não foram checadas.

---

# Histórico de Atividades

## CT-TD-07 Registro de Histórico

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-07 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Negócio |
| **Requisito** | R11 (Histórico) |
| **Prioridade** | Média |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Estado final da tarefa foi alterado? | Sim | Não | Sim |
| A alteração foi salva com sucesso no banco? | Sim | Irrelevante | Não (Erro de rede) |
| **Ações (Resultados)** | | | |
| **Gerar linha de log no Histórico do Idoso?** | **Sim** | **Não** | **Não** |

### Cenário
Verificar em quais gatilhos operacionais o sistema grava auditoria automática na timeline histórica.

---

## CT-TD-08 Consulta de Histórico com Filtros

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-08 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R11 (Histórico) |
| **Prioridade** | Média |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Filtro de período selecionado é válido? | Sim | Não | Sim |
| Existem eventos na categoria selecionada? | Sim | Sim | Não |
| **Ações (Resultados)** | | | |
| **Exibir listagem filtrada de registros?** | **Sim** | **Não** | **Não** |
| **Exibir mensagem "Nenhum resultado"?** | **Não** | **Não** | **Sim** |
| **Exibir alerta "Intervalo de datas inválido"?**| **Não** | **Sim** | **Não** |

### Cenário
Validar o comportamento da consulta estruturada do histórico sob parâmetros combinados.

---

# Responsabilidades

## CT-TD-09 Atribuição de Responsável

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-09 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 (Responsabilidades) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário atribuído está ativo no grupo? | Sim | Não | Sim |
| Horário da tarefa conflita com outra delegação?| Não | Irrelevante | Sim |
| **Ações (Resultados)** | | | |
| **Salvar atribuição sem avisos?** | **Sim** | **Não** | **Não** |
| **Salvar, mas emitir aviso de conflito de agenda?**|**Não**| **Não** | **Sim** |
| **Rejeitar atribuição imediatamente?** | **Não** | **Sim** | **Não** |

### Cenário
Análise de regras de atribuição de tarefas a cuidadores ou familiares específicos.

---

## CT-TD-10 Alteração de Responsável

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-10 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R06 (Responsabilidades) |
| **Prioridade** | Média |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| A tarefa já foi concluída/passada? | Não | Sim | Não |
| Novo responsável aceitou fazer parte do grupo?| Sim | Irrelevante | Não |
| **Ações (Resultados)** | | | |
| **Permitir a troca de responsável?** | **Sim** | **Não** | **Não** |

### Cenário
Testar a transferência de custódia e responsabilidade sobre uma tarefa ativa.

---

# Atualização do Sistema

## CT-TD-11 Sincronização da Atualização de Agenda

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-11 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite / Desempenho |
| **Requisito** | R09 (Sincronização) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Conexão WebSocket ativa em ambos os apps? | Sim | Não (App B Offline) | Não (App A Offline) |
| Modificação realizada com sucesso na Nuvem? | Sim | Sim | Não |
| **Ações (Resultados)** | | | |
| **Atualização em tempo real na tela do App B?**| **Sim** | **Não** | **Não** |
| **Sincronizar em lote assim que internet voltar?**|**Não** | **Sim** | **Sim** |

### Cenário
Verificar a propagação de atualizações de novos eventos inseridos no calendário.

---

## CT-TD-12 Atualização de Conclusão de Atividade

### Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | CT-TD-12 |
| **Técnica** | Tabela de Decisão |
| **Tipo** | Teste de Aceite |
| **Requisito** | R09 (Sincronização) |
| **Prioridade** | Alta |

### Matriz de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| Usuário clicou em "Concluir Tarefa"? | Sim | Sim | Não |
| Tarefa já tinha sido concluída por outro membro?| Não | Sim | Irrelevante |
| **Ações (Resultados)** | | | |
| **Mudar status para Concluída + Guardar Nome?** | **Sim** | **Não** | **Não** |
| **Exibir: "Esta tarefa já foi realizada por X"?**| **Não** | **Sim** | **Não** |

### Cenário
Prevenir ações duplicadas concorrentes (ex: dois cuidadores aplicando a mesma dose de remédio por falta de sincronismo).

```