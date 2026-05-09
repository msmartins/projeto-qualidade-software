# Planejamento e Execução de Testes – LocalEats

## Integrantes do Grupo

- Mauro da Silva Martins
- Integrante 2
- Integrante 3
- Integrante 4

---

# 1. Plano de Testes

## 1.1 Objetivo

Este plano de testes tem como objetivo validar as principais funcionalidades do sistema **LocalEats**, garantindo que o comportamento da aplicação esteja de acordo com os requisitos funcionais e oferecendo uma experiência confiável para os usuários.

Pretendemos validar:

- Funcionamento do login
- Busca de restaurantes
- Aplicação de filtros
- Visualização de detalhes
- Cadastro de avaliações

---

## 1.2 Escopo

### Funcionalidades que serão testadas

As funcionalidades selecionadas para esta etapa são:

- Login de usuários
- Busca de restaurantes
- Filtros por categoria
- Visualização dos detalhes de restaurantes
- Envio de avaliações

### Funcionalidades que não serão testadas

Nesta etapa não serão considerados:

- Testes de performance
- Testes de carga
- Testes de segurança
- Compatibilidade entre navegadores
- Testes em dispositivos mobile

---

## 1.3 Estratégia de Testes

Serão utilizados os seguintes tipos de testes:

### Testes Funcionais
Validação do comportamento das funcionalidades com base nos requisitos.

### Testes Caixa-Preta
Validação das entradas e saídas sem acesso ao código-fonte.

### Testes Exploratórios
Uso do sistema buscando identificar comportamentos inesperados.

### Testes de Regressão
Validação para garantir que funcionalidades já implementadas continuem funcionando.

---

## 1.4 Abordagem

A execução será realizada manualmente, seguindo os casos de teste previamente documentados.

Fluxo adotado:

1. Planejamento dos testes
2. Criação dos casos de teste
3. Execução dos cenários
4. Registro de evidências
5. Análise dos resultados

---

## 1.5 Responsáveis

| Integrante | Responsabilidade |
|------------|------------------|
| QA 1 | Planejamento dos testes |
| QA 2 | Criação dos casos de teste |
| QA 3 | Execução dos testes |
| QA 4 | Registro das evidências e análise |

---

# 2. Casos de Teste

---

## CT001 – Login com sucesso

### Pré-condição
Usuário previamente cadastrado no sistema.

### Caso de teste em Gherkin

```gherkin
Dado que estou na tela de login
E informo um e-mail válido
E informo uma senha válida
Quando clicar em Entrar
Então o sistema deve autenticar o usuário
E redirecionar para a página inicial
```

### Dados de entrada

| Campo | Valor |
|-------|-------|
| Email | usuario@email.com |
| Senha | 123456 |

### Resultado esperado

Usuário autenticado com sucesso.

---

## CT002 – Busca de restaurante com sucesso

### Pré-condição
Sistema carregado corretamente.

### Caso de teste em Gherkin

```gherkin
Dado que estou na página inicial
Quando digito "pizza" no campo de busca
E clico em pesquisar
Então o sistema deve exibir restaurantes relacionados
```

### Dados de entrada

| Campo | Valor |
|-------|-------|
| Busca | pizza |

### Resultado esperado

Lista de restaurantes exibida corretamente.

---

## CT003 – Visualização de detalhes do restaurante

### Pré-condição
Existem restaurantes listados.

### Caso de teste em Gherkin

```gherkin
Dado que existem restaurantes exibidos na tela
Quando clico em um restaurante
Então o sistema deve apresentar seus detalhes
```

### Resultado esperado

Página de detalhes carregada corretamente.

---

## CT004 – Login com senha inválida

### Pré-condição
Usuário previamente cadastrado.

### Caso de teste em Gherkin

```gherkin
Dado que estou na tela de login
E informo um e-mail válido
E informo uma senha inválida
Quando clico em Entrar
Então o sistema deve exibir mensagem de erro
```

### Dados de entrada

| Campo | Valor |
|-------|-------|
| Email | usuario@email.com |
| Senha | 999999 |

### Resultado esperado

Sistema deve impedir o acesso e apresentar mensagem de erro.

---

## CT005 – Busca sem resultados

### Pré-condição
Sistema disponível para uso.

### Caso de teste em Gherkin

```gherkin
Dado que estou na página inicial
Quando busco por "comidainexistente"
Então o sistema deve informar que nenhum resultado foi encontrado
```

### Dados de entrada

| Campo | Valor |
|-------|-------|
| Busca | comidainexistente |

### Resultado esperado

Mensagem de nenhum resultado encontrado.

---

# 3. Execução dos Testes

| ID | Caso de Teste | Resultado | Evidência |
|----|----------------|-----------|-----------|
| CT001 | Login com sucesso | Passou | Usuário redirecionado corretamente para a home |
| CT002 | Busca com sucesso | Passou | Lista de restaurantes exibida |
| CT003 | Visualizar detalhes | Passou | Tela de detalhes carregada corretamente |
| CT004 | Login inválido | Falhou | Sistema não apresentou mensagem de erro |
| CT005 | Busca sem resultados | Falhou | Tela ficou sem feedback visual |

---

# 4. Análise dos Resultados

## Resumo da Execução

Total de testes executados: **5**

Total de testes aprovados: **3**

Total de testes reprovados: **2**

---

## Principais problemas encontrados

### 1. Falta de feedback em erros de autenticação

Quando o usuário informa credenciais inválidas, o sistema não apresenta mensagem clara.

### 2. Tratamento incorreto de busca sem resultados

Ao buscar termos inexistentes, o sistema não apresenta mensagem informativa ao usuário.

### 3. Necessidade de maior tratamento de exceções

Alguns cenários negativos ainda não possuem comportamento consistente.

---

# 5. Reflexão sobre o Processo

## O plano de testes ajudou a organizar melhor os testes?

Sim. O plano permitiu definir prioridades, distribuir responsabilidades e executar os testes de forma estruturada.

---

## Algum problema só foi percebido durante a execução?

Sim. Problemas relacionados a feedback visual e tratamento de erros só ficaram evidentes durante os testes negativos.

---

## O que pode ser melhorado no processo?

As melhorias identificadas foram:

- Criar mais cenários negativos
- Incluir testes de usabilidade
- Automatizar testes repetitivos
- Melhorar registro de evidências com capturas de tela
- Criar critérios de entrada e saída para execução

---

# Conclusão

A atividade permitiu aplicar na prática os conceitos de planejamento, especificação e execução de testes no sistema **LocalEats**.

A documentação estruturada facilitou a identificação de falhas e mostrou a importância do processo de QA para garantir a qualidade do software.
