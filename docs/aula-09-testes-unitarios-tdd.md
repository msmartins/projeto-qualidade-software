
`aula-09-testes-unitarios-tdd.md`

````md
# Aula 9 – Testes Unitários Automatizados e TDD
## Projeto: LocalEats

**Aluno:** Mauro da Silva Martins  
**Disciplina:** Qualidade de Software  
**Atividade PBL – Aula 9**

---

# 1. Funcionalidade Escolhida

## Funcionalidade:
### Cálculo do total do pedido com valor mínimo

## Descrição
Esta funcionalidade é responsável por:

- Somar os valores dos itens do pedido;
- Validar se o pedido atende ao valor mínimo exigido pelo restaurante.

## Problema que resolve

Evita pedidos inválidos que não atendem às regras comerciais do restaurante.

## Importância no LocalEats

Essa regra é central no fluxo de compra e impacta diretamente a experiência do cliente e a operação dos restaurantes.

## Regras de Negócio

- O total deve ser a soma de todos os itens;
- Se o total for menor que o valor mínimo, deve gerar erro;
- Se atingir ou ultrapassar o valor mínimo, o pedido é válido.

---

# 2. Implementação da Função

Arquivo: `pedido.py`

```python
def calcular_total_pedido(itens, valor_minimo):
    total = sum(item["preco"] for item in itens)

    if total < valor_minimo:
        raise ValueError("Valor mínimo do pedido não atingido")

    return total
```

---

# 3. Testes Unitários

Arquivo: `test_pedido.py`

## Teste 1

### Nome descritivo
Deve calcular corretamente o total quando o valor mínimo for atingido.

### Cenário testado
Pedido com valor superior ao mínimo.

### Dados de entrada

```python
itens = [
    {"preco": 10},
    {"preco": 20}
]

valor_minimo = 15
```

### Resultado esperado

- Retornar 30;
- Não gerar erro.

### Código do teste

```python
from pedido import calcular_total_pedido

def test_deve_calcular_total_quando_valor_minimo_atingido():
    itens = [
        {"preco": 10},
        {"preco": 20}
    ]

    valor_minimo = 15

    resultado = calcular_total_pedido(itens, valor_minimo)

    assert resultado == 30
```

---

## Teste 2

### Nome descritivo
Deve aceitar pedido quando o valor for exatamente igual ao mínimo.

### Cenário testado
Pedido com valor exatamente igual ao mínimo.

### Dados de entrada

```python
itens = [
    {"preco": 10},
    {"preco": 20}
]

valor_minimo = 30
```

### Resultado esperado

- Retornar 30;
- Não gerar erro.

### Código do teste

```python
def test_deve_aceitar_quando_valor_for_igual_ao_minimo():
    itens = [
        {"preco": 10},
        {"preco": 20}
    ]

    valor_minimo = 30

    resultado = calcular_total_pedido(itens, valor_minimo)

    assert resultado == 30
```

---

## Teste 3

### Nome descritivo
Deve gerar erro quando o valor mínimo não for atingido.

### Cenário testado
Pedido com valor abaixo do mínimo.

### Dados de entrada

```python
itens = [
    {"preco": 5},
    {"preco": 10}
]

valor_minimo = 20
```

### Resultado esperado

- Gerar `ValueError`.

### Código do teste

```python
import pytest

def test_deve_gerar_erro_quando_valor_minimo_nao_atingido():
    itens = [
        {"preco": 5},
        {"preco": 10}
    ]

    valor_minimo = 20

    with pytest.raises(ValueError):
        calcular_total_pedido(itens, valor_minimo)
```

---

# 4. Aplicação do TDD

## 🔴 Red

Primeiramente foi criado o teste antes da implementação:

```python
def test_deve_calcular_total_quando_valor_minimo_atingido():
    itens = [
        {"preco": 10},
        {"preco": 20}
    ]

    valor_minimo = 15

    resultado = calcular_total_pedido(itens, valor_minimo)

    assert resultado == 30
```

### Resultado

O teste falhou porque a função ainda não existia.

---

## 🟢 Green

Foi implementado o código mínimo para fazer o teste passar:

```python
def calcular_total_pedido(itens, valor_minimo):
    return 30
```

### Resultado

O teste passou.

---

## 🔵 Refactor

A implementação foi melhorada para atender todas as regras de negócio:

```python
def calcular_total_pedido(itens, valor_minimo):
    total = sum(item["preco"] for item in itens)

    if total < valor_minimo:
        raise ValueError("Valor mínimo do pedido não atingido")

    return total
```

### Resultado

Todos os testes passaram.

---

# 5. Refatoração Realizada

## Melhorias aplicadas

### Legibilidade
Foi utilizado o nome `total`, tornando o código mais claro.

### Organização
A validação foi separada do cálculo.

### Manutenção
A lógica ficou mais simples de entender e alterar futuramente.

### Reuso
A função pode ser utilizada em outras partes do sistema.

---

# 6. Execução dos Testes

## Comando executado

```bash
pytest
```

## Resultado obtido

```bash
============================= test session starts =============================

collected 3 items

test_pedido.py ...                                            [100%]

============================== 3 passed ==============================
```

---

## Resumo

| Métrica | Resultado |
|---------|------------|
| Total de testes | 3 |
| Testes aprovados | 3 |
| Testes falhos | 0 |

---

# 7. Reflexão no contexto do LocalEats

## Foi difícil escrever testes antes do código?

No início sim, porque a prática comum é desenvolver primeiro. Porém, após compreender a lógica do TDD, o processo ficou mais natural.

## O TDD ajudou no desenvolvimento?

Sim. O TDD ajudou a focar nas regras de negócio antes da implementação.

## Os testes aumentaram a confiança no código?

Sim. Com testes automatizados é possível alterar o código com mais segurança.

## O que poderia melhorar?

Adicionar mais cenários de borda e integrar os testes ao pipeline de CI/CD.

## Como isso ajuda no projeto do grupo?

Ajuda a evitar regressões, melhora a qualidade do software e facilita a manutenção do sistema LocalEats.

---
````
