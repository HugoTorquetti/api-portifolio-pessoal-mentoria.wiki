# 03. Regras de Negocio

Este documento centraliza as regras de negocio da API Receitas da Vo, extraidas diretamente do codigo-fonte.

---

**RN-01 - Autenticacao e Usuarios**

O cadastro exige nome, e-mail e senha; qualquer campo ausente retorna status 400. O e-mail deve estar em formato valido e ser unico no sistema - formato invalido retorna 400 e e-mail ja cadastrado retorna 409. Todo usuario cadastrado recebe automaticamente o perfil `user`; o perfil `admin` nao pode ser atribuido via cadastro. A senha nunca e retornada nas respostas da API. O login tambem exige e-mail e senha (400 se ausentes) e retorna 401 para credenciais invalidas. O JWT gerado e assinado com `JWT_SECRET` e expira conforme `JWT_EXPIRES_IN` (padrao: 1 hora), carregando `name`, `email`, `role` e `sub` (id do usuario) no payload. O token deve ser enviado no header `Authorization: Bearer <token>`; sua ausencia ou invalidade em rotas protegidas retorna 401. O endpoint `GET /api/recipes/:id` e a unica rota que aceita requisicao sem token (autenticacao opcional).

---

**RN-02 - Receitas - Consulta**

Apenas receitas sem `deletedAt` sao consideradas ativas e aparecem nas consultas publicas. A listagem `GET /api/recipes` retorna somente o preview de cada receita (`id`, `title`, `category`, `summary`). A busca textual (`?search=`) compara o termo contra `title` e `summary` sem diferenciar maiusculas de minusculas; o filtro por categoria (`?category=`) faz correspondencia exata tambem sem diferenciar maiusculas. Quando os dois parametros sao combinados, ambos se aplicam simultaneamente (AND logico). O endpoint `GET /api/recipes/:id` sem autenticacao retorna apenas o preview com `access: preview` e uma mensagem de convite para login; com token valido, retorna a receita completa com `access: complete`. Receita inexistente ou com soft delete retorna status 404.

---

**RN-03 - Receitas - Administracao**

Somente usuarios com perfil `admin` podem criar, atualizar ou excluir receitas; qualquer tentativa de usuario comum retorna status 403. A criacao e a substituicao completa (PUT) exigem os 6 campos obrigatorios: `title`, `category`, `summary`, `successChecklist`, `steps` e `expertTip` - campo ausente retorna 400. A receita criada nasce sempre com `deletedAt: null`, `comments: []` e `ratings: []`. Tanto o PUT quanto o PATCH preservam os campos `id` e `deletedAt` originais, que nao podem ser sobrescritos pelo payload. O PATCH aceita apenas os mesmos 6 campos; campos fora dessa lista sao ignorados, e um payload sem nenhum campo valido retorna 400 com a lista de `allowedFields`. A exclusao e logica (soft delete): o campo `deletedAt` e preenchido com timestamp ISO 8601 e o registro fisico e preservado, mas a receita deixa de aparecer em qualquer consulta.

---

**RN-04 - Favoritos**

Apenas usuarios autenticados podem favoritar ou desfavoritar receitas; sem token retorna 401. Favoritar uma receita inexistente ou com soft delete retorna 404. A operacao e idempotente: favoritar uma receita ja favoritada nao duplica o id na lista. Os favoritos sao armazenados como lista de IDs de receitas no objeto do usuario. A listagem de favoritos retorna apenas receitas ativas em formato preview.

---

**RN-05 - Comentarios**

Apenas usuarios autenticados podem comentar; sem token retorna 401. O texto do comentario e obrigatorio (400 se ausente) e comentar em receita inexistente retorna 404. Cada comentario armazena `id`, `userId`, `userName` e `text`. Somente o autor do comentario ou um admin pode edita-lo ou exclui-lo; qualquer outro usuario recebe 403. A edicao tambem exige texto nao vazio (400 se ausente). Comentario inexistente retorna 404.

---

**RN-06 - Avaliacoes**

Apenas usuarios autenticados podem avaliar receitas; sem token retorna 401. A avaliacao deve ser um numero inteiro entre 1 e 5 - valor invalido retorna 400. Avaliar receita inexistente retorna 404. Cada avaliacao armazena `id`, `userId` e `value`. Multiplas avaliacoes pelo mesmo usuario sao permitidas; nao ha validacao de unicidade por usuario.
