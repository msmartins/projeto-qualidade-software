# Aula 09 - Testes Unitários Automatizados e TDD  
## LocalEats

---

## 1. Funcionalidade escolhida

### Cálculo do total do pedido com valor mínimo

**O que faz:**  
- Soma os valores dos itens do pedido  
- Verifica se o pedido atinge o valor mínimo  

**Problema que resolve:**  
Evita pedidos inválidos que não atendem às regras do restaurante  

**Regras de negócio:**  
- Total = soma dos itens  
- Se total < valor mínimo → erro  
- Caso contrário → pedido válido  

---

## 2. Testes Unitários

### Teste 1 - Deve calcular corretamente o total quando valor mínimo é atingido
- **Cenário:** soma dos itens >= valor mínimo  
- **Entrada:** itens = [{"preco": 10}, {"preco": 20}], valor_minimo = 15  
- **Resultado esperado:** retornar 30  

```python
def test_deve_calcular_total_quando_valor_minimo_atingido():
    itens = [{"preco": 10}, {"preco": 20}]
    valor_minimo = 15
    resultado = calcular_total_pedido(itens, valor_minimo)
    assert resultado == 30
