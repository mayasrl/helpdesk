# Projeto HelpDesk - Sistema de Gerenciamento de Chamados

**Desenvolvido por:** Maria Silveira

Este é um sistema completo de gerenciamento de chamados (HelpDesk) com frontend React e backend Node.js/Express. O sistema possui três tipos de usuários (Admin, Técnico, Cliente), autenticação JWT e utiliza um banco de dados PostgreSQL com Prisma.

## Funcionalidades

- **Autenticação:** Login e registro de usuários com JWT.
- **Perfis de Usuário:**
  - **Admin:** Gerencia usuários, serviços e chamados.
  - **Técnico:** Atende aos chamados atribuídos.
  - **Cliente:** Abre e acompanha seus chamados.
- **Gerenciamento de Chamados:** Criação, atribuição, atualização de status e acompanhamento de chamados.
- **Gerenciamento de Serviços:** Criação e edição de serviços oferecidos.
- **Dashboard:** Visualização de estatísticas e informações relevantes para cada tipo de usuário.

## Tecnologias Utilizadas

**Backend:**
- Node.js
- Express
- Prisma
- PostgreSQL
- JWT (JSON Web Token)

**Frontend:**
- React
- Vite
- Tailwind CSS
- shadcn/ui
- Lucide Icons
- Recharts
- Axios
- React Hook Form
- Zod

## Como Executar o Projeto

### Pré-requisitos

- Node.js (v18 ou superior)
- npm ou pnpm
- Docker (para o banco de dados PostgreSQL)

### Backend

1. Navegue até a pasta `backend`:
   ```bash
   cd backend
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Crie um arquivo `.env` na raiz da pasta `backend` e adicione a seguinte variável de ambiente:
   ```
   DATABASE_URL="postgresql://user:password@localhost:5432/helpdesk?schema=public"
   ```

4. Inicie o banco de dados com Docker:
   ```bash
   docker-compose up -d
   ```

5. Execute as migrações do Prisma:
   ```bash
   npx prisma migrate dev --name init
   ```

6. (Opcional) Popule o banco de dados com dados de teste:
   ```bash
   npm run prisma:seed
   ```

7. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```

O servidor backend estará rodando em `http://localhost:3002`.

### Frontend

1. Navegue até a pasta `frontend`:
   ```bash
   cd frontend
   ```

2. Instale as dependências:
   ```bash
   pnpm install
   ```

3. Crie um arquivo `.env` na raiz da pasta `frontend` e adicione a seguinte variável de ambiente:
   ```
   VITE_API_URL=http://localhost:3002/api
   ```

4. Inicie o servidor de desenvolvimento:
   ```bash
   pnpm run dev
   ```

O servidor frontend estará rodando em `http://localhost:5173`.

## Contas de Teste

- **Admin:** `admin@helpdesk.com` / `admin123`
- **Técnico:** `tecnico1@helpdesk.com` / `tecnico123`
- **Cliente:** `cliente1@email.com` / `cliente123`


