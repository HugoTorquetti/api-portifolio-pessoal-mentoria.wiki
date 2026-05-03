# 07. Casos de Teste da API

## Informacoes comuns do documento

| Campo | Valor |
| --- | --- |
| Identificador unico | CT-API-001 |
| Organizacao emissora | Projeto Receitas da Vo |
| Autor | HugoTorquetti / QA |
| Autoridade de aprovacao | HugoTorquetti |
| Status | Aprovado |
| Versao | 1.2 |
| Data | 2026-05-03 |
| Documento relacionado | PT-API-001 - Plano de Testes da API |
| Base normativa | ISO/IEC/IEEE 29119-3:2021 - Test documentation |

## Historico de alteracoes

| Versao | Data | Alteracao | Responsavel |
| --- | --- | --- | --- |
| 1.0 | 2026-04-30 | Criacao da especificacao dos casos de teste da API | HugoTorquetti / QA |
| 1.1 | 2026-05-03 | Atualizacao dos itens de cobertura para nova estrutura (US01-US10); consolidacao de COV-006/007 em US04, COV-008/009 em US05, COV-011/012 em US07, COV-015/017 em US09 | HugoTorquetti / QA |
| 1.2 | 2026-05-03 | Remocao dos campos Cobertura e Heuristica; inclusao do campo Rastreabilidade com referencia as Regras de Negocio; remocao do quadro de Itens de cobertura | HugoTorquetti / QA |

## Introducao

Este documento especifica os casos de teste da API Receitas da Vo. A estrutura segue os elementos de uma Test Case Specification da ISO/IEC/IEEE 29119-3, adaptada para o contexto do projeto e complementada por rastreabilidade para User Stories, endpoints e testes automatizados.

## Escopo

Os casos cobrem:

- autenticacao e cadastro
- autorizacao por perfil
- consulta de receitas
- CRUD administrativo de receitas
- interacoes do usuario
- health check e Swagger

## Referencias

- Plano de Testes da API: PT-API-001
- Estrategia de Testes da API: secao "Estrategia de teste" do Plano de Testes
- Project: Receitas da Vo - API
- Swagger: `/api-docs`
- Testes automatizados: `tests/unit`, `tests/api`, `tests/smoke`

## Casos de teste

### CT-API-001 - Validar health check

| Campo | Valor |
| --- | --- |
| Objetivo | Verificar se a API responde ao endpoint de saude |
| Prioridade | Alta |
| Rastreabilidade | Cobertura tecnica |
| Pre-condicoes | API em execucao |
| Dados de teste | N/A |
| Procedimento | Enviar `GET /api/health` |
| Resultado esperado | Status `200` e body indicando API disponivel |
| Automacao | `tests/smoke/health.test.js` |

### CT-API-002 - Validar contrato OpenAPI

| Campo | Valor |
| --- | --- |
| Objetivo | Verificar se o contrato OpenAPI esta disponivel |
| Prioridade | Alta |
| Rastreabilidade | Cobertura tecnica |
| Pre-condicoes | API em execucao |
| Dados de teste | N/A |
| Procedimento | Enviar `GET /api-docs.json` |
| Resultado esperado | Status `200` e documento OpenAPI retornado |
| Automacao | `tests/smoke/health.test.js` |

### CT-API-002A - Validar responsividade do health check

| Campo | Valor |
| --- | --- |
| Objetivo | Verificar se um endpoint essencial responde dentro de tempo aceitavel |
| Prioridade | Media |
| Rastreabilidade | VADER - R |
| Pre-condicoes | API em execucao |
| Dados de teste | N/A |
| Procedimento | Enviar `GET /api/health` e medir tempo de resposta |
| Resultado esperado | Status `200` em ate 1000 ms no ambiente de teste |
| Automacao | `tests/smoke/health.test.js` |

### CT-API-002B - Validar verbo HTTP indevido em rota conhecida

| Campo | Valor |
| --- | --- |
| Objetivo | Verificar se a API nao aceita verbo HTTP nao implementado para rota conhecida |
| Prioridade | Media |
| Rastreabilidade | VADER - V |
| Pre-condicoes | API em execucao |
| Dados de teste | N/A |
| Procedimento | Enviar `PATCH /api/health` |
| Resultado esperado | Status `404` e mensagem controlada de recurso nao encontrado |
| Automacao | `tests/smoke/health.test.js` |

### CT-API-003 - Cadastrar usuario comum com sucesso

| Campo | Valor |
| --- | --- |
| Objetivo | Validar cadastro de visitante como usuario comum |
| Prioridade | Alta |
| Rastreabilidade | RN-01 |
| Pre-condicoes | Email ainda nao cadastrado |
| Dados de teste | Nome, email valido e senha |
| Procedimento | Enviar `POST /api/auth/register` |
| Resultado esperado | Status `201`, role `user` e senha nao exposta |
| Automacao | `tests/api/auth.test.js` |

### CT-API-004 - Bloquear cadastro com email invalido

| Campo | Valor |
| --- | --- |
| Objetivo | Validar regra de formato de email |
| Prioridade | Alta |
| Rastreabilidade | RN-01 |
| Pre-condicoes | API em execucao |
| Dados de teste | `luke@jedi` |
| Procedimento | Enviar `POST /api/auth/register` com email invalido |
| Resultado esperado | Status `400` e mensagem de email invalido |
| Automacao | `tests/api/auth.test.js` |

### CT-API-005 - Login com JWT valido

| Campo | Valor |
| --- | --- |
| Objetivo | Validar login e emissao de JWT |
| Prioridade | Alta |
| Rastreabilidade | RN-01 |
| Pre-condicoes | Usuario cadastrado na massa |
| Dados de teste | `usuario@receitasdavo.com` / `usuario123` |
| Procedimento | Enviar `POST /api/auth/login` |
| Resultado esperado | Status `200`, usuario retornado e token JWT em tres partes |
| Automacao | `tests/api/auth.test.js` |

### CT-API-006 - Bloquear rota protegida com JWT invalido

| Campo | Valor |
| --- | --- |
| Objetivo | Validar bloqueio de acesso nao autenticado |
| Prioridade | Alta |
| Rastreabilidade | RN-01 |
| Pre-condicoes | API em execucao |
| Dados de teste | `Bearer token-invalido` |
| Procedimento | Enviar requisicao para rota protegida |
| Resultado esperado | Status `401` e operacao nao executada |
| Automacao | `tests/api/auth.test.js` |

### CT-API-007 - Listar receitas ativas

| Campo | Valor |
| --- | --- |
| Objetivo | Validar listagem de receitas em formato de previa |
| Prioridade | Alta |
| Rastreabilidade | RN-02 |
| Pre-condicoes | Existem receitas ativas |
| Dados de teste | Massa inicial do JSON |
| Procedimento | Enviar `GET /api/recipes` |
| Resultado esperado | Status `200` e lista sem campos completos da receita |
| Automacao | `tests/unit/recipeService.test.js` |

### CT-API-008 - Filtrar receitas por categoria

| Campo | Valor |
| --- | --- |
| Objetivo | Validar filtro por categoria |
| Prioridade | Media |
| Rastreabilidade | RN-02 |
| Pre-condicoes | Existem receitas categorizadas |
| Dados de teste | Categoria `Bolos` |
| Procedimento | Enviar `GET /api/recipes?category=Bolos` |
| Resultado esperado | Retornar somente receitas da categoria informada |
| Automacao | `tests/unit/recipeService.test.js` |

### CT-API-009 - Consultar previa como visitante

| Campo | Valor |
| --- | --- |
| Objetivo | Garantir que visitante nao acessa receita completa |
| Prioridade | Alta |
| Rastreabilidade | RN-02 |
| Pre-condicoes | Visitante sem token |
| Dados de teste | Receita id `1` |
| Procedimento | Enviar `GET /api/recipes/1` sem Authorization |
| Resultado esperado | Status `200`, access `preview` e sem campo `steps` |
| Automacao | `tests/api/recipesAsUser.test.js` |

### CT-API-010 - Consultar receita completa autenticado

| Campo | Valor |
| --- | --- |
| Objetivo | Validar acesso completo a receita por usuario autenticado |
| Prioridade | Alta |
| Rastreabilidade | RN-02 |
| Pre-condicoes | Usuario autenticado com JWT valido |
| Dados de teste | Receita id `1` |
| Procedimento | Enviar `GET /api/recipes/1` com Bearer token |
| Resultado esperado | Status `200`, access `complete` e campos completos da receita |
| Automacao | `tests/api/recipesAsUser.test.js` |

### CT-API-011 - Publicar receita como admin

| Campo | Valor |
| --- | --- |
| Objetivo | Validar publicacao de receita por admin |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado |
| Dados de teste | Payload completo de receita |
| Procedimento | Enviar `POST /api/recipes` |
| Resultado esperado | Status `201` e receita criada |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-012 - Substituir receita completa com PUT

| Campo | Valor |
| --- | --- |
| Objetivo | Validar substituicao completa de receita |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado e receita existente |
| Dados de teste | Payload com todos os campos obrigatorios |
| Procedimento | Enviar `PUT /api/recipes/1` |
| Resultado esperado | Status `200` e receita atualizada |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-013 - Bloquear PUT parcial

| Campo | Valor |
| --- | --- |
| Objetivo | Garantir que PUT exige payload completo |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado |
| Dados de teste | Payload apenas com `title` |
| Procedimento | Enviar `PUT /api/recipes/1` |
| Resultado esperado | Status `400` e mensagem de campos obrigatorios |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-014 - Atualizar parcialmente receita com PATCH

| Campo | Valor |
| --- | --- |
| Objetivo | Validar atualizacao parcial de receita |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado e receita existente |
| Dados de teste | Payload apenas com `title` |
| Procedimento | Enviar `PATCH /api/recipes/1` |
| Resultado esperado | Status `200`, titulo atualizado e demais campos preservados |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-015 - Bloquear PATCH sem campos validos

| Campo | Valor |
| --- | --- |
| Objetivo | Validar rejeicao de payload sem campos aceitos |
| Prioridade | Media |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado |
| Dados de teste | Payload com `id` |
| Procedimento | Enviar `PATCH /api/recipes/1` |
| Resultado esperado | Status `400` e lista de campos permitidos |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-016 - Excluir receita com soft delete

| Campo | Valor |
| --- | --- |
| Objetivo | Validar exclusao logica de receita |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Admin autenticado e receita ativa |
| Dados de teste | Receita id `1` |
| Procedimento | Enviar `DELETE /api/recipes/1` |
| Resultado esperado | `deletedAt` preenchido e receita fora da listagem publica |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-017 - Bloquear usuario comum em operacao admin

| Campo | Valor |
| --- | --- |
| Objetivo | Validar controle de autorizacao |
| Prioridade | Alta |
| Rastreabilidade | RN-03 |
| Pre-condicoes | Usuario comum autenticado |
| Dados de teste | Token de `usuario@receitasdavo.com` |
| Procedimento | Tentar criar, alterar ou excluir receita |
| Resultado esperado | Status `403` |
| Automacao | `tests/api/recipesAsAdmin.test.js` |

### CT-API-018 - Favoritar e remover favorito

| Campo | Valor |
| --- | --- |
| Objetivo | Validar fluxo de favoritos |
| Prioridade | Media |
| Rastreabilidade | RN-04 |
| Pre-condicoes | Usuario autenticado e receita existente |
| Dados de teste | Receita id `1` |
| Procedimento | Enviar `POST /favorite` e depois `DELETE /favorite` |
| Resultado esperado | Receita adicionada e depois removida dos favoritos |
| Automacao | `tests/api/recipesAsUser.test.js` |

### CT-API-019 - Comentar, editar e excluir comentario

| Campo | Valor |
| --- | --- |
| Objetivo | Validar ciclo de vida de comentarios |
| Prioridade | Alta |
| Rastreabilidade | RN-05 |
| Pre-condicoes | Usuario autenticado e receita existente |
| Dados de teste | Texto do comentario |
| Procedimento | Criar, editar e excluir comentario |
| Resultado esperado | Comentario criado, atualizado e removido conforme permissao |
| Automacao | `tests/api/recipesAsUser.test.js` |

### CT-API-020 - Bloquear usuario comum em comentario de terceiro

| Campo | Valor |
| --- | --- |
| Objetivo | Validar regra de autoria em comentarios |
| Prioridade | Alta |
| Rastreabilidade | RN-05 |
| Pre-condicoes | Comentario criado por outro usuario |
| Dados de teste | Dois usuarios comuns |
| Procedimento | Tentar editar ou excluir comentario de terceiro |
| Resultado esperado | Status `403` |
| Automacao | `tests/api/recipesAsUser.test.js` |

### CT-API-021 - Avaliar receita

| Campo | Valor |
| --- | --- |
| Objetivo | Validar criacao de avaliacao |
| Prioridade | Media |
| Rastreabilidade | RN-06 |
| Pre-condicoes | Usuario autenticado e receita existente |
| Dados de teste | `value: 5` |
| Procedimento | Enviar `POST /api/recipes/1/ratings` |
| Resultado esperado | Status `201` e avaliacao registrada |
| Automacao | `tests/api/recipesAsUser.test.js` |

## Rastreabilidade dos testes automatizados

| Arquivo | Casos de teste |
| --- | --- |
| `tests/smoke/health.test.js` | CT-API-001, CT-API-002, CT-API-002A, CT-API-002B |
| `tests/api/auth.test.js` | CT-API-003, CT-API-004, CT-API-005, CT-API-006 |
| `tests/api/recipesAsAdmin.test.js` | CT-API-011, CT-API-012, CT-API-013, CT-API-014, CT-API-015, CT-API-016, CT-API-017 |
| `tests/api/recipesAsUser.test.js` | CT-API-009, CT-API-010, CT-API-018, CT-API-019, CT-API-020, CT-API-021 |
| `tests/unit/recipeService.test.js` | CT-API-007, CT-API-008 |

## Resultado esperado da suite

Ao executar:

```bash
npm test
```

Resultado esperado:

- testes unitarios aprovados
- testes de API aprovados
- testes smoke aprovados
- nenhuma falha critica pendente
