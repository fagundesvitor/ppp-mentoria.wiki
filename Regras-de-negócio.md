Claro! Segue a versão das regras de negócio com índice (RN001, RN002, etc.), mantendo a organização e clareza para uso em documentação:

```markdown
# 📜 Regras de Negócio – API de Busca de Jogadores de Futebol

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
