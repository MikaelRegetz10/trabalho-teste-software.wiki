## Objetivo

Esta matriz de rastreabilidade tem como objetivo acompanhar a relação entre requisitos, modos de falha e testes do sistema **VôLembrar**, permitindo verificar a cobertura dos testes e o estado de implementação e validação das funcionalidades e controles de risco.

---

## Legenda dos Estados

| Código | Descrição |
|---------|-----------|
| P | Pendente |
| C | Em Construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se Aplica |

---

# Requisitos

| Código | Requisito |
|----------|----------|
| R01 | Cadastro de Idosos |
| R02 | Cadastro de Familiares |
| R03 | Agenda Compartilhada |
| R04 | Atribuição de Responsabilidades |
| R05 | Sistema de Notificações |
| R06 | Associação Obrigatória ao Idoso |
| R07 | Convite e Aceite de Familiares |
| R08 | Controle de Alteração de Tarefas |
| R09 | Notificações Antecipadas |
| R10 | Atualização em Tempo Real |

---

# Testes de Aceite

## Cadastro de Idosos

| Código | Descrição |
|----------|----------|
| T01 | Cadastrar idoso com dados válidos |
| T02 | Editar cadastro de idoso |
| T03 | Excluir cadastro de idoso |
| T04 | Consultar cadastro de idoso |
| T05 | Validar campos obrigatórios |

## Cadastro de Familiares

| Código | Descrição |
|----------|----------|
| T06 | Cadastrar familiar |
| T07 | Enviar convite |
| T08 | Aceitar convite |
| T09 | Remover familiar |
| T10 | Consultar familiares vinculados |

## Agenda Compartilhada

| Código | Descrição |
|----------|----------|
| T11 | Criar tarefa |
| T12 | Editar tarefa |
| T13 | Excluir tarefa |
| T14 | Visualizar agenda |
| T15 | Filtrar tarefas |

## Responsabilidades

| Código | Descrição |
|----------|----------|
| T16 | Atribuir responsável |
| T17 | Alterar responsável |
| T18 | Consultar responsável |
| T19 | Marcar tarefa concluída |
| T20 | Consultar histórico |

## Notificações

| Código | Descrição |
|----------|----------|
| T21 | Receber notificação |
| T22 | Configurar lembrete |
| T23 | Confirmar recebimento |
| T24 | Consultar notificações |
| T25 | Validar antecedência do lembrete |

## Atualização em Tempo Real

| Código | Descrição |
|----------|----------|
| T26 | Atualização após criação |
| T27 | Atualização após edição |
| T28 | Atualização após exclusão |
| T29 | Atualização após conclusão |
| T30 | Sincronização entre usuários |

---

# Testes de Controle de Falha

| Código | Modo de Falha |
|---------|---------------|
| TF01 | F01 |
| TF02 | F02 |
| TF03 | F03 |
| TF04 | F04 |
| TF05 | F05 |
| TF06 | F06 |
| TF07 | F07 |
| TF08 | F08 |
| TF09 | F09 |
| TF10 | F10 |
| TF11 | F11 |
| TF12 | F12 |
| TF13 | F13 |
| TF14 | F14 |
| TF15 | F15 |
| TF16 | F16 |
| TF17 | F17 |
| TF18 | F18 |
| TF19 | F19 |
| TF20 | F20 |
| TF21 | F21 |
| TF22 | F22 |
| TF23 | F23 |
| TF24 | F24 |
| TF25 | F25 |
| TF26 | F26 |
| TF27 | F27 |
| TF28 | F28 |
| TF29 | F29 |
| TF30 | F30 |

---

# Matriz de Rastreabilidade dos Requisitos

| Teste | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 |
|---------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T01 | A | - | - | - | - | - | - | - | - | - |
| T02 | A | - | - | - | - | - | - | - | - | - |
| T03 | A | - | - | - | - | - | - | - | - | - |
| T04 | A | - | - | - | - | - | - | - | - | - |
| T05 | A | - | - | - | - | - | - | - | - | - |
| T06 | - | A | - | - | - | - | - | - | - | - |
| T07 | - | A | - | - | - | - | A | - | - | - |
| T08 | - | A | - | - | - | - | A | - | - | - |
| T09 | - | A | - | - | - | - | - | - | - | - |
| T10 | - | A | - | - | - | - | - | - | - | - |
| T11 | - | - | A | - | - | A | - | - | - | - |
| T12 | - | - | A | - | - | - | - | A | - | - |
| T13 | - | - | A | - | - | - | - | A | - | - |
| T14 | - | - | A | - | - | - | - | - | - | - |
| T15 | - | - | A | - | - | - | - | - | - | - |
| T16 | - | - | - | A | - | - | - | - | - | - |
| T17 | - | - | - | A | - | - | - | - | - | - |
| T18 | - | - | - | A | - | - | - | - | - | - |
| T19 | - | - | - | A | - | - | - | - | - | - |
| T20 | - | - | - | A | - | - | - | - | - | - |
| T21 | - | - | - | - | A | - | - | - | A | - |
| T22 | - | - | - | - | A | - | - | - | A | - |
| T23 | - | - | - | - | A | - | - | - | A | - |
| T24 | - | - | - | - | A | - | - | - | - | - |
| T25 | - | - | - | - | A | - | - | - | A | - |
| T26 | - | - | - | - | - | - | - | - | - | A |
| T27 | - | - | - | - | - | - | - | - | - | A |
| T28 | - | - | - | - | - | - | - | - | - | A |
| T29 | - | - | - | - | - | - | - | - | - | A |
| T30 | - | - | - | - | - | - | - | - | - | A |

---

# Matriz de Rastreabilidade dos Modos de Falha

| Teste | F01 | F02 | F03 | F04 | F05 | F06 | F07 | F08 | F09 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25 | F26 | F27 | F28 | F29 | F30 |
|---------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| TF01 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF02 | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF03 | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF04 | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF05 | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF06 | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF07 | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF08 | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF09 | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF10 | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF11 | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF12 | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF13 | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF14 | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF15 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF16 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF17 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| TF18 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| TF19 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| TF20 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| TF21 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| TF22 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| TF23 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - | - |
| TF24 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - | - |
| TF25 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - | - |
| TF26 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - | - |
| TF27 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - | - |
| TF28 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - | - |
| TF29 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A | - |
| TF30 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | A |
