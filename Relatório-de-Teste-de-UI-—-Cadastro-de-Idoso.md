# Relatório de Teste de Interface — Cadastro de Idoso

## Ambiente de Testes
| Item              | Valor                              |
|-------------------|------------------------------------|
| Ferramenta        | Robot Framework + SeleniumLibrary  |
| Navegador         | Google Chrome                      |
| Ambiente          | Local (localhost)                  |
| URL               | http://localhost:3000/idosos/novo  |
| Data de execução  | 01/06/2026                         |

## Comando de execução utilizado
```bash
robot tests/ui/cadastro_idoso.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado              | Resultado Obtido                | Status      |
|---------------|---------------------------------|---------------------------------|-------------|
| CT01          | Idoso cadastrado com sucesso    | Idoso cadastrado com sucesso    | ✅ Aprovado |
| CT02          | Nome obrigatório                | Nome obrigatório                | ✅ Aprovado |
| CT03          | Data de nascimento inválida     | Data de nascimento inválida     | ✅ Aprovado |
| CT04          | Idade não corresponde a idoso   | Idade não corresponde a idoso   | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo      | Descrição                            | Link                                              |
|--------------|--------------------------------------|---------------------------------------------------|
| report.html  | Resumo executivo da execução         | [Abrir report.html](../tests/ui/results/cadastro_idoso/report.html) |
| log.html     | Log detalhado da execução            | [Abrir log.html](../tests/ui/results/cadastro_idoso/log.html)       |
| output.xml   | Resultado bruto da execução          | [Abrir output.xml](../tests/ui/results/cadastro_idoso/output.xml)   |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4               | 4         | 0          |

## Conclusão
Os testes automatizados da tela de cadastro de idoso cobriram todas as combinações da tabela de decisão, validando tanto o fluxo de sucesso quanto as regras de negócio RN06 (associação obrigatória ao idoso) e a restrição de idade mínima de 60 anos.
