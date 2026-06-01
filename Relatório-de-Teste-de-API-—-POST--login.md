# Relatório de Execução de Testes — POST /login

## Endpoint testado
`POST /login`

## Ambiente de testes
| Item             | Valor                 |
|------------------|-----------------------|
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:8080 |
| Data de execução | 01/06/2026            |

---

## Casos de Teste e Evidências

### CT01 — Login com credenciais válidas
- **Resultado esperado:** 200 — Login realizado com sucesso
- **Resultado obtido:** 200 — Login realizado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "idUsuario": "abc123",
    "nome": "Maria Silva"
  }
}
```

---

### CT02 — E-mail não cadastrado
- **Resultado esperado:** 401 — Usuário não encontrado
- **Resultado obtido:** 401 — Usuário não encontrado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Usuário não encontrado",
  "codigoErro": "USUARIO_NAO_ENCONTRADO",
  "timestamp": "2026-06-01T10:06:00Z"
}
```

---

### CT03 — Senha incorreta
- **Resultado esperado:** 401 — Senha incorreta
- **Resultado obtido:** 401 — Senha incorreta
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Senha incorreta",
  "codigoErro": "SENHA_INCORRETA",
  "timestamp": "2026-06-01T10:07:00Z"
}
```

---

### CT04 — Senha em branco
- **Resultado esperado:** 400 — Campo obrigatório não informado
- **Resultado obtido:** 400 — Campo obrigatório não informado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Campo obrigatório não informado",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-01T10:08:00Z"
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4               | 4         | 0          |

## Conclusão
Os testes do endpoint `POST /login` cobriram todas as combinações da tabela de decisão. O sistema respondeu corretamente ao fluxo de sucesso (com geração de token JWT) e a todos os cenários de erro esperados.