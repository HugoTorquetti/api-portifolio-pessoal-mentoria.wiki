# 02. Endpoints e Swagger

Com a API em execucao, a documentacao Swagger fica disponivel em:

```text
http://localhost:3000/api-docs
```

O contrato OpenAPI em JSON fica disponivel em:

```text
http://localhost:3000/api-docs.json
```

Health check:

```text
GET /api/health
```

Principais grupos de endpoints:

- autenticacao: `/api/auth/register`, `/api/auth/login`
- receitas: `/api/recipes`
- favoritos: `/api/recipes/:id/favorite`, `/api/me/favorites`
- comentarios: `/api/recipes/:id/comments`
- avaliacoes: `/api/recipes/:id/ratings`

Endpoints de autenticacao:

- `POST /api/auth/register`: cadastra um visitante como usuario comum
- `POST /api/auth/login`: autentica o usuario e retorna um JWT

Para testar endpoints protegidos no Swagger, use o botao `Authorize` e informe o JWT retornado no login.

Endpoints principais de receitas:

- `GET /api/recipes`: lista receitas ativas em formato de previa
- `GET /api/recipes/:id`: consulta detalhes da receita, com previa para visitante e receita completa para usuario autenticado
- `POST /api/recipes`: publica uma nova receita, permitido apenas para admin
- `PUT /api/recipes/:id`: substitui uma receita existente, exigindo todos os campos obrigatorios
- `PATCH /api/recipes/:id`: atualiza parcialmente uma receita existente, permitindo enviar apenas os campos que precisam ser alterados
- `DELETE /api/recipes/:id`: exclui uma receita com soft delete, permitido apenas para admin
