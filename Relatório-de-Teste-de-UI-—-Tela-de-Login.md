# Relatório de Teste de Interface — Tela de Login

## Ambiente de Testes
| Item              | Valor                              |
|-------------------|------------------------------------|
| Ferramenta        | Robot Framework + SeleniumLibrary  |
| Navegador         | Google Chrome                      |
| Ambiente          | Local (localhost)                  |
| URL               | http://localhost:3000/login        |
| Data de execução  | 01/06/2026                         |

## Comando de execução utilizado
```bash
robot tests/ui/login.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado           | Resultado Obtido             | Status      |
|---------------|------------------------------|------------------------------|-------------|
| CT01          | Login realizado com sucesso  | Login realizado com sucesso  | ✅ Aprovado |
| CT02          | Usuário não encontrado       | Usuário não encontrado       | ✅ Aprovado |
| CT03          | Senha incorreta              | Senha incorreta              | ✅ Aprovado |
| CT04          | Campo obrigatório            | Campo obrigatório            | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo      | Descrição                            | Link                                   |
|--------------|--------------------------------------|----------------------------------------|
| report.html  | Resumo executivo da execução         | [Abrir report.html](../tests/ui/results/login/report.html) |
| log.html     | Log detalhado da execução            | [Abrir log.html](../tests/ui/results/login/log.html)       |
| output.xml   | Resultado bruto da execução          | [Abrir output.xml](../tests/ui/results/login/output.xml)   |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4               | 4         | 0          |

## Conclusão
Os testes automatizados da tela de login cobriram as principais partições de equivalência. O sistema respondeu corretamente ao fluxo de sucesso, ao e-mail não cadastrado, à senha incorreta e ao campo obrigatório em branco.
