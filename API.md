# API

## Autenticação

### `POST /auth/register`

Cria um novo usuário.

**Exemplo de request:**

```json
{
  "name": "Aline",
  "email": "aline@email.com",
  "password": "123456"
}
```
### `POST /auth/login`

Autentica o usuário e retorna token JWT.

**Exemplo de request:**

```json
{
  "email": "aline@email.com",
  "password": "123456"
}
```
## Registros físicos

### `GET /physical-records`

Lista os registros do usuário autenticado.

### `POST /physical-records`

Cria um novo registro físico.

**Exemplo de request:**

```json
{
  "recordDate": "2026-04-19",
  "weight": 70.5,
  "notes": "Treino consistente durante a semana"
}
```
### `PUT /physical-records/{id}`

Atualiza um registro existente.

### `DELETE /physical-records/{id}`

Remove um registro existente.

## Fotos

### `POST /photos/upload`

Faz upload de uma nova foto.

### `GET /photos`

Lista as fotos do usuário autenticado.

### `DELETE /photos/{id}`

Exclui uma foto do usuário.

## Dashboard

### `GET /dashboard/summary`

Retorna os dados resumidos da dashboard.

**Exemplo de retorno:**

```json
{
  "currentWeight": 70.5,
  "firstWeight": 78.0,
  "difference": -7.5,
  "chartData": [
    { "date": "2026-03-01", "weight": 78.0 },
    { "date": "2026-03-15", "weight": 76.8 },
    { "date": "2026-04-01", "weight": 73.2 }
  ]
}
```