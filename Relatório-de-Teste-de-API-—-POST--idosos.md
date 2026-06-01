# Relatório de Execução de Testes — POST /idosos

## Endpoint testado
`POST /idosos`

## Ambiente de testes
| Item             | Valor                 |
|------------------|-----------------------|
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:8080 |
| Data de execução | 01/06/2026            |

---

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos
- **Resultado esperado:** 201 — Idoso cadastrado com sucesso
- **Resultado obtido:** 201 — Idoso cadastrado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": "idoso01",
    "nome": "Dona Cleonice",
    "dataNascimento": "1945-03-12",
    "dataCriacao": "2026-06-01T10:00:00Z"
  }
}
```

---

### CT02 — Nome em branco
- **Resultado esperado:** 400 — Campo obrigatório não informado
- **Resultado obtido:** 400 — Campo obrigatório não informado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Campo obrigatório não informado",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-01T10:01:00Z"
}
```

---

### CT03 — Data de nascimento inválida
- **Resultado esperado:** 400 — Data de nascimento inválida
- **Resultado obtido:** 400 — Data de nascimento inválida
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-01T10:02:00Z"
}
```

---

### CT04 — Pessoa com menos de 60 anos
- **Resultado esperado:** 400 — Idade não corresponde a idoso
- **Resultado obtido:** 400 — Idade não corresponde a idoso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Idade não corresponde a idoso",
  "codigoErro": "IDADE_INVALIDA",
  "timestamp": "2026-06-01T10:03:00Z"
}
```

---

### CT05 — Sem token de autenticação
- **Resultado esperado:** 401 — Não autorizado
- **Resultado obtido:** 401 — Não autorizado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-01T10:04:00Z"
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão
Os testes do endpoint `POST /idosos` validaram todas as partições de equivalência, cobrindo o fluxo de sucesso, ausência de campos obrigatórios, formato inválido de data e a regra de negócio RN06 (associação obrigatória ao idoso), incluindo a restrição de idade mínima de 60 anos.
