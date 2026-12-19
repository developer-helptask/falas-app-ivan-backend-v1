# Falas Backend

API REST do portal Falas, construída com NestJS e PostgreSQL.

## Requisitos

- Node.js compatível com NestJS 12
- npm
- Docker Desktop (ou PostgreSQL 17 instalado localmente)

## Configuração local

1. Copie `.env.example` para `.env` e configure `POSTGRES_PASSWORD`, `DATABASE_URL` e `JWT_SECRET`. Use um segredo JWT aleatório com pelo menos 32 caracteres:

   ```powershell
   Copy-Item .env.example .env
   ```

   O exemplo usa a porta `5433` para a conexão local, pois o Docker publica o PostgreSQL nessa porta.

2. Nesta pasta, inicie o banco:

   ```powershell
   docker compose up -d postgres
   ```

3. Nesta pasta, instale dependências e crie as tabelas:

   ```powershell
   npm install --legacy-peer-deps
   npm run db:migrate
   ```

4. Crie o administrador. A senha é solicitada sem aparecer no histórico do shell:

   ```powershell
   $securePassword = Read-Host "Senha do administrador" -AsSecureString
   $env:ADMIN_EMAIL = "admin@exemplo.com"
   $env:ADMIN_PASSWORD = [System.Net.NetworkCredential]::new("", $securePassword).Password
   try {
     npm run admin:create
   } finally {
     Remove-Item Env:ADMIN_EMAIL, Env:ADMIN_PASSWORD
   }
   ```

5. Inicie a API:

   ```powershell
   npm run start:dev
   ```

A API fica em `http://localhost:3000/api`; o frontend Angular usa um proxy de desenvolvimento para encaminhar `/api` à API.
O PostgreSQL fica acessível em `localhost:5433`, pois a porta padrão `5432` já estava ocupada nesta máquina.

## Deploy com Docker Compose / Coolify

O Compose cria dois contêineres na mesma rede: a API acessa o PostgreSQL pelo
nome `postgres` e pela porta interna `5432`. A API aguarda o banco ficar pronto
e aplica as migrações pendentes antes de iniciar.

1. Configure as variáveis no Coolify ou em um arquivo `.env` no servidor:
   - `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`: credenciais e nome do banco.
   - `DOCKER_DATABASE_URL`: URL com as mesmas credenciais, usando `postgres:5432`,
     por exemplo `postgresql://falas_app:SENHA@postgres:5432/falas`.
     Codifique caracteres especiais do usuário e da senha para uso em uma URL.
   - `JWT_SECRET`: segredo aleatório de pelo menos 32 caracteres.
   - `WEB_ORIGIN`: URL pública do frontend, incluindo protocolo e sem barra final.
   - `API_PORT`: porta publicada no servidor (padrão `3000`).
2. No Coolify, crie uma aplicação Docker Compose apontando para este repositório
   e configure o domínio da API para a porta interna `3000`. Ou execute no servidor:

   ```sh
   docker compose up -d --build
   ```

Os volumes `falas-postgres-data` e `falas-uploads` preservam, respectivamente, o
banco e as imagens entre recriações dos contêineres. Faça backup de ambos e não
remova os volumes ao atualizar. A porta `5433` do PostgreSQL também é publicada
no servidor; restrinja seu acesso em produção.

O build usa `--legacy-peer-deps` devido ao conflito existente entre as versões
de `@nestjs/jwt` e NestJS declaradas no projeto. As dependências de
desenvolvimento são instaladas para compilar a API mesmo quando o Coolify
define `NODE_ENV=production` e são removidas antes da imagem final.

Para criar o administrador dentro do contêiner da API, informe o e-mail e leia a
senha sem ecoá-la no terminal:

```bash
export ADMIN_EMAIL=admin@exemplo.com
read -rs ADMIN_PASSWORD
export ADMIN_PASSWORD
docker compose exec -e ADMIN_EMAIL -e ADMIN_PASSWORD api node dist/scripts/create-admin.js
unset ADMIN_EMAIL ADMIN_PASSWORD
```

O `DATABASE_URL` usado pela execução local deve continuar apontando para
`localhost:5433`; o Compose usa `DOCKER_DATABASE_URL` para a rede interna.
Execute apenas uma instância da API durante a aplicação das migrações.

### Contas locais de desenvolvimento

Para criar a conta indicada por `LOCAL_ADMIN_EMAIL` e `LOCAL_ADMIN_PASSWORD` e duas contas demonstrativas de editor, configure essas variáveis no `.env` e execute:

```powershell
$env:NODE_ENV = "development"
npm run db:seed:dev
Remove-Item Env:NODE_ENV
```

O seed recusa qualquer outro `NODE_ENV`. As contas de demonstração `editora@falas.local` e `editor.cidade@falas.local` recebem senhas aleatórias, portanto não são credenciais de login. Crie editores com senhas próprias pelo painel administrativo. Para uma instalação real, use `npm run admin:create` e credenciais fortes; não use a senha simples do seed local.

## Papéis e conteúdo

- **Administrador:** acesso global às editorias, matérias, analytics e gestão de editores.
- **Editor:** acesso apenas às editorias atribuídas pelo administrador. As permissões são verificadas pela API em cada solicitação protegida.
- Matérias são salvas como rascunho até serem publicadas. A página pública usa `/noticias/:slug`.
- O painel registra visualizações de página e de matéria no analytics próprio. Não registra IP nem identificadores pessoais.
- Uploads aceitam PNG, JPEG e WebP de até 5 MB e são armazenados em `uploads/` nesta instalação. Em produção, use volume persistente ou armazenamento de objetos.
- Os formulários públicos salvam mensagens de história e propostas de patrocínio no PostgreSQL; o acesso às caixas de entrada é exclusivo do administrador.
- Patrocínios começam inativos. Só podem ser ativados quando há uma foto ou logotipo; a API pública `/api/partners` retorna apenas patrocinadores ativos.
- O formulário de patrocínio coleta contato, tipo de pessoa, assunto, proposta e, para pessoa jurídica, nome e descrição da empresa. O consentimento para retorno é obrigatório; as rotas públicas têm limite de requisições.

## Scripts

- `npm run build`: compila a API.
- `npm run start:dev`: inicia a API em modo de observação.
- `npm run db:migrate`: aplica as migrações pendentes.
- `npm run admin:create`: cria ou atualiza uma conta administrativa.
- `npm run db:seed:dev`: popula as contas de desenvolvimento; bloqueado fora de `NODE_ENV=development`.
- `npm run test:e2e`: executa o fluxo integrado; exige API e frontend locais ativos e credenciais locais válidas.

Não há cadastro público de administradores. Mantenha `.env` fora do controle de versão e use credenciais exclusivas em produção.
