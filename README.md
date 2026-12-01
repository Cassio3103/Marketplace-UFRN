# Marketplace-UFRN

Marketplace peer-to-peer para estudantes da UFRN oferecerem e buscarem monitorias, aulas particulares e freelas acadêmicos (revisão de texto, design, TCC, projetos), com busca filtrada por disciplina e categoria de habilidade.

Projeto desenvolvido para a disciplina **DIM0510 — Processos de Software**, com entregas em estilo Scrum (Sprints).

## Equipe

**Coorte de apresentação:** _B_

| Nome | Matrícula | Usuário GitHub |
|---|---|---|
| _Cássio Felipe Paiva Ferreira da Silva_ | _20240058085_ | _@Cassio3103_ |


## Integração com outras disciplinas

_Não há integração._

## Documentação

- Proposta completa: [`docs/proposta.md`](docs/proposta.md)
- Backlog e quadro Kanban:  _https://github.com/users/Cassio3103/projects/5_
- Vídeo de apresentação: _(https://youtu.be/tTVIQaBPh2k)_

## Execução com Docker (recomendada)

Só precisa de Docker e Docker Compose:

```bash
docker compose up --build
```

A API sobe em `http://localhost:8080`, com o PostgreSQL já configurado. Para parar e apagar o banco: `docker compose down -v`.

## Demonstração do fluxo do MVP

Com `docker compose up --build` rodando, em outro terminal:

```bash
# 1. Cadastro (201)
curl -i -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Aluno Teste","email":"aluno@ufrn.edu.br","senha":"senha123"}'

# 2. E-mail fora do domínio (400, mensagem citando @ufrn.edu.br)
curl -i -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Aluno Teste","email":"aluno@gmail.com","senha":"senha123"}'

# 3. Criar anúncio autenticado (201)
curl -i -u aluno@ufrn.edu.br:senha123 -X POST http://localhost:8080/api/anuncios \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Monitoria de Cálculo 1","categoria":"MONITORIA","disciplina":"Cálculo 1","descricao":"Revisão de limites e derivadas","preco":30.00,"disponibilidade":"Seg e qua à tarde","contato":"84999990000"}'

# 4. Buscar todos e filtrar por categoria e disciplina (200)
curl -i -u aluno@ufrn.edu.br:senha123 "http://localhost:8080/api/anuncios"
curl -i -u aluno@ufrn.edu.br:senha123 "http://localhost:8080/api/anuncios?categoria=MONITORIA&disciplina=Cálculo%201"

# 5. Detalhe com link de contato (200) e anúncio inexistente (404)
curl -i -u aluno@ufrn.edu.br:senha123 http://localhost:8080/api/anuncios/1
curl -i -u aluno@ufrn.edu.br:senha123 http://localhost:8080/api/anuncios/99
```

Os dados ficam no volume `pgdata` e sobrevivem a `docker compose down`. Para apagar o banco e recomeçar do zero: `docker compose down -v`.

## Como executar o backend

### Pré-requisitos
- Java 21
- PostgreSQL

### 1. Criar o banco e o usuário

```bash
sudo -u postgres psql
```

```sql
CREATE DATABASE imdconecta;
CREATE USER imdconecta_user WITH PASSWORD 'senha_exemplo';
GRANT ALL PRIVILEGES ON DATABASE imdconecta TO imdconecta_user;
\c imdconecta
GRANT ALL ON SCHEMA public TO imdconecta_user;
\q
```

As tabelas são criadas automaticamente pelo Hibernate quando a aplicação sobe.

### 2. Definir as variáveis de ambiente

```bash
export DB_USERNAME=imdconecta_user
export DB_PASSWORD=senha_exemplo
```

### 3. Subir a aplicação

```bash
cd backend
./mvnw spring-boot:run
```

A API fica em `http://localhost:8080`.

### 4. Rodar os testes

```bash
cd backend
./mvnw test
```

### 5. Testar o cadastro (US1)

Cadastro válido (esperado: `201 Created`):

```bash
curl -i -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Aluno Teste","email":"aluno@ufrn.edu.br","senha":"senha123"}'
```

E-mail fora do domínio (esperado: `400`, com mensagem citando `@ufrn.edu.br`):

```bash
curl -i -X POST http://localhost:8080/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Aluno Teste","email":"aluno@gmail.com","senha":"senha123"}'
```

Repetir o primeiro comando devolve `409 Conflict` (e-mail já cadastrado).

## Integração contínua

O workflow em `.github/workflows/ci.yml` compila e roda os testes a cada push e pull request, usando um Postgres temporário.

## Vídeo da Sprint 1

_https://youtu.be/mvfK4KJYolM_

## Proteção da branch main

A `main` exige pull request e o check `build-e-testes` (lint, build e testes) verde antes do merge, inclusive para administradores. Evidência: o PR #18 quebrou um teste de propósito e teve o merge bloqueado.
