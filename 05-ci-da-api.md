# 04. CI da API

A esteira de CI da API roda no GitHub Actions.

Pipeline:

- checkout do codigo
- setup do Node.js
- instalacao com `npm ci`
- execucao de `npm test`

Arquivo:

```text
.github/workflows/ci.yml
```

Esta esteira valida somente a API. Validacoes de frontend, BFF e Cypress ficam no repositorio frontend/BFF.
