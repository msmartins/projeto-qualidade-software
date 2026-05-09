```markdown
# Diagnóstico de Qualidade – Startup Local Eats

## 1. Diagnóstico da Situação Atual

### 1.1 Cenário identificado

A startup Local Eats vem enfrentando problemas relacionados à qualidade do software, impactando clientes, restaurantes parceiros e a própria operação do negócio.

Principais problemas identificados:

- Erros durante a finalização de pedidos;
- Recebimento de pedidos duplicados pelos restaurantes;
- Funcionalidades sendo liberadas para produção com defeitos;
- Falta de clareza sobre quem é responsável pela qualidade.

Esses problemas indicam ausência de processos estruturados de qualidade, falta de validações antes da entrega e possíveis falhas de comunicação entre as áreas envolvidas.

---

### 1.2 Papéis que provavelmente existem atualmente

Com base no cenário apresentado, é provável que a startup possua atualmente os seguintes papéis:

| Papel | Atuação atual |
|-------|---------------|
| Desenvolvedor | Desenvolvimento de funcionalidades e correção de bugs |
| Analista de Sistemas | Levantamento de requisitos de negócio |
| Product Manager | Priorização de funcionalidades |
| Suporte ao Cliente | Recebimento de reclamações e incidentes |

Atualmente, não há evidências de uma estrutura formal de QA.

---

### 1.3 Quem está responsável pela qualidade atualmente?

Provavelmente a responsabilidade pela qualidade está distribuída de maneira informal entre:

- Desenvolvedores testando as próprias funcionalidades;
- Product Manager realizando validações básicas;
- Clientes identificando defeitos em produção.

Esse modelo gera riscos e torna a qualidade um processo reativo.

---

### 1.4 Problemas causados pela falta de responsabilidades claras

A ausência de definição clara sobre qualidade pode gerar:

- Bugs em produção;
- Retrabalho constante;
- Falta de padronização nos testes;
- Entregas inconsistentes;
- Insatisfação dos clientes;
- Perda de confiança dos restaurantes parceiros.

---

### 1.5 A qualidade deve ser responsabilidade de quem?

A qualidade de software deve ser responsabilidade de toda a equipe.

Mesmo existindo um profissional de QA, todos devem contribuir:

- Desenvolvedores;
- Analistas;
- Product Manager;
- DevOps;
- QA.

A qualidade deve estar presente em todo o ciclo de desenvolvimento.

---

# 2. Papéis da Equipe

## 2.1 Desenvolvedor

### Principais responsabilidades

- Desenvolver funcionalidades;
- Corrigir defeitos;
- Criar testes unitários;
- Participar de revisões de código.

### Relação com a qualidade

Garantir que o código entregue esteja funcional, seguro e aderente aos padrões técnicos.

---

## 2.2 QA / Analista de Qualidade

### Principais responsabilidades

- Planejar testes;
- Executar testes funcionais;
- Realizar testes exploratórios;
- Registrar defeitos;
- Validar critérios de aceite.

### Relação com a qualidade

Atuar de forma preventiva para identificar riscos e garantir conformidade com os requisitos.

---

## 2.3 Analista de Sistemas

### Principais responsabilidades

- Levantar requisitos;
- Documentar regras de negócio;
- Apoiar esclarecimento técnico e funcional.

### Relação com a qualidade

Garantir requisitos claros, completos e testáveis.

---

## 2.4 DevOps

### Principais responsabilidades

- Automatizar deploys;
- Gerenciar ambientes;
- Monitorar aplicações.

### Relação com a qualidade

Garantir estabilidade, disponibilidade e segurança nas entregas.

---

## 2.5 Product Manager

### Principais responsabilidades

- Priorizar backlog;
- Definir valor de negócio;
- Aprovar funcionalidades.

### Relação com a qualidade

Garantir aderência às necessidades do cliente.

---

# 3. Responsabilidades Relacionadas à Qualidade

| Atividade | Responsável |
|-----------|-------------|
| Levantamento de requisitos | Analista de Sistemas |
| Desenvolvimento das funcionalidades | Desenvolvedor |
| Testes unitários | Desenvolvedor |
| Testes funcionais | QA |
| Registro de bugs | QA |
| Correção de defeitos | Desenvolvedor |
| Aprovação funcional | Product Manager |
| Deploy em produção | DevOps |

---

# 4. Práticas de QA Sugeridas

## 4.1 Testes Manuais

Executar testes funcionais nas principais jornadas do usuário:

- Cadastro;
- Login;
- Escolha de restaurantes;
- Carrinho;
- Finalização de pedidos;
- Pagamento.

---

## 4.2 Registro e Gestão de Bugs

Registrar e acompanhar defeitos em ferramenta de gestão para garantir rastreabilidade.

---

## 4.3 Testes Exploratórios

Executar testes exploratórios para identificar cenários não previstos.

---

## 4.4 Revisão de Requisitos

Realizar análise prévia dos requisitos antes do desenvolvimento.

---

## 4.5 Code Review

Implementar revisão obrigatória de código antes do merge.

---

# 5. Anúncios de Contratação

# Vaga 1 – Analista de Qualidade de Software (QA)

**Empresa:** Local Eats  
**Local:** Porto Alegre – RS  
**Modelo:** Híbrido  

## Sobre a vaga

A Local Eats busca um profissional de QA para fortalecer a cultura de qualidade no desenvolvimento da plataforma.

## Principais responsabilidades

- Planejar testes;
- Executar testes funcionais;
- Registrar defeitos;
- Apoiar definição de critérios de qualidade;
- Realizar testes exploratórios.

## Requisitos obrigatórios

- Conhecimento em testes de software;
- Boa capacidade analítica;
- Boa comunicação;
- Trabalho em equipe.

## Requisitos desejáveis

- Testes web e mobile;
- Conhecimento em Git;
- Noções de automação.

## Certificações desejáveis

- ISTQB Foundation Level.

---

# Vaga 2 – Desenvolvedor Full Stack

**Empresa:** Local Eats  
**Local:** Porto Alegre – RS  
**Modelo:** Híbrido  

## Sobre a vaga

A Local Eats busca desenvolvedores para evolução da plataforma de pedidos online.

## Principais responsabilidades

- Desenvolver novas funcionalidades;
- Corrigir bugs;
- Criar testes unitários;
- Participar de code reviews.

## Requisitos obrigatórios

- Programação orientada a objetos;
- Desenvolvimento web;
- APIs REST;
- Git.

## Requisitos desejáveis

- Microsserviços;
- Integração contínua;
- Cloud computing.

## Certificações desejáveis

- Cursos de desenvolvimento web;
- Certificações cloud.

---

# Conclusão

Após a análise realizada, foi identificado que a startup Local Eats possui fragilidades na estrutura de qualidade, principalmente pela ausência de definição clara de papéis, responsabilidades e processos.

A implementação das melhorias propostas permitirá:

- Redução de defeitos em produção;
- Maior estabilidade da plataforma;
- Redução de retrabalho;
- Melhor experiência para clientes e restaurantes;
- Crescimento sustentável do produto.
```
