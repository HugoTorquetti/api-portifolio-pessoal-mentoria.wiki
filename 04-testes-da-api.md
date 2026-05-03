# 03. Testes da API

Os testes automatizados da API ficam no diretorio `tests`.

Tipos de teste mantidos neste repositorio:

- unitarios
- API com Supertest, Mocha e Chai
- smoke

Comando geral:

```bash
npm test
```

Comando para testes de API:

```bash
npm run test:api
```

Testes E2E com Cypress ficam no repositorio frontend/BFF.

Cobertura atual de receitas:

- publicacao de receita por admin
- substituicao completa de receita com `PUT`
- bloqueio de `PUT` sem todos os campos obrigatorios
- atualizacao parcial de receita com `PATCH`
- bloqueio de `PATCH` sem campos validos de receita
- bloqueio de operacoes administrativas para usuario comum
- exclusao com soft delete
