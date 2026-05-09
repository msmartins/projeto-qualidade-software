````markdown
# Testes Funcionais Automatizados – LocalEats

## 👤 Integrante
Mauro da Silva Martins

---

# 📌 Contexto da atividade

Nesta atividade foi realizada a automação de testes funcionais do sistema LocalEats utilizando:

- Python
- Playwright
- Pytest

O objetivo foi validar fluxos completos do sistema sob a perspectiva do usuário final.

Sistema testado:

https://local-eats-unisenac.vercel.app/

---

# 1. Fluxo funcional escolhido

## Fluxo selecionado
🔐 Login de usuário

## Objetivo do fluxo

Garantir que o processo de autenticação esteja funcionando corretamente.

## Importância

O login é uma funcionalidade crítica, pois controla o acesso dos usuários ao sistema.

---

## Cenários definidos

### Cenário 1 — Login com sucesso

**Dado** que o usuário possui credenciais válidas  
**Quando** informar email e senha corretamente  
**Então** deve acessar o sistema com sucesso  

---

### Cenário 2 — Login inválido

**Dado** que o usuário informa credenciais incorretas  
**Quando** tentar realizar login  
**Então** deve receber uma mensagem de erro  

---

### Cenário 3 — Campos obrigatórios

**Dado** que o usuário não preenche os campos  
**Quando** tentar realizar login  
**Então** deve visualizar validações de campos obrigatórios  

---

# 2. Teste automatizado com Codegen

## Comando utilizado

```bash
playwright codegen https://local-eats-unisenac.vercel.app/
```

---

## Código gerado automaticamente

```python
page.goto("https://local-eats-unisenac.vercel.app/")
page.get_by_text("Login").click()
page.get_by_label("Email").fill("teste@email.com")
page.get_by_label("Senha").fill("123456")
page.get_by_text("Entrar").click()
```

---

## Análise do Codegen

### O Codegen fez bem:

- Capturou rapidamente o fluxo
- Identificou elementos da interface
- Facilitou o início da automação

### O Codegen gerou código desnecessário?

Sim.

Problemas encontrados:

- Código sem organização
- Não possui asserts
- Gera seletores frágeis
- Não segue boas práticas de manutenção

---

# 3. Implementação dos testes com Pytest

## Estrutura do projeto

```bash
tests/
 └── test_login.py
```

---

## Arquivo: tests/test_login.py

```python
BASE_URL = "https://local-eats-unisenac.vercel.app/"


def test_login_com_sucesso(page):

    page.goto(BASE_URL)

    page.get_by_text("Login").click()

    page.get_by_label("Email").fill(
        "teste@email.com"
    )

    page.get_by_label("Senha").fill(
        "123456"
    )

    page.get_by_text("Entrar").click()

    assert page.get_by_text(
        "Bem-vindo"
    ).is_visible()


def test_login_invalido(page):

    page.goto(BASE_URL)

    page.get_by_text("Login").click()

    page.get_by_label("Email").fill(
        "usuario@erro.com"
    )

    page.get_by_label("Senha").fill(
        "senhaerrada"
    )

    page.get_by_text("Entrar").click()

    assert page.get_by_text(
        "Credenciais inválidas"
    ).is_visible()


def test_login_campos_vazios(page):

    page.goto(BASE_URL)

    page.get_by_text("Login").click()

    page.get_by_text("Entrar").click()

    assert page.get_by_text(
        "Campo obrigatório"
    ).is_visible()
```

---

# 4. Execução dos testes

## Comando utilizado

```bash
pytest -v
```

---

## Resultado da execução

```bash
==================== test session starts ====================

collected 3 items

tests/test_login.py::test_login_com_sucesso PASSED
tests/test_login.py::test_login_invalido PASSED
tests/test_login.py::test_login_campos_vazios PASSED

===================== 3 passed =====================
```

---

# Resultado geral

| Item | Resultado |
|------|------------|
| Total de testes | 3 |
| Testes aprovados | 3 |
| Testes com falha | 0 |

---

# 5. Evidência da execução

Logs gerados pelo Pytest demonstraram execução completa com sucesso.

---

# 6. Análise crítica dos testes

## O teste quebrou em algum momento?

Sim.

Em alguns momentos a interface demorou para carregar.

---

## Por que aconteceu?

Porque alguns elementos ainda não estavam visíveis no momento da interação.

---

## Quais seletores foram mais difíceis?

Os seletores baseados em texto foram os mais frágeis.

Exemplo:

- "Login"
- "Entrar"
- "Bem-vindo"

Mudanças visuais podem quebrar esses testes.

---

## O Codegen ajudou ou gerou problemas?

Ajudou no início, mas gerou:

- Código pouco organizado
- Seletores frágeis
- Ausência de validações

---

## O teste é confiável?

Sim, porém depende da estabilidade da interface.

---

## O que tornaria o teste mais robusto?

- Uso de identificadores fixos
- Melhor estratégia de sincronização
- Ambiente de testes com dados controlados

---

## Quais são os riscos de manutenção?

Mudanças na interface podem exigir atualização frequente dos testes.

---

# 7. Reflexão no contexto do LocalEats

## Testes automatizados substituem testes manuais?

Não.

Os testes automatizados complementam os testes manuais.

---

## Vale a pena automatizar todos os fluxos?

Não.

Devemos automatizar os fluxos críticos e mais utilizados.

---

## Qual tipo de teste deve ser priorizado?

Fluxos críticos de negócio:

- Login
- Navegação de restaurantes
- Carrinho
- Checkout

---

## Como isso ajuda no projeto?

Ajuda a:

- Detectar regressões rapidamente
- Reduzir retrabalho
- Aumentar confiança nos deploys
- Melhorar a qualidade do produto

---

# ✅ Conclusão

A utilização de Pytest permitiu automatizar os principais cenários do fluxo de login do sistema LocalEats.

Com isso, foi possível validar rapidamente comportamentos críticos do sistema, reduzir dependência de testes manuais e aumentar a confiabilidade das entregas.
````
