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
