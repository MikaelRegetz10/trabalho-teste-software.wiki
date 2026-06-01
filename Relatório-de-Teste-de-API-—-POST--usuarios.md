# Relatório de Execução de Testes — POST /usuarios

## Endpoint testado
`POST /usuarios`

## Ambiente de testes
| Item              | Valor                    |
|-------------------|--------------------------|
| Ferramenta        | Postman                  |
| Ambiente          | Local (localhost)        |
| Base URL          | http://localhost:8080    |
| Data de execução  | 01/06/2026               |

---

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos
- **Resultado esperado:** 201 — Usuário cadastrado com sucesso
- **Resultado obtido:** 201 — Usuário cadastrado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Usuário cadastrado com sucesso",
  "dados": {
    "idUsuario": "abc123",
    "nome": "Maria Silva",
    "email": "maria@email.com",
    "dataCriacao": "2026-06-01T10:00:00Z"
  }
}
```

---

### CT02 — E-mail inválido
- **Resultado esperado:** 400 — E-mail inválido
- **Resultado obtido:** 400 — E-mail inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-01T10:01:00Z"
}
```

---

### CT03 — E-mail em branco
- **Resultado esperado:** 400 — Campo obrigatório não informado
- **Resultado obtido:** 400 — Campo obrigatório não informado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Campo obrigatório não informado",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-01T10:02:00Z"
}
```

---

### CT04 — Senha curta
- **Resultado esperado:** 400 — Senha inválida
- **Resultado obtido:** 400 — Senha inválida
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA",
  "timestamp": "2026-06-01T10:03:00Z"
}
```

---

### CT05 — E-mail já cadastrado
- **Resultado esperado:** 409 — E-mail já cadastrado
- **Resultado obtido:** 409 — E-mail já cadastrado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "E-mail já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO",
  "timestamp": "2026-06-01T10:04:00Z"
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão
Os testes executados para o endpoint `POST /usuarios` apresentaram conformidade com o comportamento esperado. Todas as partições de equivalência foram cobertas, incluindo fluxo de sucesso, validações de formato e restrição de unicidade de e-mail.