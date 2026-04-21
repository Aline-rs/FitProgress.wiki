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

### Configuração do Supabase

O projeto utiliza o Supabase como banco de dados.

Por segurança, a chave de acesso **não deve ser versionada no repositório**.  
Cada pessoa do time deve configurar essa informação localmente no próprio ambiente.

## Configurações utilizadas

A aplicação lê as seguintes configurações:

- `Supabase:Url`
- `Supabase:Key`

## appsettings.json

O arquivo `appsettings.json` deve conter apenas a URL do projeto, sem a chave secreta:

```json
{
  "Supabase": {
    "Url": "https://seu-projeto.supabase.co"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}

## Variáveis de ambiente

As credenciais do banco e serviços externos não devem ser salvas diretamente no código.
Use variáveis de ambiente ou arquivos de configuração locais.