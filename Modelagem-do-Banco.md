# Modelagem do Banco

## Entidades principais

### User

Representa o usuário da plataforma.

**Campos principais:**
- `Id`
- `Name`
- `Email`
- `PasswordHash`
- `CreatedAt`
- `UpdatedAt`

### PhysicalRecord

Representa um registro físico do usuário.

**Campos principais:**
- `Id`
- `UserId`
- `RecordDate`
- `Weight`
- `Notes`
- `CreatedAt`
- `UpdatedAt`

### ProgressPhoto

Representa uma foto de progresso do usuário.

**Campos principais:**
- `Id`
- `UserId`
- `PhysicalRecordId`
- `ImageUrl`
- `CreatedAt`

## Relacionamentos

- Um `User` pode ter vários `PhysicalRecord`
- Um `User` pode ter várias `ProgressPhoto`
- Um `PhysicalRecord` pode ter várias `ProgressPhoto`

## Observações

- Todo registro deve estar vinculado a um usuário
- Toda foto deve estar vinculada a um usuário
- O sistema deve impedir acesso a dados de outros usuários