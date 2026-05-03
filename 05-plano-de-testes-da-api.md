# 05. Plano de Testes da API

## Informacoes comuns do documento

| Campo | Valor |
| --- | --- |
| Identificador unico | PT-API-001 |
| Organizacao emissora | Projeto Receitas da Vo |
| Autor | HugoTorquetti / QA |
| Versao | 1.1 |
| Data | 2026-05-03 |
| Base normativa | ISO/IEC/IEEE 29119-3:2021 - Test documentation |

## Historico de alteracoes

| Versao | Data | Alteracao | Responsavel |
| --- | --- | --- | --- |
| 1.0 | 2026-04-30 | Criacao do plano de testes da API | HugoTorquetti / QA |
| 1.1 | 2026-05-03 | Atualizacao para nova estrutura de epicos (EP01-EP03) e user stories (US01-US10) | HugoTorquetti / QA |

## Introducao

Este Plano de Testes define o planejamento das atividades de teste da API do sistema Receitas da Vo. O documento foi estruturado com base nos elementos de documentacao previstos pela ISO/IEC/IEEE 29119-3 para test management documentation, com adaptacao ao contexto academico e ao uso do GitHub como ferramenta central do projeto.

## Escopo

Estao dentro do escopo:

- endpoints de autenticacao e cadastro
- autenticacao JWT e protecao de rotas
- consulta de receitas
- CRUD administrativo de receitas
- atualizacao parcial de receitas com PATCH
- favoritos, comentarios e avaliacoes
- Swagger/OpenAPI
- testes unitarios, API e smoke
- execucao em CI pelo GitHub Actions

Estao fora do escopo:

- testes de interface web
- testes E2E com Cypress
- testes de BFF
- validacoes visuais do frontend
- testes de carga, performance e seguranca aprofundada

## Referencias

- ISO/IEC/IEEE 29119-2:2021 - Test processes
- ISO/IEC/IEEE 29119-3:2021 - Test documentation
- Swagger da API: `/api-docs`
- Contrato OpenAPI: `/api-docs.json`
- Repositorio: `api-portifolio-pessoal-mentoria`
- Project: Receitas da Vo - API

## Glossario

| Termo | Definicao |
| --- | --- |
| API | Interface de programacao usada para expor as funcionalidades do sistema |
| JWT | Token assinado usado para autenticar requisicoes |
| Soft delete | Exclusao logica do registro, sem remocao fisica do JSON |
| Test case | Caso de teste com condicoes, entradas, passos e resultados esperados |
| Incident report | Registro de incidente, bug ou defeito identificado durante testes |
| VADER | Heuristica para testes de API baseada em Verbo HTTP, Autenticacao/Autorizacao, Dados, Erros e Responsividade |

## Contexto dos testes

A API foi desenvolvida em JavaScript com Express, utilizando banco em memoria persistido em arquivo JSON. A API expoe endpoints REST para autenticacao, consulta de receitas, administracao de receitas e interacoes do usuario.

Os testes sao automatizados com Mocha, Chai e Supertest. A esteira de CI e executada pelo GitHub Actions.

## Suposicoes e restricoes

Suposicoes:

- a API sera executada localmente na porta `3000`
- o arquivo JSON sera restaurado antes dos testes automatizados
- usuarios base admin e usuario comum existem na massa inicial
- os testes automatizados representam a principal evidencia de validacao

Restricoes:

- nao havera banco relacional nesta etapa
- nao havera ambiente dedicado de homologacao
- nao serao executados testes de carga ou seguranca avancada
- a documentacao ficara concentrada na Wiki e nas Issues do GitHub

## Stakeholders

| Papel | Responsabilidade |
| --- | --- |
| PO | Definir regras de negocio e aceite |
| QA | Planejar testes, executar validacoes e registrar defeitos |
| Desenvolvedor | Implementar API, corrigir defeitos e manter testes |
| Professor avaliador | Avaliar processo, documentacao e resultado tecnico |

## Comunicacao de testes

| Informacao | Canal |
| --- | --- |
| Planejamento e estrategia | Wiki da API |
| Casos de teste | Wiki da API e arquivos em `tests` |
| Defeitos | GitHub Issues |
| Evidencias automatizadas | GitHub Actions |
| Status de backlog | GitHub Projects |
| Revisao tecnica | Pull Requests |

## Registro de riscos

| ID | Risco | Impacto | Probabilidade | Mitigacao |
| --- | --- | --- | --- | --- |
| R-001 | JWT configurado com segredo fraco em ambiente real | Alto | Medio | Documentar `JWT_SECRET` e usar variavel de ambiente |
| R-002 | Massa JSON alterada por testes | Medio | Medio | Restaurar database fixture antes/depois das execucoes |
| R-003 | Swagger ficar divergente da API | Alto | Medio | Validar contrato no smoke test e atualizar Wiki a cada mudanca |
| R-004 | PUT e PATCH confundidos durante uso | Medio | Medio | Documentar diferenca e cobrir ambos em testes |
| R-005 | Usuario comum acessar operacoes administrativas | Alto | Baixo | Cobrir cenarios 403 em testes de API |
| R-006 | Endpoint aceitar verbo HTTP indevido | Medio | Baixo | Aplicar heuristica VADER e validar comportamento para metodo nao implementado |
| R-007 | API responder lentamente em fluxo essencial | Medio | Baixo | Definir limite simples de responsividade para smoke tests |

## Estrategia de teste

### Objetivos da estrategia

- validar que a API atende as User Stories US01 a US10 documentadas no Project da API
- reduzir risco de regressao em autenticacao e regras administrativas
- validar comportamento dos endpoints REST
- confirmar a diferenca entre PUT e PATCH
- garantir que visitantes, usuarios e admins tenham acessos corretos
- manter evidencia automatizada

### Itens de teste

| Item | Descricao |
| --- | --- |
| `src/routes/api.js` | Rotas REST da API |
| `src/services/authService.js` | Cadastro, login e JWT |
| `src/services/recipeService.js` | Regras de receitas e interacoes |
| `src/docs/openapi.js` | Contrato Swagger/OpenAPI |
| `src/data/database.json` | Massa base em JSON |
| `.github/workflows` | Esteira de CI |

### Funcionalidades a testar

- cadastro de usuario comum
- login com JWT
- bloqueio de credenciais invalidas
- protecao de rotas autenticadas
- health check e contrato Swagger/OpenAPI (cobertura tecnica)
- listagem de receitas, busca por texto e filtro por categoria
- visualizacao de receita por nivel de acesso (visitante vs. autenticado)
- publicacao de receita por admin
- substituicao completa com PUT e atualizacao parcial com PATCH
- soft delete
- favoritos e avaliacoes
- comentarios

### Funcionalidades fora do escopo

- interface web
- BFF
- fluxo visual de usuario
- testes E2E com Cypress
- teste de performance
- teste de seguranca exploratorio avancado
- teste de compatibilidade entre navegadores

### Niveis e tipos de teste

| Nivel ou tipo | Objetivo | Ferramenta |
| --- | --- | --- |
| Unitario | Validar funcoes isoladas de service | Mocha e Chai |
| API | Validar endpoints, payloads, status code e regras | Supertest, Mocha e Chai |
| Smoke | Validar disponibilidade minima e contrato | Supertest, Mocha e Chai |
| Regressao | Validar que mudancas nao quebraram regras existentes | `npm test` |
| Contrato | Validar exposicao do OpenAPI | Smoke test e Swagger |

### Tecnicas de projeto de teste

| Tecnica | Aplicacao no projeto |
| --- | --- |
| Particionamento de equivalencia | Credenciais validas/invalidas, perfis admin/user/visitante |
| Analise de valor limite | Avaliacao entre 1 e 5 |
| Tabela de decisao | Permissoes por perfil em endpoints administrativos |
| Teste baseado em requisitos | User Stories e criterios Gherkin do Project |
| Teste baseado em risco | Priorizacao de JWT, admin, soft delete e PATCH |
| Teste de contrato | Validacao do Swagger/OpenAPI |
| Heuristica VADER | Verbo HTTP, Autenticacao/Autorizacao, Dados, Erros e Responsividade |

### Aplicacao da heuristica VADER

| Dimensao | Aplicacao na API | Evidencia esperada |
| --- | --- | --- |
| V - Verbo HTTP | Verificar se endpoints respondem ao verbo correto e nao aceitam combinacoes nao implementadas | Testes de API para metodo indevido retornando erro controlado |
| A - Autenticacao e Autorizacao | Validar JWT ausente, JWT invalido, usuario comum, admin e visitante | Testes `401` e `403` |
| D - Dados | Validar payload valido, obrigatorio, invalido, parcial e recurso inexistente | Testes `200`, `201`, `400`, `404` |
| E - Erros | Validar status code e mensagem de erro sem stack trace exposto | Assertions de resposta nos testes negativos |
| R - Responsividade | Validar que endpoints essenciais respondem dentro de limite aceitavel para o contexto academico | Testes smoke com limite de tempo simples |

### Abordagem de automacao

Os testes automatizados serao mantidos no diretorio `tests`.

| Diretorio | Finalidade |
| --- | --- |
| `tests/unit` | Testes unitarios |
| `tests/api` | Testes dos endpoints REST |
| `tests/smoke` | Testes minimos de disponibilidade |
| `tests/fixtures` | Massa controlada |
| `tests/helpers` | Utilitarios de restauracao da base |

Comandos:

```bash
npm test
npm run test:unit
npm run test:api
npm run test:smoke
```

### Dados de teste da estrategia

| Dado | Uso |
| --- | --- |
| `admin@receitasdavo.com` | Validar operacoes administrativas |
| `usuario@receitasdavo.com` | Validar fluxo de usuario comum |
| Receita id `1` | Consultas, favoritos, comentarios, avaliacoes |
| Receita id `2` | Listagem e filtros |
| JWT valido | Acesso autenticado |
| Token invalido | Bloqueio 401 |

### Metricas de teste

| Metrica | Forma de coleta |
| --- | --- |
| Total de testes automatizados | Saida do Mocha |
| Total de testes aprovados | Saida do Mocha/GitHub Actions |
| Total de testes falhos | Saida do Mocha/GitHub Actions |
| Defeitos abertos | GitHub Issues |
| Defeitos fechados | GitHub Issues |
| Cobertura funcional | Mapeamento US x Caso de Teste |
| Tempo de resposta de smoke | Duracao observada em endpoints essenciais |

## Atividades e estimativas

| Atividade | Estimativa | Evidencia esperada |
| --- | --- | --- |
| Planejar testes da API | 2h | Wiki atualizada |
| Especificar casos de teste | 3h | Documento de casos de teste |
| Automatizar testes de API | 4h | Arquivos em `tests/api` |
| Executar regressao local | 30min | Saida do `npm test` |
| Executar CI | 10min | Workflow no GitHub Actions |
| Registrar defeitos | Sob demanda | Issues no GitHub |

## Equipe

| Papel | Responsavel |
| --- | --- |
| QA | HugoTorquetti |
| Desenvolvimento assistido | Codex |
| Revisao e aprovacao | HugoTorquetti |

## Cronograma

| Marco | Data alvo | Status |
| --- | --- | --- |
| API inicial | 2026-04-30 | Concluido |
| Swagger | 2026-04-30 | Concluido |
| Testes automatizados | 2026-04-30 | Concluido |
| Documentacao ISO 29119 | 2026-04-30 | Concluido |
| Reorganizacao de epicos e user stories | 2026-05-03 | Concluido |
| Entrega academica | 2026-05-03 | Planejado |

## Criterios de entrada

- requisitos da API documentados em Epicos e User Stories (EP01-EP03, US01-US10)
- endpoints disponiveis no Swagger
- ambiente local com dependencias instaladas
- massa de teste inicial disponivel
- scripts de teste configurados no `package.json`

## Criterios de saida

- todos os testes automatizados executados com sucesso
- Swagger acessivel e coerente com endpoints implementados
- Wiki contendo plano, estrategia e casos de teste
- CI executado com sucesso no GitHub Actions
- dimensoes VADER documentadas e refletidas nos casos de teste aplicaveis
- defeitos criticos ou altos resolvidos ou explicitamente documentados

## Entregaveis de teste

- Plano de Testes da API
- Estrategia de Testes da API
- Especificacao dos Casos de Teste
- Testes automatizados unitarios, API e smoke
- Evidencias de execucao via GitHub Actions
- Issues de defeitos, quando aplicavel
