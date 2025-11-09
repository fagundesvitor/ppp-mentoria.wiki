⚽️ API de Busca de Jogadores de Futebol
Bem-vindo(a) à Wiki do projeto API de Busca de Jogadores de Futebol!

Aqui você encontra toda a documentação, guias e informações essenciais para entender, utilizar e evoluir com esta API desenvolvida para o seu portfólio pessoal.

🎯 Objetivo
Desenvolver uma API REST robusta para cadastro e busca de jogadores de futebol, com controle de acesso para administradores e executivos de clubes.

O foco é demonstrar boas práticas de arquitetura, autenticação e documentação em projetos Node.js.

🚀 Funcionalidades Principais
👤 Cadastro de Administradores: Permite o registro e autenticação de usuários com perfil admin.
👔 Cadastro de Executivos: Admins podem registrar executivos, que terão acesso restrito à consulta de jogadores.
📝 Cadastro de Jogadores: Admins podem cadastrar jogadores com múltiplas características e posições.
🏷️ Gestão de Características & Posições: Jogadores podem ter várias características (ex: rápido, defensivo) e posições (ex: atacante, zagueiro).
🔎 Busca Avançada: Executivos autenticados podem pesquisar jogadores por diversos campos.
🔐 Autenticação Segura: Middleware com autenticação via Bearer Token diferencia permissões entre admins e executivos.
📄 Documentação Swagger: Toda a API documentada em OpenAPI (Swagger).
🗂️ Estrutura do Projeto
O projeto segue uma arquitetura em camadas para garantir organização e manutenibilidade:


routes/        # Definição das rotas da API
controllers/   # Lógica de controle das requisições
service/       # Regras de negócio e manipulação dos dados
model/         # Modelos dos dados utilizados
middleware/    # Autenticação e validação
README.md      # Guia rápido do projeto
swagger.yaml   # Documentação da API
🛠️ Tecnologias Utilizadas
[Node.js](https://nodejs.org/)
[Express](https://expressjs.com/)
[Swagger (OpenAPI)](https://swagger.io/specification/)
Banco de dados em memória (para fins didáticos)
👤 Público-Alvo
Este projeto é voltado para desenvolvedores, recrutadores e profissionais interessados em exemplos práticos de APIs RESTful, autenticação, boas práticas e documentação.

📚 Comece por Aqui!
[Visão Geral do Projeto](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Visao-Geral)
[Guia de Instalação](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Guia-de-Instalacao)
[Épicos & User Stories](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Epicos-e-User-Stories)
[Documentação da API (Swagger)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Documentacao-Swagger)
[FAQ](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/FAQ)
🏆 Épicos & User Stories
Confira os principais épicos, user stories e critérios de aceite do projeto na página [Épicos & User Stories](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Epicos-e-User-Stories).

🤝 Como Contribuir
Sugestões, dúvidas ou melhorias são sempre bem-vindas!

Veja como contribuir na página [Contribuição](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/Vitor/.vscode/extensions/stackspotai.stackspotai-3.5.4/packages/webview/Contribuicao).

💡 Dica: Use o menu lateral para navegar entre as seções da Wiki.