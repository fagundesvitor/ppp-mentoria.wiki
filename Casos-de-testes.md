⚽ User Story: Cadastro de Jogador

🎯 Visão Geral

Este documento apresenta todos os cenários de teste gerados pelo permutador com condições para o cadastro de jogadores. Cada cenário explora diferentes combinações de variáveis de entrada, garantindo robustez e cobertura total das regras de negócio.

🧩 Variáveis de Entrada

Token: válido 🔑 / inválido 🚫

Data de Nascimento: < 2009 📅 / >= 2011 📆

Posição: já cadastrada 🏷️ / não cadastrada 🆕

Característica: já cadastrada 🏅 / não cadastrada ✖️

📤 Variável de Saída

Resultado: Jogador cadastrado ✅ / Jogador não cadastrado ❌

📝 Cenários de Teste

Cada cenário segue o formato Gherkin para facilitar a leitura e automação dos testes.

Cenário: Cadastrar jogador segundo o Caso de Teste 1
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica já cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado 

---

Cenário: Cadastrar jogador segundo o Caso de Teste 2
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica não cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 3
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica 
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 4
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica já cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 5
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica não cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 6
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica 
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 7
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica já cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 8
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica não cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 9
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica 
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 10
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica já cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 11
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica não cadastrada
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 12
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica 
E o token está como válido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 13
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica já cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 14
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica não cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 15
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição já cadastrada
E informo uma característica 
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 16
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica já cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 17
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica não cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 18
Dado que eu tenha credenciais válidas
Quando informo data de nascimento < 2009
E informo uma posição não cadastrada
E informo uma característica 
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 19
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica já cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 20
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica não cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 21
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição já cadastrada
E informo uma característica 
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 22
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica já cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 23
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica não cadastrada
E o token está como inválido
Então o resultado será Jogador cadastrado

---

Cenário: Cadastrar jogador segundo o Caso de Teste 24
Dado que eu tenha credenciais válidas
Quando informo data de nascimento >=2011
E informo uma posição não cadastrada
E informo uma característica 
E o token está como inválido
Então o resultado será Jogador cadastrado