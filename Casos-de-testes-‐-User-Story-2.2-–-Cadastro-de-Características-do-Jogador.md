---
## 🎯 Visão Geral

Este documento apresenta todos os cenários de teste gerados para o cadastro de características. Cada cenário explora diferentes combinações de variáveis de entrada, garantindo robustez e cobertura total das regras de negócio.

---

## 🧩 Variáveis de Entrada

- **Nome:** preenchido 📝 / não preenchido ❌  
- **Token:** válido 🔑 / inválido 🚫  

## 📤 Variável de Saída

- **Resultado esperado:** Característica cadastrada ✅ / Característica não cadastrada ❌

---

## 📝 Template Personalizado

Cada cenário segue o formato Gherkin, facilitando a leitura, automação e manutenção dos testes.

```

Cenário: Cadastrar característica segundo o Caso de Teste {{Caso de Teste ID}}
Dado que eu tenha credenciais válidas
Quando informo o nome {{Nome}}
E o token está como {{Token}}
Então o resultado será {{Resultado esperado}}
```

---

## 📋 Cenários de Teste

### Cenário 1️⃣  
> **Dado** que eu tenha credenciais válidas  
> **Quando** informo o nome preenchido  
> **E** o token está como válido  
> **Então** o resultado será **Característica cadastrada** ✅

---

### Cenário 2️⃣  
> **Dado** que eu tenha credenciais válidas  
> **Quando** informo o nome preenchido  
> **E** o token está como inválido  
> **Então** o resultado será **Característica não cadastrada** ❌

---

### Cenário 3️⃣  
> **Dado** que eu tenha credenciais válidas  
> **Quando** informo o nome não preenchido  
> **E** o token está como válido  
> **Então** o resultado será **Característica não cadastrada** ❌

---

### Cenário 4️⃣  
> **Dado** que eu tenha credenciais válidas  
> **Quando** informo o nome não preenchido  
> **E** o token está como inválido  
> **Então** o resultado será **Característica não cadastrada** ❌

---

> Sinta-se à vontade para expandir este documento com novos cenários ou adaptar os exemplos conforme a evolução das regras do negócio.

---