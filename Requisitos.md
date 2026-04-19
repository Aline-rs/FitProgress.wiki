# Requisitos

## Requisitos funcionais

- O sistema deve permitir cadastro de usuário
- O sistema deve permitir login
- O sistema deve permitir cadastro de registros físicos
- O sistema deve permitir upload de fotos
- O sistema deve permitir listar registros e fotos
- O sistema deve permitir editar e excluir registros
- O sistema deve exibir dashboard com dados resumidos
- O sistema deve exibir gráfico de evolução

## Requisitos não funcionais

- A API deve rodar localmente durante o desenvolvimento
- O banco deve estar acessível pela aplicação
- As rotas privadas devem estar protegidas
- O sistema deve exibir mensagens de erro amigáveis
- O sistema deve ser publicável online

## Regras de negócio iniciais

- Cada usuário só pode acessar seus próprios dados
- O `UserId` autenticado deve ser usado para salvar e consultar registros
- Fotos precisam estar associadas ao usuário
- Registros devem ser exibidos em ordem do mais recente para o mais antigo no histórico
- O gráfico deve representar a evolução ao longo do tempo com base nos registros do usuário