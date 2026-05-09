# Testes Funcionais vs Estruturais  
## Sistema: LocalEats

---

# 1. Escolha da Funcionalidade

## Funcionalidade escolhida: Busca de Restaurantes

### O que a funcionalidade faz
A funcionalidade de busca permite que os usuários encontrem restaurantes dentro da plataforma utilizando filtros como:

- Tipo de culinária
- Localização
- Faixa de preço
- Nome do restaurante

Após a busca, o sistema deve retornar uma lista de restaurantes compatíveis com os critérios informados.

### O que o usuário espera
O usuário espera que:

- Os resultados sejam relevantes
- Os filtros funcionem corretamente
- O sistema seja rápido e preciso
- Nenhum restaurante incompatível apareça nos resultados
- Caso não existam resultados, uma mensagem adequada seja exibida

---

# 2. Testes Caixa-Preta (Visão do Usuário)

Nos testes caixa-preta, avaliamos o comportamento da funcionalidade sem conhecer sua implementação interna.

## Entradas possíveis

### Busca por nome
**Entrada:** "Pizza"

**Comportamento esperado:**

- Exibir restaurantes relacionados a pizza

**Possíveis erros encontrados:**

- Restaurantes sem relação com pizza aparecem
- Nenhum resultado retornado mesmo existindo restaurantes

---

### Busca por localização
**Entrada:** "Centro"

**Comportamento esperado:**

- Retornar restaurantes da região selecionada

**Possíveis erros encontrados:**

- Restaurantes de outros bairros aparecem
- Nenhum resultado encontrado

---

### Busca por faixa de preço
**Entrada:** "$$"

**Comportamento esperado:**

- Retornar apenas restaurantes dentro da faixa selecionada

**Possíveis erros encontrados:**

- Restaurantes com preços diferentes aparecem

---

### Busca com filtros combinados
**Entrada:**

- Culinária: Japonesa
- Região: Centro
- Faixa de preço: $$$

**Comportamento esperado:**

- Exibir restaurantes que atendam todos os critérios

**Possíveis erros encontrados:**

- Ignorar algum filtro
- Mostrar resultados incompletos

---

### Busca sem resultados
**Entrada:** "Comida Marciana"

**Comportamento esperado:**

- Exibir mensagem: "Nenhum restaurante encontrado"

**Possíveis erros encontrados:**

- Tela em branco
- Mensagem de erro do sistema

---

# 3. Testes Caixa-Branca (Visão do Sistema)

Nos testes caixa-branca, analisamos a lógica interna e o código.

## Possível implementação da funcionalidade

A funcionalidade pode possuir regras internas como:

```pseudo
Se campoBusca estiver vazio:
    retornar mensagem de validação

Se filtroLocalizacao existir:
    aplicar filtro de localização

Se filtroPreco existir:
    aplicar filtro de preço

Se nenhum resultado encontrado:
    retornar lista vazia
Senão:
    retornar restaurantes encontrados