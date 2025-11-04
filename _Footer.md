```markdown
# 📜 Regras de Negócio – ⚽ API REST – Busca de Jogadores de Futebol

## 👤 Gestão de Usuários

- **RN001 – Registro de Administrador**
  - Apenas usuários autenticados como admin podem registrar novos administradores.
  - Não é permitido o registro de dois administradores com o mesmo e-mail.

- **RN002 – Registro de Executivo**
  - Apenas administradores autenticados podem registrar executivos.
  - Não é permitido o registro de dois executivos com o mesmo e-mail.

- **RN003 – Autenticação**
  - O acesso às funcionalidades da API exige autenticação via login.
  - O login deve ser realizado conforme o perfil do usuário (admin ou executivo).
  - A autenticação é feita por Bearer token, validada via middleware.

## 🏃‍♂️ Gestão de Jogadores

- **RN004 – Cadastro de Jogadores**
  - Apenas administradores autenticados podem cadastrar jogadores.
  - Cada jogador deve possuir obrigatoriamente:
    - Id (gerado automaticamente)
    - Nome completo
    - Apelido
    - Data de nascimento
    - Data de início do contrato no clube
    - Data de fim do contrato no clube
    - Valor da multa rescisória
    - Clube atual
  - Não é permitido remover ou arquivar jogadores após o cadastro.

- **RN005 – Características dos Jogadores**
  - Um jogador pode ter múltiplas características.
  - Características permitidas: ofensivo, defensivo, rápido, lento, pesado, bom de bola aérea, boa visão de jogo.
  - Apenas administradores podem associar características aos jogadores.

- **RN006 – Posições dos Jogadores**
  - Um jogador pode ter múltiplas posições.
  - Apenas administradores podem associar posições aos jogadores.
  - As posições devem ser validadas conforme uma lista pré-definida.

## 🔎 Consulta de Jogadores

- **RN007 – Permissão de Consulta**
  - Apenas executivos autenticados podem consultar jogadores.
  - Executivos não podem cadastrar, editar ou remover jogadores.

- **RN008 – Filtros de Pesquisa**
  - A consulta pode ser feita pelos seguintes campos:
    - Nome completo
    - Apelido
    - Data de nascimento
    - Clube atual
    - Posição
    - Característica

## 🚫 Restrições Gerais

- **RN009 – Restrições Gerais**
  - Não há funcionalidade para remoção ou arquivamento de jogadores.
  - Cada endpoint deve validar as permissões do usuário antes de executar a ação.
  - Dados são armazenados em banco de dados em memória.

---

> ⚠️ **Importante:** Todas as regras acima devem ser respeitadas para garantir a integridade e segurança do sistema.
```

# Épicos e User Stories - ⚽ API REST – Busca de Jogadores de Futebol

## 🎯 Objetivo
Desenvolver uma API REST para cadastro e busca de jogadores de futebol, garantindo controle de acesso e organização das informações para executivos e administradores de clubes.

---

## 🗂️ Épico 1: Gestão de Usuários e Autenticação

### 📝 User Story 1.1 – Registro de Administrador
**Como** usuário,  
**quero** registrar um novo administrador,  
**para que** ele possa acessar todas as funcionalidades da API.

**Critérios de Aceite:**
- Deve existir um endpoint para registro de admin (`POST /admin`).
- O registro deve exigir nome, e-mail e senha.
- Não deve ser possível registrar dois admins com o mesmo e-mail.
- O admin deve ser persistido no banco em memória.
- Retornar status **201** em caso de sucesso, **400** para dados inválidos.

---

### 📝 User Story 1.2 – Registro de Executivo
**Como** administrador autenticado,  
**quero** registrar executivos,  
**para que** eles possam consultar jogadores.

**Critérios de Aceite:**
- Endpoint específico para registro de executivo (`POST /executivo`).
- Apenas admins autenticados podem registrar executivos.
- Exigir nome, e-mail e senha do executivo.
- Não permitir e-mails duplicados.
- Persistir executivo no banco em memória.
- Retornar **201** em sucesso, **400** para dados inválidos, **401** se não autenticado.

---

### 🔐 User Story 1.3 – Login de Usuário
**Como** usuário (admin ou executivo),  
**quero** autenticar-me via login,  
**para que** possa acessar as funcionalidades permitidas pelo meu perfil.

**Critérios de Aceite:**
- Endpoint para login (`POST /login`).
- Exigir e-mail e senha válidos.
- Retornar Bearer token válido em caso de sucesso.
- Retornar **401** para credenciais inválidas.

---

### 🛡️ User Story 1.4 – Middleware de Autenticação
**Como** desenvolvedor,  
**quero** que a autenticação por Bearer token seja implementada como middleware,  
**para que** apenas usuários autenticados acessem rotas protegidas.

**Critérios de Aceite:**
- Middleware deve validar Bearer token em todas rotas protegidas.
- Rotas sem token ou com token inválido retornam **401**.
- Middleware diferencia permissões entre admin e executivo.

---

## 🗂️ Épico 2: Gestão de Jogadores

### 📝 User Story 2.1 – Cadastro de Jogador
**Como** admin autenticado,  
**quero** cadastrar jogadores com todos os campos obrigatórios,  
**para que** o sistema mantenha o cadastro atualizado.

**Critérios de Aceite:**
- Endpoint para cadastro de jogador (`POST /jogadores`).
- Apenas admins autenticados podem cadastrar jogadores.
- Exigir: Nome completo, Apelido, Data de nascimento, Início/fim do contrato, Multa rescisória, Clube atual.
- Id gerado automaticamente.
- Persistir jogador no banco em memória.
- Retornar **201** em sucesso, **400** para dados inválidos.

---

### 📝 User Story 2.2 – Cadastro de Características do Jogador
**Como** admin autenticado,  
**quero** associar múltiplas características a um jogador,  
**para que** o perfil técnico do atleta seja detalhado.

**Critérios de Aceite:**
- Endpoint para cadastro de característica (`POST /caracteristicas`).
- Apenas admins autenticados podem cadastrar características.
- Características devem estar entre as opções pré-definidas (ex: ofensivo, defensivo, rápido...).
- Retornar **200** em sucesso, **400** se jogador não existir ou característica inválida.

---

### 📝 User Story 2.3 – Cadastro de Posições do Jogador
**Como** admin autenticado,  
**quero** associar múltiplas posições a um jogador,  
**para que** sua versatilidade seja registrada.

**Critérios de Aceite:**
- Endpoint para cadastro de posição (`POST /posicoes`).
- Apenas admins autenticados podem cadastrar posições.
- Posições validadas conforme lista pré-definida.
- Retornar **200** em sucesso, **400** se jogador não existir ou posição inválida.

---

## 🗂️ Épico 3: Consulta e Busca de Jogadores

### 🔎 User Story 3.1 – Consulta de Jogadores por Executivos
**Como** executivo autenticado,  
**quero** pesquisar jogadores por diferentes campos,  
**para que** encontre atletas que atendam às necessidades do clube.

**Critérios de Aceite:**
- Endpoint para consulta (`GET /jogadores`).
- Apenas executivos autenticados podem consultar jogadores.
- Permitir filtros por nome, apelido, data de nascimento, clube atual, posição e característica.
- Retornar lista dos jogadores filtrados (**200**) ou **204** se nenhum encontrado.

---

## 🗂️ Épico 4: Documentação e Organização

### 📚 User Story 4.1 – Documentação da API com Swagger
**Como** desenvolvedor,  
**quero** documentar toda a API em Swagger (OpenAPI),  
**para que** outros times possam entender e consumir a API facilmente.

**Critérios de Aceite:**
- Toda a API documentada em arquivo Swagger (OpenAPI 3.0).
- Documentação inclui endpoints, parâmetros, modelos e exemplos.
- Arquivo disponível na raiz do projeto.

---

### 🏗️ User Story 4.2 – Estruturação em Camadas
**Como** desenvolvedor,  
**quero** organizar o código da API em camadas (routes, controllers, service, model),  
**para que** o projeto seja manutenível e escalável.

**Critérios de Aceite:**
- Código dividido nas camadas especificadas.
- Cada camada com responsabilidade clara.
- Sem lógica de negócio nas rotas.

---

### 📄 User Story 4.3 – Criação do README do Projeto
**Como** desenvolvedor,  
**quero** criar um README detalhado do projeto,  
**para que** qualquer pessoa entenda o objetivo e saiba como usar a API.

**Critérios de Aceite:**
- README.md na raiz do projeto.
- Descreve objetivo, instalação/execução, exemplos de uso da API e autenticação.