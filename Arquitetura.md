# Arquitetura

## Visão geral

O projeto será dividido em três grandes partes:

- front-end web
- back-end API
- banco de dados

## Front-end

Responsável pelas telas, formulários, autenticação do lado do cliente, consumo da API, exibição da dashboard, histórico e galeria de fotos.

### Stack do front-end

- Next.js
- TypeScript
- Tailwind CSS
- Recharts

## Back-end

Responsável pelas regras de negócio, autenticação, integração com banco de dados, upload de imagens e disponibilização dos endpoints usados pelo front-end.

### Stack do back-end

- ASP.NET Core Web API
- Entity Framework Core
- JWT para autenticação

## Banco de dados

Responsável por armazenar os dados dos usuários, registros físicos e fotos.

### Stack do banco

- PostgreSQL
- Supabase

## Fluxo geral da aplicação

1. O usuário cria uma conta
2. O usuário faz login
3. A API autentica e retorna um token JWT
4. O front-end usa esse token para acessar rotas privadas
5. O usuário cadastra registros físicos e envia fotos
6. A API salva os dados no banco
7. O dashboard consome os dados e monta a visualização gráfica