# Relatório de Teste de Interface de Usuário — 2º Teste: Atualização de Status da Tarefa

## Informações Gerais

| Item                  | Valor                                          |
|-----------------------|------------------------------------------------|
| **Projeto**           | VoLembrar — API de Cuidados com Idosos         |
| **Funcionalidade**    | Atualização de Status da Tarefa                |
| **Ferramenta**        | Robot Framework + SeleniumLibrary              |
| **Navegador**         | Google Chrome (headless)                       |
| **Data de Execução**  | 01/06/2026                                     |
| **Executor**          | Equipe do projeto                              |
| **Ambiente**          | Local — `http://localhost:3000`                |

---

## Resumo dos Resultados

| Total de Casos | ✅ Passou | ❌ Falhou | ⚠️ Bloqueado |
|----------------|----------|----------|-------------|
| 5              | 5        | 0        | 0           |

---

## Resultados por Caso de Teste

| ID       | Descrição                                                  | Resultado Esperado                                               | Resultado Obtido                                                  | Status     |
|----------|------------------------------------------------------------|------------------------------------------------------------------|-------------------------------------------------------------------|------------|
| CT-UI-07 | Acesso à lista de tarefas pendentes                        | Tarefas com status "pendente" listadas na tela do grupo          | Tarefas pendentes listadas corretamente                           | ✅ Passou  |
| CT-UI-08 | Abrir detalhes de uma tarefa existente                     | Informações completas da tarefa visíveis na tela de detalhes     | Tela de detalhes exibiu título, descrição, data e status corretos | ✅ Passou  |
| CT-UI-09 | Marcar tarefa como concluída                               | Status alterado para "concluída"; feedback visual exibido        | Status atualizado e badge "concluída" exibido após confirmação    | ✅ Passou  |
| CT-UI-10 | Verificar se tarefa concluída aparece no histórico         | Tarefa listada na página `/grupos/{id}/historico`                | Tarefa "Dar remédio de pressão" encontrada no histórico           | ✅ Passou  |
| CT-UI-11 | Botão de conclusão indisponível em tarefa já concluída     | Botão "Marcar como Concluída" desabilitado ou não exibido        | Botão identificado como desabilitado (`disabled`) na tela         | ✅ Passou  |

---

## Detalhamento dos Casos Executados

### CT-UI-07 — Lista de tarefas pendentes

**Pré-condição:** Usuário autenticado; grupo "Família Silva" com ao menos uma tarefa pendente criada no ciclo anterior.

**Passos executados:**
1. Login com credenciais válidas.
2. Clique no card do grupo "Família Silva".
3. Verificação de presença do texto "pendente" na página.

**Resultado:** Lista do grupo exibiu as tarefas pendentes corretamente, com o status "pendente" visível nos itens.

---

### CT-UI-08 — Detalhes de uma tarefa existente

**Passos executados:**
1. Clique no item "Dar remédio de pressão" na lista de tarefas.
2. Aguardo de carregamento da tela de detalhes.

**Resultado:** Tela de detalhes carregou e exibiu título, descrição ("1 comprimido de Losartana 50mg com água."), data/hora de execução e status atual.

---

### CT-UI-09 — Marcar tarefa como concluída

**Passos executados:**
1. Na tela de detalhes, clique no botão "Marcar como Concluída".
2. Modal de confirmação exibido; clique em "Confirmar".
3. Verificação do status na tela.

**Resultado:** Status da tarefa foi atualizado para "concluída". Badge com indicador visual de conclusão foi exibido na tela de detalhes dentro do timeout esperado.

---

### CT-UI-10 — Tarefa concluída no histórico

**Passos executados:**
1. A partir da tela do grupo, navegação para a rota `/historico`.
2. Verificação da presença da tarefa "Dar remédio de pressão" na listagem.

**Resultado:** A tarefa concluída foi encontrada corretamente na página de histórico do grupo.

---

### CT-UI-11 — Botão indisponível para tarefa já concluída

**Passos executados:**
1. Reabertura da tarefa "Dar remédio de pressão" (já concluída).
2. Verificação do estado do botão "Marcar como Concluída".

**Resultado:** O botão foi identificado com atributo `disabled`. Nenhuma ação pode ser disparada, prevenindo dupla conclusão de tarefa.

---

## Análise dos Resultados

Todos os 5 casos do segundo teste de interface foram executados com sucesso. Os principais pontos verificados foram:

- O fluxo de atualização de status segue corretamente o ciclo: pendente → confirmação → concluída.
- O histórico de tarefas reflete o estado atualizado sem necessidade de recarregamento manual.
- A interface previne corretamente a re-conclusão de tarefas já encerradas por meio do estado `disabled` no botão de ação.

---

## Conclusão

O segundo teste de interface executou **5 de 5 casos com sucesso (100%)**. Não foram identificados defeitos de interface neste ciclo de testes. O fluxo de atualização de status está funcional e o comportamento dos estados da tarefa na interface está consistente com os requisitos da modelagem.

---

## Referências

- Scripts de automação: [`tests_ui_volembrar.robot`](../blob/main/tests_ui_volembrar.robot)
- Modelagem do teste: [Modelagem do Teste de Interface de Usuário](./Modelagem-Teste-UI)
- Relatório do 1º teste de UI: [Relatório Teste UI 01](./Relatorio-Teste-UI-01)
