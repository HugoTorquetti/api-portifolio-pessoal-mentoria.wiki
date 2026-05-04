# 05. Plano e Estratégia de Testes Adaptada da API

## Informacoes comuns do documento

| Campo | Valor |
| --- | --- |
| Identificador unico | PT-API-001 |
| Organizacao emissora | Projeto Receitas da Vo |
| Autor | HugoTorquetti / QA |
| Versao | 1.2 |
| Data | 2026-05-03 |
| Base normativa | ISO/IEC/IEEE 29119-3:2021 - Test documentation |

## Historico de alteracoes

| Versao | Data | Alteracao | Responsavel |
| --- | --- | --- | --- |
| 1.0 | 2026-04-30 | Criacao do plano de testes da API | HugoTorquetti / QA |
| 1.1 | 2026-05-03 | Atualizacao para nova estrutura de epicos (EP01-EP03) e user stories (US01-US10) | HugoTorquetti / QA |
| 1.2 | 2026-05-03 | Atualizacao para nova estrutura do Plano de testes e Estratégia de Testes Adaptada da API | HugoTorquetti / QA |

## Épico e Estimativa Geral de Esforço em Testes

Garantir que a API Receitas da Vó atenda aos requisitos funcionais e não funcionais para gerar um sistema de cadastro e manutenção de receitas, usuários e Interações. O objetivo da API é ser consumida por aplicação web para criar um modelo de caderno de receitas digital, com controle de acesso via token JWT e organização por categorias de receita.

Esforço: Médio

## User Stories e Estimativa de Esforço em Testes


| Código | Descrição | Esforço |
| --- | --- | --- |
| US01 | Cadastrar usuário comum | 2h
| US02 | Autenticar usuário com JWT | 1h
| US03 | Proteger rotas autenticadas | 2h
| US04 | Listar, buscar e filtrar receitas | 2h
| US05 | Visualizar receita por nível de acesso | 1h
| US06 | Publicar receitas como admin | 2h
| US07 | Atualizar receita (total ou parcial) | 2h
| US08 | Excluir receita com soft delete | 1h
| US09 | Favoritar e avaliar receita | 2h
| US10 | Gerenciar comentários | 2h

## Casos de Teste e Camadas

### US01/ US02/ US03: Cadastro e Autenticação

| ID | Condição | Resultado Esperado | Camada
| --- | --- | --- | --- |
| CT-API-003 | Cadastrar usuário comum com sucesso | Status 201, role user e senha não exposta | API
| CT-API-004 | Bloquear cadastro com email inválido | Status 400 e mensagem de email inválido | API
| CT-API-005 | Login com JWT válido | Status 200, usuário retornado e token JWT em três partes | API
| CT-API-006 | Bloquear rota protegida com JWT inválido | Status 401 e operação não executada | API

### US04/ US05/ US06/ US07/ US08: Publicação e Gerenciamento de Receitas

| ID | Condição | Resultado Esperado | Camada
| --- | --- | --- | --- |
| CT-API-007 | Listar receitas ativas | Status 200 e lista sem campos completos da receita | API
| CT-API-008 | Filtrar receitas por categoria | Retornar somente receitas da categoria informada | API
| CT-API-009 | Consultar prévia como visitante | Status 200, access preview e sem compo steps | API
| CT-API-010 | Consultar receita completa autenticado | Status 200, access complete e campos completos da receita | API
| CT-API-011 | Publicar receita como admin | Status 201 e receita criada | API
| CT-API-012 | Substituir receita completa com PUT | Status 200 e receita atualizada | API
| CT-API-013 | Bloquear PUT parcial | Status 400 e mensagem de campos obrigatórios | API
| CT-API-014 | Atualizar parcialmente receita com PATCH | Status 200, título atualizado e demais campos preservados | API
| CT-API-015 | Bloquear PATCH sem campos válidos | Status 400 e lista de campos permitidos | API
| CT-API-016 | Excluir receita com soft delete | deletedAt preenchido e receita fora da listagem pública | API
| CT-API-017 | Bloquear usuário comum em operação admin | Status 403 | API


### US09/ US10: Publicação e Gerenciamento de Interações

| ID | Condição | Resultado Esperado | Camada |
| --- | --- | --- | --- |
| CT-API-018 | Favoritar e remover favorito | Receita adicionada e depois removida dos favoritos | API 
| CT-API-019 | Comentar, editar e excluir comentário | Comentário criado, atualizado e removido conforme permissão | API
| CT-API-020 | Bloquear usuário comum em comentário de terceiro | Status 403 | API
| CT-API-021 | Avaliar receita | Status 201 e avaliação registrada | API |

## Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
| --- | --- | --- |
| Segurança | Acessar endpoints protegidos sem token | A API deve retornar erro 401
| Segurança | Enviar token expirado ou inválido | A API deve retornar erro 401 com mensagem clara
| Segurança | Verificar se a senha é armazenada em texto puro | A senha deve estar sempre protegida por hash

## Automação de Testes

As automações estão especificadas em cada caso de testes

## Mapeamento dos Dados de Teste

Os dados de testes estão especificados em cada caso de testes e mapeados
no diretório fixtures da automação de testes

## Defeitos Conhecidos

| ID | Defeito | Camada
| --- | --- | --- |
| BUG-01 | Cadastro aceita e-mail sem TLD válido | API

