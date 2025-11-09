## ⚽️ API de Busca de Jogadores de Futebol

Bem-vindo(a) à Wiki do projeto **API de Busca de Jogadores de Futebol**!  
Aqui você encontra toda a documentação, guias e informações essenciais para entender, utilizar e evoluir com esta API desenvolvida para o seu portfólio pessoal.

---

## 🎯 Objetivo

Desenvolver uma API REST robusta para cadastro e busca de jogadores de futebol, com controle de acesso para Administrador (que insere informações dos jogadores) e Executivos de clubes.  
O foco é demonstrar boas práticas de arquitetura, autenticação e documentação em projetos Node.js.

---

## 🚀 Funcionalidades Principais

- 👤 **Cadastro de Administradores:** Permite o registro e autenticação de usuários com perfil admin.
- 👔 **Cadastro de Executivos:** Admins podem registrar executivos, que terão acesso restrito à consulta de jogadores.
- 📝 **Cadastro de Jogadores:** Admins podem cadastrar jogadores com múltiplas características e posições.
- 🏷️ **Gestão de Características & Posições:** Jogadores podem ter várias características (ex: rápido, defensivo) e posições (ex: atacante, zagueiro).
- 🔎 **Busca Avançada:** Executivos autenticados podem pesquisar jogadores por diversos campos.
- 🔐 **Autenticação Segura:** Middleware com autenticação via Bearer Token diferencia permissões entre admins e executivos.
- 📄 **Documentação Swagger:** Toda a API documentada em OpenAPI (Swagger).

---

## 🗂️ Estrutura do Projeto

O projeto segue uma arquitetura em camadas para garantir organização e manutenibilidade:

```

routes/        # Definição das rotas da API
controllers/   # Lógica de controle das requisições
service/       # Regras de negócio e manipulação dos dados
model/         # Modelos dos dados utilizados
middleware/    # Autenticação e validação
README.md      # Guia rápido do projeto
swagger.yaml   # Documentação da API
```

---

## 🛠️ Tecnologias Utilizadas

- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [Swagger (OpenAPI)](https://swagger.io/specification/)
- Banco de dados em memória

---
🧪 Abordagem de Testes

Para garantir a qualidade e robustez do sistema, utilizei o Cypress para automação dos testes end-to-end, validando os principais fluxos da aplicação. Além disso, implementei testes de performance com o k6, simulando múltiplos acessos simultâneos à API para avaliar seu desempenho sob carga.

---
## 👤 Público-Alvo

Este projeto é voltado para desenvolvedores, recrutadores e profissionais interessados em exemplos práticos de APIs RESTful, autenticação, boas práticas e documentação.

---

## 📚 Comece por Aqui!

1. [Visão Geral do Projeto](./Visao-Geral)
2. [Guia de Instalação](./Guia-de-Instalacao)
3. [Épicos & User Stories](./Epicos-e-User-Stories)
4. [Documentação da API (Swagger)](./Documentacao-Swagger)
5. [FAQ](./FAQ)

---

## 🏆 Épicos & User Stories

Confira os principais épicos, User Stories e critérios de aceite do projeto na página [Épicos & User Stories](./Epicos-e-User-Stories).

---

## 🤝 Como Contribuir

Sugestões, dúvidas ou melhorias são sempre bem-vindas!  
Veja como contribuir na página [Contribuição](./Contribuicao).

---

> 💡 **Dica:** Use o menu lateral para navegar entre as seções da Wiki.