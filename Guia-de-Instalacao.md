🚀 Guia de Instalação
Este guia apresenta o passo a passo para instalar, executar e validar a API para consultar situação e características de jogadores de futebol em seu ambiente local.

⚙️ Pré-requisitos
Antes de começar, certifique-se de ter instalado em sua máquina:

[Node.js (versão 18 ou superior)](https://nodejs.org/)
[Git](https://git-scm.com/)
[k6](https://k6.io/docs/getting-started/installation/) (apenas para testes de performance)
📥 Passo 1: Clonar o Repositório
Abra o terminal e execute:




git clone https://github.com/fagundesvitor/ppp-mentoria.git
cd ppp-mentoria
📦 Passo 2: Instalar as Dependências
No diretório do projeto, instale as dependências com:




npm install
🛡️ Passo 3: Configurar Variáveis de Ambiente
Se necessário, crie um arquivo .env na raiz do projeto para definir variáveis como porta ou segredos JWT. Exemplo:




PORT=3000
JWT_SECRET=sua_chave_secreta
Caso não crie o arquivo .env, valores padrão serão utilizados.

▶️ Passo 4: Iniciar a API
Execute o comando abaixo para rodar a aplicação:




npm start
A API estará disponível em: http://localhost:3000/

📖 Passo 5: Acessar a Documentação
Acesse a documentação interativa dos endpoints via Swagger em:

http://localhost:3000/api-docs

🧪 Testes Automatizados Funcionais
Os testes funcionais garantem que as principais funcionalidades da API estejam corretas, simulando o uso real do sistema.

Ferramenta utilizada: [Cypress](https://www.cypress.io/)
Como executar:
Certifique-se de que as dependências estão instaladas (npm install).
Com a API rodando (npm start), execute:



npm test
O Cypress irá rodar todos os testes automatizados e exibir o resultado no terminal.
Esses testes cobrem cenários como:

Cadastro e autenticação de usuários (admin e executivo)
Cadastro e consulta de jogadores
Validação das regras de negócio e autenticação
Os testes estão localizados na pasta cypress/ do projeto.

🚦 Testes de Performance
Os testes de performance avaliam como a API se comporta sob carga, simulando múltiplos acessos simultâneos.

Ferramenta utilizada: [k6](https://k6.io/)
Como executar:
Instale o k6 em sua máquina.
Execute o comando abaixo na raiz do projeto, substituindo nomedoarquivo pelo nome do arquivo desejado:



k6 run test/performance/nomedoarquivo.test.js
O k6 irá simular múltiplos usuários acessando a API e gerar um relatório detalhado no terminal.
Os scripts de teste estão na pasta test/performance/.

📚 Próximos Passos
Consulte a [Documentação dos Endpoints](http://localhost:3000/api-docs) para conhecer as rotas disponíveis.
Veja exemplos de uso e critérios de aceite nas próximas seções da Wiki.
Em caso de dúvidas ou problemas na instalação, consulte a seção de [FAQ/Solução de Problemas](https://github.com/fagundesvitor/ppp-mentoria/issues) ou abra uma issue no repositório.
Se quiser exemplos práticos dos comandos ou instruções para criar novos testes, é só pedir!