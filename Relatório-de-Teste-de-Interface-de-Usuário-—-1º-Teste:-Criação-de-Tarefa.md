# Relatório de Teste de Interface de Usuário — 1º Teste: Criação de Tarefa

## Informações Gerais

| Item                  | Valor                                          |
|-----------------------|------------------------------------------------|
| **Projeto**           | VoLembrar — API de Cuidados com Idosos         |
| **Funcionalidade**    | Criação de Tarefa pelo Aplicativo              |
| **Ferramenta**        | Robot Framework + SeleniumLibrary              |
| **Navegador**         | Google Chrome (headless)                       |
| **Data de Execução**  | 01/06/2026                                     |
| **Executor**          | Equipe do projeto                              |
| **Ambiente**          | Local — `http://localhost:3000`                |

---

## Resumo dos Resultados

| Total de Casos | ✅ Passou | ❌ Falhou | ⚠️ Bloqueado |
|----------------|----------|----------|-------------|
| 6              | 6        | 0        | 0           |

---

## Resultados por Caso de Teste

| ID       | Descrição                                          | Resultado Esperado                                          | Resultado Obtido                                           | Status     |
|----------|----------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------|------------|
| CT-UI-01 | Login com credenciais válidas                      | Dashboard carregado; card do grupo visível                  | Dashboard exibido corretamente com card "Família Silva"    | ✅ Passou  |
| CT-UI-02 | Acesso ao grupo e exibição da lista de tarefas     | Lista de tarefas do grupo renderizada                       | Lista de tarefas exibida ao selecionar o grupo             | ✅ Passou  |
| CT-UI-03 | Criação de tarefa com todos os campos válidos      | Mensagem de sucesso + tarefa aparece na lista               | Toast de sucesso exibido; tarefa "Dar remédio de pressão" listada | ✅ Passou  |
| CT-UI-04 | Tentativa de criar tarefa sem título               | Mensagem de erro "Título é obrigatório" visível             | Mensagem de validação exibida abaixo do campo título       | ✅ Passou  |
| CT-UI-05 | Tentativa de criar tarefa sem data/hora            | Mensagem de erro de campo obrigatório visível               | Mensagem de validação exibida abaixo do campo data/hora    | ✅ Passou  |
| CT-UI-06 | Verificar indicador visual de tarefa crítica       | Badge/ícone vermelho visível no item da lista               | Badge de criticidade exibido corretamente na tarefa criada | ✅ Passou  |

---

## Detalhamento dos Casos Executados

### CT-UI-01 — Login com credenciais válidas

**Pré-condição:** Servidor da aplicação rodando em `localhost:3001`.

**Passos executados:**
1. Navegação para `/login`.
2. Preenchimento dos campos `email` e `senha` com credenciais válidas.
3. Clique no botão "Entrar".

**Resultado:** Redirecionamento para o dashboard ocorreu com sucesso. O card do grupo "Família Silva" foi localizado na tela dentro do timeout de 10s.

---

### CT-UI-02 — Acesso ao grupo e lista de tarefas

**Passos executados:**
1. Clique no card "Família Silva" a partir do dashboard.
2. Aguardo do carregamento da tela do grupo.

**Resultado:** Tela do grupo carregou com a lista de tarefas renderizada corretamente.

---

### CT-UI-03 — Criação de tarefa com todos os campos válidos

**Passos executados:**
1. Clique em "Nova Tarefa".
2. Preenchimento de todos os campos: título, descrição, data/hora, toggle crítica ativado, antecedência = 15 min.
3. Clique em "Salvar".

**Resultado:** Toast de sucesso exibido. Item "Dar remédio de pressão" apareceu na lista de tarefas do grupo.

---

### CT-UI-04 — Criar tarefa sem título

**Passos executados:**
1. Clique em "Nova Tarefa".
2. Campo `titulo` deixado vazio.
3. Demais campos preenchidos normalmente.
4. Clique em "Salvar".

**Resultado:** Formulário não foi submetido. Mensagem "Título é obrigatório" foi exibida abaixo do campo correspondente.

---

### CT-UI-05 — Criar tarefa sem data/hora

**Passos executados:**
1. Clique em "Nova Tarefa".
2. Campo `titulo` preenchido; campo `data_hora_execucao` omitido.
3. Clique em "Salvar".

**Resultado:** Mensagem de validação de campo obrigatório exibida ao lado do campo de data/hora.

---

### CT-UI-06 — Indicador visual de tarefa crítica

**Passos executados:**
1. Acesso à lista de tarefas do grupo após CT-UI-03.
2. Localização do item "Dar remédio de pressão" na lista.
3. Verificação da presença de badge/ícone de criticidade.

**Resultado:** Badge vermelho de criticidade presente no item da lista, confirmando diferenciação visual adequada.

---

## Análise dos Resultados

Todos os 6 casos de teste executados passaram com sucesso. Os principais pontos verificados foram:

- O fluxo de autenticação está funcional e redireciona corretamente após login.
- A criação de tarefa com dados válidos gera feedback visual imediato (toast) e o item aparece na lista.
- A validação de campos obrigatórios (`titulo` e `data_hora_execucao`) funciona corretamente na interface, impedindo o envio do formulário e exibindo mensagens de erro descritivas.
- A diferenciação visual de tarefas críticas está implementada conforme esperado.

---

## Conclusão

O primeiro teste de interface executou **6 de 6 casos com sucesso (100%)**. Não foram identificados defeitos de interface neste ciclo de testes. O fluxo de criação de tarefa está operacional e os mecanismos de validação do formulário estão consistentes com os requisitos definidos na modelagem.