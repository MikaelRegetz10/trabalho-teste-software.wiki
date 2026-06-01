## Objetivo

Este documento define o padrão utilizado para documentar os casos de teste do sistema VôLembrar.

---

## Template de Caso de Teste

### Identificação

| Campo | Descrição |
|---------|---------|
| ID | Código único do caso de teste |
| Nome | Nome do caso de teste |
| Técnica | Partição de Equivalência, Valor de Borda ou Tabela de Decisão |
| Tipo | Teste de Aceite ou Controle de Falha |
| Requisito/Falha | Requisito (Rxx) ou Falha (Fxx) relacionada |
| Prioridade | Baixa, Média ou Alta |

---

### Cenário

Descrição resumida do cenário testado.

---

### Pré-condições

Condições necessárias para execução do teste.

---

### Entradas

Dados utilizados durante o teste.

---

### Passos

1. Passo 1
2. Passo 2
3. Passo 3

---

### Resultado Esperado

Descrever o comportamento esperado do sistema.

---

### Critério de Aprovação

Condições para considerar o teste aprovado.

---

# Modelagem

## Partição de Equivalência

- CT-PE-01 Cadastro de Idoso com Dados Válidos
- CT-PE-02 Cadastro de Idoso com Nome Vazio
- CT-PE-03 Cadastro de Familiar com E-mail Válido
- CT-PE-04 Cadastro de Familiar com E-mail Inválido
- CT-PE-05 Criação de Tarefa com Responsável
- CT-PE-06 Criação de Tarefa sem Responsável
- CT-PE-07 Convite Aceito
- CT-PE-08 Convite Não Aceito
- CT-PE-09 Notificação Configurada
- CT-PE-10 Notificação Sem Horário
- CT-PE-11 Atualização em Tempo Real Válida
- CT-PE-12 Atualização Não Sincronizada

## Análise de Valor de Borda

- CT-VB-01 Nome do Idoso com 1 caractere
- CT-VB-02 Nome do Idoso com 100 caracteres
- CT-VB-03 Descrição de Tarefa com limite mínimo
- CT-VB-04 Descrição de Tarefa com limite máximo
- CT-VB-05 Quantidade mínima de familiares
- CT-VB-06 Quantidade máxima de familiares
- CT-VB-07 Data atual da tarefa
- CT-VB-08 Data limite da tarefa
- CT-VB-09 Antecedência mínima de notificação
- CT-VB-10 Antecedência máxima de notificação
- CT-VB-11 Histórico vazio
- CT-VB-12 Histórico no limite máximo

## Tabela de Decisão

- CT-TD-01 Permissão de Edição de Tarefa
- CT-TD-02 Permissão de Exclusão de Tarefa
- CT-TD-03 Aceite de Convite
- CT-TD-04 Criação de Tarefa
- CT-TD-05 Envio de Notificação
- CT-TD-06 Atualização em Tempo Real
- CT-TD-07 Registro no Histórico
- CT-TD-08 Visualização de Agenda
- CT-TD-09 Atribuição de Responsável
- CT-TD-10 Alteração de Responsável
- CT-TD-11 Remoção de Familiar
- CT-TD-12 Consulta de Histórico

# CT-PE-01 Cadastro de Idoso com Dados Válidos

## Identificação

| Campo | Valor |
|---------|---------|
| ID | CT-PE-01 |
| Técnica | Partição de Equivalência |
| Tipo | Teste de Aceite |
| Requisito | R01 |
| Prioridade | Alta |

## Cenário

Verificar o cadastro de um idoso utilizando dados válidos.

## Pré-condições

Usuário autenticado.

## Entradas

Nome: João Silva

Data de nascimento: 01/01/1945

## Passos

1. Acessar tela de cadastro.
2. Informar dados válidos.
3. Salvar cadastro.

## Resultado Esperado

O sistema deve cadastrar o idoso com sucesso.

## Critério de Aprovação

Cadastro salvo sem erros.

# CT-VB-01 Nome do Idoso com 1 Caractere

## Identificação

| Campo | Valor |
|---------|---------|
| ID | CT-VB-01 |
| Técnica | Valor de Borda |
| Tipo | Teste de Aceite |
| Requisito | R01 |
| Prioridade | Média |

## Cenário

Validar o limite mínimo permitido para o campo nome.

## Pré-condições

Usuário autenticado.

## Entradas

Nome: A

## Passos

1. Acessar cadastro de idoso.
2. Informar nome com 1 caractere.
3. Salvar cadastro.

## Resultado Esperado

O sistema deve aceitar o cadastro caso o limite mínimo seja 1 caractere.

## Critério de Aprovação

Cadastro realizado com sucesso.

# CT-TD-01 Permissão de Edição de Tarefa

## Identificação

| Campo | Valor |
|---------|---------|
| ID | CT-TD-01 |
| Técnica | Tabela de Decisão |
| Tipo | Controle de Falha |
| Falha Relacionada | F19 |
| Prioridade | Alta |

## Regras de Negócio

RN08 - Apenas o criador da tarefa ou administrador pode editá-la.

## Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 |
|-----------|----------|----------|----------|
| É criador da tarefa? | Sim | Não | Não |
| É administrador? | Não | Sim | Não |
| Permitir edição? | Sim | Sim | Não |

## Resultado Esperado

O sistema deve permitir edição apenas nas regras 1 e 2.

## Critério de Aprovação

O usuário sem permissão deve receber mensagem de acesso negado.

