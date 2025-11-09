Esta página apresenta como acessar, navegar e utilizar a **documentação interativa dos endpoints** da API para consultar situação e características de jogadores de futebol.

---

## 🔎 O que é o Swagger?

O **Swagger** (OpenAPI) é uma interface web interativa que permite visualizar, testar e entender todos os endpoints disponíveis na API, facilitando o desenvolvimento, integração e validação das funcionalidades.

---

## 🚀 Como acessar a Documentação

Após iniciar a API localmente, acesse no seu navegador:

```

http://localhost:3000/api-docs
```

Você verá uma tela semelhante a esta:

![Exemplo da interface Swagger](https://user-images.githubusercontent.com/674621/94369575-7c6b2d00-00c7-11eb-8b1e-2e3b8b6c4a0a.png)
<sub>*Imagem ilustrativa da interface Swagger UI*</sub>

---

## 🗺️ Navegando pelos Endpoints

Na interface do Swagger, você encontrará:

- **Lista de Endpoints:** Todos os caminhos (rotas) disponíveis na API, agrupados por funcionalidade.
- **Métodos HTTP:** GET, POST, PUT, DELETE, etc.
- **Descrição dos Endpoints:** Explicação sobre o que cada rota faz.
- **Parâmetros:** Quais dados devem ser enviados na requisição (query, path, body).
- **Exemplos de Requisição e Resposta:** Modelos prontos para facilitar seus testes.
- **Botão "Try it out":** Permite testar os endpoints diretamente pelo navegador.

---

## 🛡️ Autenticação via Swagger

Alguns endpoints exigem autenticação via token JWT. Para testar endpoints protegidos:

1. Clique no botão **Authorize** no topo da página Swagger.
2. Insira o token JWT no campo solicitado (exemplo: `Bearer seu_token_aqui`).
3. Clique em **Authorize** novamente para aplicar o token nas requisições.

> 💡 Você pode obter um token JWT realizando login via endpoint de autenticação (consulte a seção de autenticação na própria documentação Swagger).

---

## 📝 Exemplos de Uso

### 1. Consultar todos os jogadores

- Acesse o endpoint `GET /jogadores`
- Clique em **Try it out** e depois em **Execute**
- Veja a resposta com a lista de jogadores cadastrados

### 2. Cadastrar um novo jogador

- Acesse o endpoint `POST /jogadores`
- Clique em **Try it out**
- Preencha o corpo da requisição com os dados do jogador
- Clique em **Execute** para enviar

### 3. Autenticar usuário

- Acesse o endpoint `POST /auth/login`
- Informe as credenciais (usuário/senha)
- Copie o token JWT retornado para usar nos demais endpoints protegidos

---

## 🧩 Dicas Rápidas

- Use o Swagger para explorar rapidamente todas as funcionalidades da API sem precisar de ferramentas externas.
- Leia atentamente as descrições e exemplos fornecidos em cada endpoint.
- Se encontrar algum erro ou comportamento inesperado, verifique se está autenticado corretamente.

---

## 📚 Próximos Passos

- Volte ao [Guia de Instalação](../Guia-de-Instalacao) caso precise reconfigurar seu ambiente.
- Consulte as seções de [Exemplos de Uso](../Exemplos) e [Critérios de Aceite](../Criterios-de-Aceite) para mais detalhes práticos.
- Em caso de dúvidas, consulte a seção de [FAQ/Solução de Problemas](https://github.com/fagundesvitor/ppp-mentoria/issues) ou abra uma issue no repositório.