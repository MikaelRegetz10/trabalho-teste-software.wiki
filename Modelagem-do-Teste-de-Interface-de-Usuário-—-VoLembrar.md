# Modelagem do Teste de Interface de Usuário — VoLembrar

## Visão Geral

Esta página documenta a modelagem dos testes de interface de usuário (UI) para o aplicativo **VoLembrar**, utilizando **Robot Framework + Selenium**. Os testes cobrem os fluxos de criação e visualização de tarefas de cuidado.

---

## Técnica de Modelagem Aplicada: Casos de Uso / Fluxo de Cenários (BDD-like)

A técnica escolhida é baseada em **Casos de Uso com fluxos principais e alternativos**, descrevendo o comportamento esperado da interface em linguagem natural estruturada (no estilo Gherkin/BDD). Essa abordagem é adequada para testes de UI pois:

- Descreve o comportamento do sistema do ponto de vista do usuário.
- Facilita a mapeamento para scripts de automação no Robot Framework.
- Cobre tanto o **caminho feliz** quanto os **fluxos de exceção** visíveis na interface.

---

## Funcionalidade Testada: Criação de Tarefa pelo Aplicativo

### Descrição do Fluxo

O cuidador acessa o grupo familiar, navega para a seção de tarefas e cria uma nova tarefa para o idoso, informando título, descrição, data/hora e se é crítica.

---

## Primeiro Teste de Interface — Criação de Tarefa com Sucesso

### Modelagem (Caso de Uso)

**Ator:** Cuidador autenticado  
**Pré-condição:** Usuário está logado e pertence a um grupo com idoso cadastrado  
**Pós-condição:** Nova tarefa aparece na lista de tarefas do grupo

#### Fluxo Principal

| Passo | Ação do Usuário                          | Resultado Esperado na Interface                        |
|-------|------------------------------------------|--------------------------------------------------------|
| 1     | Acessa a tela de login                   | Formulário de login exibido                            |
| 2     | Informa email e senha válidos            | Campos preenchidos                                     |
| 3     | Clica em "Entrar"                        | Redireciona para tela principal / dashboard            |
| 4     | Seleciona o grupo "Família Silva"        | Tela do grupo exibida com lista de tarefas             |
| 5     | Clica em "Nova Tarefa"                   | Formulário de criação de tarefa aberto                 |
| 6     | Preenche o campo "Título" com texto válido | Campo aceita o valor                                 |
| 7     | Preenche "Descrição"                     | Campo aceita o valor                                   |
| 8     | Seleciona data e hora de execução        | Data/hora selecionada no seletor                       |
| 9     | Marca a tarefa como "Crítica"            | Checkbox/toggle ativado                                |
| 10    | Define antecedência de notificação (15 min) | Campo aceita o valor                                |
| 11    | Clica em "Salvar" / "Criar Tarefa"       | Mensagem de sucesso exibida; tarefa aparece na lista   |

#### Fluxo Alternativo A — Título em Branco

| Passo | Ação do Usuário          | Resultado Esperado na Interface                              |
|-------|--------------------------|--------------------------------------------------------------|
| 6A    | Deixa o campo Título vazio | Campo fica vazio                                           |
| 11A   | Clica em "Salvar"        | Mensagem de erro "Título é obrigatório" exibida; tarefa NÃO criada |

#### Fluxo Alternativo B — Sessão Expirada

| Passo | Ação do Usuário     | Resultado Esperado na Interface                               |
|-------|---------------------|---------------------------------------------------------------|
| 5B    | Token JWT expirou   | Ao tentar criar tarefa, exibe mensagem de sessão expirada     |
| 6B    | —                   | Usuário redirecionado para tela de login                      |

---

## Casos de Teste de Interface — Primeiro Teste

| ID     | Descrição                                     | Resultado Esperado                                         |
|--------|-----------------------------------------------|------------------------------------------------------------|
| CT-UI-01 | Login com credenciais válidas              | Dashboard carregado; nome do usuário visível               |
| CT-UI-02 | Acesso ao grupo e exibição da lista de tarefas | Tarefas do grupo listadas na tela                      |
| CT-UI-03 | Criação de tarefa com todos os campos válidos | Mensagem de sucesso; tarefa aparece na lista            |
| CT-UI-04 | Tentativa de criar tarefa sem título         | Mensagem de erro "Título é obrigatório" visível            |
| CT-UI-05 | Tentativa de criar tarefa sem data/hora      | Mensagem de erro de campo obrigatório visível              |
| CT-UI-06 | Verificar exibição de tarefa crítica na lista | Indicador visual de criticidade (ex: ícone/cor vermelha) |

---

## Segundo Teste de Interface — Atualização de Status da Tarefa

### Descrição do Fluxo

O cuidador acessa uma tarefa existente e marca como concluída.

#### Fluxo Principal

| Passo | Ação do Usuário                          | Resultado Esperado na Interface                          |
|-------|------------------------------------------|----------------------------------------------------------|
| 1     | Faz login e acessa o grupo               | Dashboard do grupo exibido                               |
| 2     | Localiza uma tarefa pendente na lista    | Tarefa visível com status "pendente"                     |
| 3     | Clica na tarefa para abrir detalhes      | Tela de detalhes da tarefa aberta                        |
| 4     | Clica em "Marcar como Concluída"         | Botão ativado                                            |
| 5     | Confirma a ação                          | Status atualizado para "concluída"; indicador visual alterado |
| 6     | Retorna para a lista de tarefas          | Tarefa aparece com status "concluída" ou movida para histórico |

#### Fluxo Alternativo — Tarefa já Concluída

| Passo | Ação do Usuário                    | Resultado Esperado na Interface                            |
|-------|------------------------------------|------------------------------------------------------------|
| 4A    | Tarefa já está com status concluída | Botão "Marcar como Concluída" desabilitado ou não exibido |

---

## Casos de Teste de Interface — Segundo Teste

| ID      | Descrição                                           | Resultado Esperado                                         |
|---------|-----------------------------------------------------|------------------------------------------------------------|
| CT-UI-07 | Acesso à lista de tarefas pendentes              | Tarefas pendentes listadas                                  |
| CT-UI-08 | Abrir detalhes de uma tarefa existente           | Informações completas da tarefa visíveis                   |
| CT-UI-09 | Marcar tarefa como concluída                     | Status alterado para "concluída"; feedback visual exibido  |
| CT-UI-10 | Verificar se tarefa concluída aparece no histórico | Tarefa listada em `/grupos/{id}/historico`               |
| CT-UI-11 | Botão de conclusão indisponível em tarefa já concluída | Botão desabilitado ou oculto                         |

---

## Mapeamento para Robot Framework

As palavras-chave do Robot Framework mapeiam diretamente para os passos acima. Exemplo:

```robot
*** Test Cases ***
CT-UI-03 Criar Tarefa Com Campos Válidos
    [Documentation]    Cria uma tarefa com todos os campos obrigatórios preenchidos corretamente
    Fazer Login     carlos@email.com    senhaSegura123
    Acessar Grupo   Família Silva
    Clicar Em Nova Tarefa
    Preencher Formulario De Tarefa
    ...    titulo=Dar remédio de pressão
    ...    data_hora=2026-06-01T08:00:00
    ...    critica=True
    ...    antecedencia=15
    Salvar Tarefa
    Verificar Mensagem De Sucesso
    Verificar Tarefa Na Lista    Dar remédio de pressão
```

---

## Referências

- Scripts de automação: ver página [Scripts Robot Framework](./Scripts-Robot-Framework)
- Relatório do 1º teste: [Relatório Teste UI 01](./Relatorio-Teste-UI-01)
- Relatório do 2º teste: [Relatório Teste UI 02](./Relatorio-Teste-UI-02)
