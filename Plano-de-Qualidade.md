# Plano de Qualidade

Este documento apresenta o Plano de Qualidade do sistema **VôLembrar**, fundamentado no modelo de qualidade definido pela norma **ISO/IEC 25010**, que estabelece características e subcaracterísticas para avaliação de qualidade de produto de software.

---

## Índice

1. [Atributos de Qualidade Relevantes](#1-atributos-de-qualidade-relevantes)
   - 1.1 [Adequação Funcional](#11-adequação-funcional)
   - 1.2 [Confiabilidade](#12-confiabilidade)
   - 1.3 [Desempenho](#13-desempenho)
   - 1.4 [Segurança de Informação](#14-segurança-de-informação)
   - 1.5 [Usabilidade](#15-usabilidade)
   - 1.6 [Manutenibilidade](#16-manutenibilidade)
2. [Metodologia para Validação](#2-metodologia-para-validação)
   - 2.1 [Métricas Utilizadas](#21-métricas-utilizadas)
   - 2.2 [Ferramentas e Procedimentos de Medição](#22-ferramentas-e-procedimentos-de-medição)
   - 2.3 [Métodos Recomendáveis (Contexto Real)](#23-métodos-recomendáveis-não-viáveis-no-âmbito-da-disciplina)

---

## 1. Atributos de Qualidade Relevantes

### 1.1 Adequação Funcional

**Justificativa:** O sistema VôLembrar tem como núcleo o gerenciamento de tarefas críticas de cuidado ao idoso (como administração de medicamentos e consultas médicas). É essencial que as funcionalidades implementadas cubram completamente os requisitos levantados (RF1, RF2, RF3) e que operem de forma correta e sem ambiguidades. Qualquer lacuna funcional pode colocar em risco o bem-estar do idoso.

**Subcaracterísticas avaliadas:** Completude, Correção e Adequação (Engajamento).

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Completude funcional | 100% dos requisitos funcionais de alta prioridade (RF1, RF2) implementados e verificados por casos de teste |
| Correção funcional | Taxa de defeitos críticos abertos = 0 ao final de cada ciclo de testes |
| Adequação | ≥ 90% de aprovação nos critérios de aceitação definidos em Gherkin (BDD) |

---

### 1.2 Confiabilidade

**Justificativa:** Como descrito na RN04, alertas de medicação são tarefas críticas e não podem ser perdidos. O sistema deve garantir disponibilidade contínua e recuperação rápida em caso de falha, pois uma queda no serviço de notificações pode causar danos diretos à saúde do idoso. Relaciona-se diretamente ao RNF1.

**Subcaracterísticas avaliadas:** Disponibilidade, Tolerância a Falhas, Recuperabilidade e Ocorrência de Falhas.

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Disponibilidade | ≥ 99,9% de uptime mensal (referência: RNF1) |
| Tolerância a falhas | Notificações críticas (medicamentos) devem ser entregues mesmo sob falha parcial, escalonando para outros familiares conforme RN04 |
| Recuperabilidade | Tempo de recuperação (RTO) ≤ 5 minutos após falha detectada |
| Taxa de falhas | Máximo de 1 falha crítica (perda de notificação de medicamento) por mês em produção |

**Métricas ISO 25010 aplicadas:**
- `NF` = Número de falhas
- `NE` = Número de execuções
- `NRS` = Número de recuperações saudáveis
- `NR` = Número de recuperações totais
- Índice de disponibilidade = `(tempo total - tempo de indisponibilidade) / tempo total × 100`

---

### 1.3 Desempenho

**Justificativa:** O sistema opera com atualizações em tempo real (RN10) e dispara notificações push no horário exato da tarefa (RF2). Respostas lentas comprometem diretamente a experiência dos usuários e a pontualidade dos alertas críticos. O tempo de resposta da API está explicitamente limitado pelo RNF1.

**Subcaracterísticas avaliadas:** Tempo de Resposta (Delay/Latência), Capacidade e Throughput.

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Tempo de resposta da API | ≤ 2 segundos em 95% das requisições (referência: RNF1) |
| Latência de notificação push | Notificação entregue em até 5 segundos após o horário agendado |
| Capacidade simultânea | Sistema deve suportar acessos simultâneos de múltiplos grupos familiares sem degradação perceptível |
| Throughput | ≥ 100 requisições/segundo no endpoint de agenda sem erros |

---

### 1.4 Segurança de Informação

**Justificativa:** O sistema armazena dados extremamente sensíveis: nomes de medicamentos, dosagens, diagnósticos e rotina do idoso. O acesso é restrito ao grupo familiar (RN01) e os dados devem ser protegidos tanto em trânsito quanto em repouso, conforme RNF2. Uma violação de privacidade poderia expor informações de saúde sigilosas.

**Subcaracterísticas avaliadas:** Confidencialidade, Autenticidade, Integridade, Não Repúdio e Resistência.

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Confidencialidade | 0 acessos não autorizados a dados de grupos familiares (validado por testes de autorização) |
| Autenticidade | 100% das rotas protegidas exigem autenticação válida; tentativas sem token retornam HTTP 401/403 |
| Integridade | Dados armazenados com criptografia em repouso; comunicação exclusivamente via HTTPS/TLS 1.2+ |
| Não repúdio | 100% das ações críticas (criar, editar, concluir tarefa) registradas em log com identificação do usuário e timestamp |
| Resistência | Nenhuma vulnerabilidade crítica (CVSS ≥ 7.0) encontrada em análise estática do código |

---

### 1.5 Usabilidade

**Justificativa:** O sistema é utilizado por pessoas de diferentes idades e níveis de familiaridade com tecnologia, incluindo potencialmente o próprio idoso (RNF3). A interface precisa ser acessível, clara e protegida contra erros acidentais, o que é essencial para garantir a adesão de todos os membros da família ao uso da ferramenta.

**Subcaracterísticas avaliadas:** Facilidade de Aprender, Facilidade de Usar, Proteção contra Erros, Engajamento, Inclusão e Descrição (clareza do front-end).

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Facilidade de uso | Usuário sem experiência prévia consegue criar e atribuir uma tarefa em ≤ 3 minutos na primeira utilização |
| Acessibilidade | Botões com área de toque mínima de 44×44 dp; fonte respeitando configurações de acessibilidade do SO (referência: RNF3) |
| Proteção contra erros | Formulário de tarefa impede salvamento sem título, data e horário (RN05), com mensagem de erro clara |
| Inclusão | Interface compatível com leitores de tela (avaliado por checklist WCAG 2.1 nível AA) |
| Satisfação | ≥ 80% de avaliações positivas em questionário de usabilidade aplicado ao grupo de usuários-alvo |

---

### 1.6 Manutenibilidade

**Justificativa:** Como projeto em evolução acadêmica, o código precisa ser compreensível e fácil de modificar por todos os integrantes do grupo. Boas práticas de modularidade e testabilidade garantem a qualidade interna do produto e facilitam a correção de defeitos ao longo do desenvolvimento.

**Subcaracterísticas avaliadas:** Modularidade, Analisabilidade/Legibilidade, Modificabilidade, Testabilidade e Reusabilidade.

**Metas quantitativas:**

| Meta | Critério Mensurável |
|------|---------------------|
| Modularidade | Separação em camadas (ex: controller, service, repository); nenhuma função com mais de 40 linhas |
| Legibilidade | 100% dos arquivos de código com comentários em funções públicas; ausência de code smells críticos reportados por linter |
| Testabilidade | Cobertura de testes automatizados ≥ 70% nas classes de lógica de negócio |
| Modificabilidade | Tempo médio para corrigir um defeito não crítico ≤ 2 horas de desenvolvimento |

---

## 2. Metodologia para Validação

### 2.1 Métricas Utilizadas

A tabela abaixo resume as métricas adotadas para cada atributo, com sua fórmula ou forma de coleta:

| Atributo | Métrica | Fórmula / Método de Coleta |
|----------|---------|----------------------------|
| Adequação Funcional | Taxa de requisitos cobertos por testes | `(Nº RFs com casos de teste passando / Total de RFs) × 100` |
| Confiabilidade | Disponibilidade | `(Tempo total - Tempo indisponível) / Tempo total × 100` |
| Confiabilidade | Taxa de recuperação | `NRS / NR × 100` |
| Desempenho | Tempo de resposta da API | Medição via ferramenta de carga (p95 de latência) |
| Desempenho | Latência de notificação | Diferença entre horário agendado e horário de recebimento da notificação |
| Segurança | Vulnerabilidades críticas | Contagem de itens com CVSS ≥ 7.0 em análise estática |
| Segurança | Cobertura de autorização | `(Rotas protegidas / Total de rotas) × 100` |
| Usabilidade | Tempo para completar tarefa | Medido em sessão de teste com usuário (cronometrado) |
| Usabilidade | Taxa de satisfação | `(Respostas positivas / Total de respostas) × 100` |
| Manutenibilidade | Cobertura de testes | Relatório gerado por ferramenta de cobertura de código |

---

### 2.2 Ferramentas e Procedimentos de Medição

#### Adequação Funcional e Confiabilidade

- **Ferramenta:** Testes automatizados escritos com framework de BDD (ex: Cucumber / Jest com Gherkin), cobrindo os cenários definidos nos critérios de aceitação de RF1, RF2 e RF3.
- **Procedimento:** Execução dos testes a cada push no repositório via pipeline de CI/CD (GitHub Actions). O resultado é registrado como relatório de cobertura de requisitos.

#### Desempenho

- **Ferramenta:** [k6](https://k6.io/) ou [Apache JMeter](https://jmeter.apache.org/) para testes de carga.
- **Procedimento:** Simular múltiplos grupos familiares acessando o sistema simultaneamente. Medir o percentil 95 (p95) do tempo de resposta da API de agenda e comparar com a meta de ≤ 2 segundos (RNF1). Para notificações, registrar o timestamp de agendamento e o de entrega para calcular a latência.

#### Segurança

- **Ferramenta:** [OWASP ZAP](https://www.zaproxy.org/) para análise de vulnerabilidades dinâmicas (DAST); ESLint com plugins de segurança para análise estática (SAST); revisão manual do controle de acesso.
- **Procedimento:** Executar varredura de segurança na aplicação em ambiente de homologação. Verificar que rotas que retornam dados de um grupo familiar bloqueiam requisições de usuários de outros grupos (teste de autorização horizontal).

#### Usabilidade

- **Ferramenta:** Questionário baseado na escala [SUS (System Usability Scale)](https://www.usability.gov/how-to-and-tools/methods/system-usability-scale.html); checklist WCAG 2.1.
- **Procedimento:** Sessão de teste com 3 a 5 usuários representativos (incluindo ao menos um usuário de faixa etária mais avançada). Solicitar que completem tarefas-chave (criar tarefa, marcar como concluída) sem auxílio e cronometrar. Aplicar questionário SUS ao final. Verificar tamanho de botões e contraste de cores com a ferramenta [Colour Contrast Analyser](https://www.tpgi.com/color-contrast-checker/).

#### Manutenibilidade

- **Ferramenta:** [Istanbul/NYC](https://istanbul.js.org/) (cobertura de código JavaScript/Node.js) ou [JaCoCo](https://www.jacoco.org/) (Java); [SonarLint](https://www.sonarlint.org/) para análise de code smells.
- **Procedimento:** Gerar relatório de cobertura a cada ciclo de testes. Revisar o relatório do SonarLint em busca de code smells críticos (ex: funções muito longas, duplicação de código, dependências circulares).

---

### 2.3 Métodos Recomendáveis (Não Viáveis no Âmbito da Disciplina)

Os métodos abaixo são considerados boas práticas em um contexto profissional real, mas não são viáveis de serem executados integralmente neste projeto por limitações de tempo, infraestrutura ou recursos. Eles são descritos aqui para fins de completude do plano de qualidade.

#### Monitoramento Contínuo em Produção (Confiabilidade e Desempenho)

- **Como seria aplicado:** Em um cenário real, seriam utilizadas ferramentas como **Datadog**, **New Relic** ou **Prometheus + Grafana** para monitorar continuamente a disponibilidade, latência de API e taxa de erros em tempo real. Alertas automáticos seriam configurados para notificar a equipe de engenharia quando o uptime caísse abaixo de 99,9% ou o tempo de resposta ultrapassasse 2 segundos.
- **Por que não é viável:** Exige infraestrutura de produção com SLA contratual e custo operacional contínuo, incompatível com o contexto acadêmico.

#### Pentest (Teste de Intrusão) — Segurança

- **Como seria aplicado:** Um especialista em segurança (red team) tentaria ativamente explorar vulnerabilidades no sistema — incluindo injeção de SQL, quebra de autenticação e acesso não autorizado a dados de outros grupos familiares. Os resultados alimentariam um ciclo de correção até que nenhuma vulnerabilidade crítica restasse.
- **Por que não é viável:** Requer profissional especializado e ambiente de produção isolado, além de tempo adicional fora do escopo da disciplina.

#### Teste de Usabilidade com Amostra Representativa — Usabilidade

- **Como seria aplicado:** Em produção, seriam realizadas sessões de teste com pelo menos 15 a 20 usuários, incluindo idosos e cuidadores de diferentes perfis socioeconômicos, utilizando laboratório de usabilidade com gravação de sessão e eye-tracking. Os dados gerariam métricas quantitativas de satisfação e mapas de calor de interação.
- **Por que não é viável:** Exige recrutamento de participantes externos, infraestrutura de laboratório e tempo de análise além do disponível na disciplina. No âmbito do projeto, será realizada uma versão simplificada com 3 a 5 usuários e questionário SUS.

#### Auditoria de Conformidade com LGPD — Segurança e Privacidade

- **Como seria aplicado:** Em um sistema real que armazena dados de saúde de idosos, seria obrigatória a elaboração de um Relatório de Impacto à Proteção de Dados Pessoais (RIPD), revisão jurídica dos termos de uso e política de privacidade, e nomeação de um Encarregado de Dados (DPO), conforme exigência da Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018).
- **Por que não é viável:** Envolve obrigações legais e jurídicas fora do escopo de um projeto acadêmico.

---

*Página criada e mantida pelo grupo. Fundamentada na norma [ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010).*