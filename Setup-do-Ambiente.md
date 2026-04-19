# Setup do Ambiente

## Pré-requisitos

- Node.js instalado
- .NET SDK instalado
- Git instalado
- Conta no Supabase
- Editor de código, como VS Code ou Visual Studio

## Clonar o repositório

```bash
git clone https://github.com/Aline-rs/FitProgress.git
```
## Rodar o front-end

```bash
cd frontend
npm install
npm run dev
```

## Rodar o back-end

```bash
cd backend
dotnet restore
dotnet run
```

## Configurar banco de dados

* Criar projeto no Supabase
* Obter string de conexão do PostgreSQL
* Configurar a connection string no projeto back-end

## Variáveis de ambiente

As credenciais do banco e serviços externos não devem ser salvas diretamente no código.
Use variáveis de ambiente ou arquivos de configuração locais.