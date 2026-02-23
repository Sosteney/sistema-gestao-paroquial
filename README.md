# Sistema de Transferências Paroquiais (ECC) ⛪

Um sistema simples e elegante para gerenciar requisições de transferência de casais entre paróquias, criado para facilitar o trabalho de equipes dirigentes como o ECC.

## 🚀 Como instalar no seu Servidor (Via Easypanel)

Este projeto foi desenhado para ser hospedado via [Easypanel.io](https://easypanel.io) usando o PocketBase como banco de dados.

### 1. Configurar o Banco de Dados (PocketBase)
1. No seu Easypanel, instale um serviço do tipo **PocketBase** a partir dos Templates.
2. Crie sua conta de administrador e faça login no PocketBase.
3. Vá em **Settings > Import collections**, clique em "Load from JSON file" e envie o arquivo `pb_schema.json` que está neste repositório.
4. Revise suas *API Rules* para garantir que as tabelas estejam acessíveis conforme necessário.

### 2. Configurar o Front-end (Telas)
1. Antes de publicar, você precisa editar os arquivos `index.html` e `admin.html` deste repositório e alterar a URL `https://SEU_POCKETBASE_AQUI` para o link real do seu PocketBase recém-criado.
2. No seu Easypanel, crie um novo **App**.
3. Na aba **Source** (Fonte), conecte a sua conta do GitHub e selecione este repositório (após você ter feito um fork ou clone dele para a sua conta).
4. Em **Build Method**, selecione `Dockerfile`.
5. Clique em **Save** e depois em **Deploy**.

Pronto! O Easypanel lerá o Dockerfile e criará o servidor Nginx automaticamente com as telas do sistema!