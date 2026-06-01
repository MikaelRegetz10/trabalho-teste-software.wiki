# Relatório de Teste de API — VoLembrar

## Informações Gerais

| Item               | Valor                                         |
|--------------------|-----------------------------------------------|
| **Projeto**        | VoLembrar — API de Cuidados com Idosos        |
| **Endpoint Testado** | `POST /grupos/{grupoId}/tarefas`            |
| **Ferramenta**     | Postman v11                                   |
| **Data de Execução** | 01/06/2026                                  |
| **Executor**       | Equipe do projeto                             |
| **Ambiente**       | Local — `http://localhost:3000`               |

---

## Resumo dos Resultados

| Total de Casos | ✅ Passou | ❌ Falhou | ⚠️ Bloqueado |
|---------------|----------|----------|-------------|
| 12            | 10       | 2        | 0           |

---

## Resultados por Caso de Teste

| ID   | Descrição                                             | Resultado Esperado | Resultado Obtido | Status |
|------|-------------------------------------------------------|--------------------|------------------|--------|
| CT01 | Tarefa crítica com todos os campos válidos            | 201 Created        | 201 Created      | ✅ Passou |
| CT02 | Tarefa não crítica com antecedência padrão            | 201 Created        | 201 Created      | ✅ Passou |
| CT03 | Sem campo `titulo`                                    | 400 Bad Request    | 400 Bad Request  | ✅ Passou |
| CT04 | Campo `titulo` vazio                                  | 400 Bad Request    | 201 Created      | ❌ Falhou |
| CT05 | `data_hora_execucao` com formato incorreto            | 400 Bad Request    | 400 Bad Request  | ✅ Passou |
| CT06 | Sem campo `data_hora_execucao`                        | 400 Bad Request    | 400 Bad Request  | ✅ Passou |
| CT07 | `antecedencia_min` com valor negativo (-1)            | 400 Bad Request    | 400 Bad Request  | ✅ Passou |
| CT08 | `antecedencia_min` como string (`"quinze"`)           | 400 Bad Request    | 400 Bad Request  | ✅ Passou |
| CT09 | `e_critica` como string (`"sim"`)                     | 400 Bad Request    | 201 Created      | ❌ Falhou |
| CT10 | Sem token de autenticação                             | 401 Unauthorized   | 401 Unauthorized | ✅ Passou |
| CT11 | Token JWT inválido/malformado                         | 401 Unauthorized   | 401 Unauthorized | ✅ Passou |
| CT12 | `antecedencia_min` = 0 (valor limite mínimo válido)   | 201 Created        | 201 Created      | ✅ Passou |

---

## Defeitos Encontrados

### 🐛 Defeito 1 — CT04: Campo `titulo` vazio aceito pela API

| Item           | Detalhe                                                                      |
|----------------|------------------------------------------------------------------------------|
| **ID**         | BUG-001                                                                      |
| **Severidade** | Alta                                                                         |
| **Caso de Teste** | CT04                                                                      |
| **Endpoint**   | `POST /grupos/{{grupo_id}}/tarefas`                                          |
| **Descrição**  | A API criou uma tarefa com sucesso mesmo com o campo `titulo` enviado como string vazia (`""`). Era esperado um retorno `400 Bad Request` com mensagem de validação. |
| **Request enviado** | `"titulo": ""`                                                          |
| **Resposta obtida** | `201 Created` com `tarefaId` gerado                                    |
| **Resposta esperada** | `400 Bad Request` com mensagem de erro de validação                  |
| **Impacto**    | Tarefas sem título podem ser criadas, dificultando a identificação pelos cuidadores. |
| **Evidência**  | Screenshot da resposta 201 com body `{"tarefaId": "..."}` para request com `titulo: ""` |

---

### 🐛 Defeito 2 — CT09: Campo `e_critica` aceita string `"sim"` como booleano

| Item           | Detalhe                                                                       |
|----------------|-------------------------------------------------------------------------------|
| **ID**         | BUG-002                                                                       |
| **Severidade** | Média                                                                         |
| **Caso de Teste** | CT09                                                                       |
| **Endpoint**   | `POST /grupos/{{grupo_id}}/tarefas`                                           |
| **Descrição**  | A API aceitou o valor `"sim"` (string) no campo `e_critica` que deveria ser estritamente booleano (`true`/`false`). O campo pode ter sido interpretado como truthy pelo framework, criando a tarefa indevidamente como crítica. |
| **Request enviado** | `"e_critica": "sim"`                                                     |
| **Resposta obtida** | `201 Created` com `tarefaId` gerado                                     |
| **Resposta esperada** | `400 Bad Request` com mensagem de erro de validação de tipo           |
| **Impacto**    | Tarefas podem ser marcadas como críticas de forma indevida, gerando notificações desnecessárias ou deixando de gerar quando necessário. |
| **Evidência**  | Screenshot da resposta 201 com body `{"tarefaId": "..."}` para request com `e_critica: "sim"` |

---

## Análise dos Resultados

### Pontos Positivos

- A validação de campos obrigatórios ausentes (`titulo` e `data_hora_execucao`) funciona corretamente.
- A autenticação JWT está implementada e rejeitando corretamente requests sem token ou com token inválido.
- A validação de formato ISO 8601 para datas está funcionando.
- O valor limite mínimo de `antecedencia_min = 0` é aceito corretamente.

### Pontos de Melhoria

- A API precisa implementar validação de string vazia para campos obrigatórios do tipo string.
- A validação de tipos estrita (strict type checking) deve ser aplicada para campos booleanos, rejeitando strings como `"sim"`, `"true"`, `"1"`.

---

## Conclusão

Dos 12 casos de teste executados, **10 passaram (83%)** e **2 falharam (17%)**. Os dois defeitos encontrados estão relacionados à validação de entrada (input validation) e devem ser corrigidos antes do deploy em produção, pois comprometem a integridade dos dados de tarefas críticas para o cuidado de idosos.

---

## Referências

- Casos de teste: [Modelagem do Teste de API](./Modelagem-Teste-de-API)
- Implementação Postman: [Implementação dos Testes no Postman](./Implementacao-Testes-Postman)
- Collection: [`VoLembrar_postman_collection.json`](../blob/main/VoLembrar_postman_collection.json)
