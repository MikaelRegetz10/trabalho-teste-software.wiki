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