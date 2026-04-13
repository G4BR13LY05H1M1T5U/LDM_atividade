
# MergeSkills API — Rotas

Base: http://localhost:8080

Configuração mínima necessária

- `SUPABASE_URL` — URL do projeto Supabase (ex.: https://xyz.supabase.co)
- `SUPABASE_KEY` — Chave do Supabase (anon/public ou service key)
- `PORT` — (opcional) porta do servidor (padrão `8080`)

O servidor busca `SUPABASE_URL`/`SUPABASE_KEY` em: system properties -> env vars -> `local.properties`.

Resumo das rotas (métodos GET/POST implementados)

Health

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET / | Raiz, mensagem simples | - |
| GET /api/health | Health check | - |

Courses

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/courses | Lista todos os cursos | - |

Lessons

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/courses/{id}/lessons | Lista lições do curso `{id}` | `id` (courseId) |

Users

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/users | Lista usuários | - |

Questions

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/questions | Lista perguntas | - |

Question Attempts

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/question_attempts | Retorna todas as tentativas de resposta | - |

Lesson Progress

| Rota | Descrição | Parâmetros |
|---|---|---|
| GET /api/lesson_progress | Retorna todos os registros de progresso | - |

Exemplos de requisição (curl)

```bash
# Raiz
curl http://localhost:8080/

# Health
curl http://localhost:8080/api/health

# Courses (listar)
curl http://localhost:8080/api/courses

# Course lessons (ex.: course id 1)
curl http://localhost:8080/api/courses/1/lessons

# Users
curl http://localhost:8080/api/users

# Questions
curl http://localhost:8080/api/questions

# Question attempts
curl http://localhost:8080/api/question_attempts

# Lesson progress
curl http://localhost:8080/api/lesson_progress
```

Bruno Lopes de Souza


