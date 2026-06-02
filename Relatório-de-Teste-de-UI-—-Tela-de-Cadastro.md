# Relatório de Teste de Interface — Tela de Cadastro

## Ambiente de Testes
| Item              | Valor                         |
|-------------------|-------------------------------|
| Ferramenta        | Robot Framework + SeleniumLibrary |
| Navegador         | Google Chrome                 |
| Ambiente          | Local (localhost)             |
| URL               | http://localhost:3000/cadastro|
| Data de execução  | 01/06/2026                    |

## Comando de execução utilizado
```bash
robot tests/ui/cadastro.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado             | Resultado Obtido               | Status      |
|---------------|-------------------------------|-------------------------------|-------------|
| CT01          | Cadastro realizado com sucesso| Cadastro realizado com sucesso| ✅ Aprovado |
| CT02          | Nome obrigatório               | Nome obrigatório               | ✅ Aprovado |
| CT03          | E-mail inválido                | E-mail inválido                | ✅ Aprovado |
| CT04          | Senha inválida                 | Senha inválida                 | ✅ Aprovado |
| CT05          | Senhas não conferem            | Senhas não conferem            | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo      | Descrição                            | Link                                      |
|--------------|--------------------------------------|-------------------------------------------|
| report.html  | Resumo executivo da execução         | [Abrir report.html](../tests/ui/results/cadastro/report.html) |
| log.html     | Log detalhado da execução            | [Abrir log.html](../tests/ui/results/cadastro/log.html)       |
| output.xml   | Resultado bruto da execução          | [Abrir output.xml](../tests/ui/results/cadastro/output.xml)   |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão
Os testes automatizados da tela de cadastro cobriram todas as regras da tabela de decisão. O sistema apresentou comportamento correto em todos os cenários, rejeitando adequadamente entradas inválidas e concluindo o cadastro quando os dados são válidos.


========================================================
## PERGUNTA 12 — Modelagem do 2º Teste de UI
## Nome da página Wiki: Modelagem do Teste de UI — Tela de Login
========================================================

# Modelagem do Teste de Interface — Tela de Login

## Técnica Aplicada: Particionamento de Equivalência

### Interface testada
Tela de login do VôLembrar com campos: E-mail e Senha, e botão "Entrar".

---

### Partições de Equivalência — Campo: E-mail

| Índice | Partição          | Descrição                          | Resultado Esperado         |
|--------|-------------------|------------------------------------|----------------------------|
| P1     | E-mail válido cadastrado  | Formato correto e existente no sistema | Login realizado        |
| P2     | E-mail não cadastrado     | Formato correto mas inexistente    | Usuário não encontrado     |
| P3     | E-mail em branco          | Campo vazio                        | Campo obrigatório          |

### Partições de Equivalência — Campo: Senha

| Índice | Partição          | Descrição                          | Resultado Esperado         |
|--------|-------------------|------------------------------------|----------------------------|
| P4     | Senha correta     | Senha correspondente ao e-mail     | Login realizado            |
| P5     | Senha incorreta   | Senha errada para o e-mail         | Senha incorreta            |
| P6     | Senha em branco   | Campo vazio                        | Campo obrigatório          |

---

### Casos de Teste Derivados

**CT01 — Login com credenciais válidas (P1 + P4)**

| Campo  | Valor           |
|--------|-----------------|
| E-mail | maria@email.com |
| Senha  | senha123        |

Resultado esperado: `Login realizado com sucesso`

---

**CT02 — E-mail não cadastrado (P2)**

| Campo  | Valor                  |
|--------|------------------------|
| E-mail | desconhecido@email.com |
| Senha  | senha123               |

Resultado esperado: `Usuário não encontrado`

---

**CT03 — Senha incorreta (P5)**

| Campo  | Valor           |
|--------|-----------------|
| E-mail | maria@email.com |
| Senha  | errada999       |

Resultado esperado: `Senha incorreta`

---

**CT04 — E-mail em branco (P3)**

| Campo  | Valor    |
|--------|----------|
| E-mail | (vazio)  |
| Senha  | senha123 |

Resultado esperado: `Campo obrigatório`