```markdown
# 🏷️ User Story: Cadastro de Posição

## 🎯 Visão Geral

Este documento apresenta todos os cenários de teste gerados para o cadastro de posições. Cada cenário explora diferentes combinações de variáveis de entrada, garantindo robustez e cobertura total das regras de negócio.

## 🧩 Variáveis de Entrada

- **Nome:** preenchido ✍️ / não preenchido ❌
- **Token:** válido 🔑 / inválido 🚫

## 📤 Variável de Saída

- **Resultado esperado:** Posição cadastrada ✅ / Posição não cadastrada ❌

## 📝 Cenários de Teste

Cada cenário segue o formato Gherkin para facilitar a leitura e automação dos testes.

---

### Cenário 1️⃣

Dado que eu tenha credenciais válidas  
Quando informo o nome **preenchido**  
E o token está como **válido**  
Então o resultado será **Posição cadastrada** ✅

---

### Cenário 2️⃣

Dado que eu tenha credenciais válidas  
Quando informo o nome **preenchido**  
E o token está como **inválido**  
Então o resultado será **Posição não cadastrada** ❌

---

### Cenário 3️⃣

Dado que eu tenha credenciais válidas  
Quando informo o nome **não preenchido**  
E o token está como **válido**  
Então o resultado será **Posição não cadastrada** ❌

---

### Cenário 4️⃣

Dado que eu tenha credenciais válidas  
Quando informo o nome **não preenchido**  
E o token está como **inválido**  
Então o resultado será **Posição não cadastrada** ❌

---
```