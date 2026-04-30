# 01. Visao da API

A API concentra as regras e dados do dominio Receitas da Vo.

Responsabilidades:

- autenticacao com JWT
- cadastro de usuarios
- consulta de receitas
- regra de previa para visitante
- regra de receita completa para usuario autenticado
- CRUD administrativo de receitas
- favoritos, comentarios e avaliacoes
- documentacao OpenAPI

O frontend e o Backend For Frontend consomem esta API pelo endpoint base:

```text
http://localhost:3000/api
```

Autenticacao:

- o login retorna um JWT assinado
- rotas protegidas esperam o header `Authorization: Bearer <token>`
- a chave de assinatura pode ser configurada pela variavel de ambiente `JWT_SECRET`
- o tempo de expiracao pode ser configurado pela variavel de ambiente `JWT_EXPIRES_IN`
