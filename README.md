# Finanças Pessoais PRO

Projeto Java de estudo: API REST para contas, categorias, lançamentos, transferências internas, regras recorrentes, orçamentos e relatórios financeiros. Inclui um front-end SPA em HTML, CSS e JavaScript puro.

> Este repositório é um projeto separado do aplicativo Meu Financeiro atual (Next.js). O ambiente de demonstração contém configurações e dados de exemplo; não utilize dados financeiros reais nem publique a configuração de desenvolvimento.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Back-end | Java 21 · Spring Boot 3.2.5 (BOM) · Spring Web · JPA |
| Banco | PostgreSQL · Flyway |
| Segurança | Spring Security · JWT · BCrypt |
| API | Springdoc OpenAPI · Bean Validation · MapStruct |
| Front-end | HTML · CSS · JavaScript, sem framework |
| Testes | JUnit · MockMvc · Testcontainers |

## Execução local (dados fictícios)

Requisitos: JDK 21, Maven instalado e Docker com Compose v2 para usar o PostgreSQL de exemplo. O Maven instalado é a opção mais direta neste checkout, pois o wrapper depende de arquivos auxiliares não presentes no repositório.

```bash
docker compose up -d db
mvn spring-boot:run
```

A API usa por padrão `http://localhost:8080/api`. A especificação OpenAPI pode ser consultada em `http://localhost:8080/v3/api-docs` e a interface Swagger em `http://localhost:8080/swagger-ui.html`.

Abra o [guia do front-end](financas-pessoais-pro-web/README.md), que inclui o servidor estático e a configuração da URL da API.

As propriedades ficam em [`application.yml`](src/main/resources/application.yml). Para um banco local diferente, configure `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` no ambiente; a propriedade do segredo JWT é `app.security.jwt.secret` (variável Spring `APP_SECURITY_JWT_SECRET`).

### Segurança e persistência

- `V1__init.sql`, `V2__indexes.sql` e `V3__seed.sql`, em [`db/migration`](src/main/resources/db/migration/), descrevem a estrutura, índices e seed de exemplo. O Flyway executa as migrations no banco conectado.
- O [`docker-compose.yml`](docker-compose.yml) é apenas um exemplo local, com banco persistido no volume `pgdata`. Não publique as credenciais ou a chave JWT de exemplo; revise as configurações, o seed e a exposição de portas antes de qualquer deploy.
- O filtro JWT autentica as requisições; o projeto utiliza BCrypt para senhas. Isso não equivale a uma auditoria de segurança.
- Antes de alterar migrations, faça backup e valide com um banco descartável. `docker compose stop` encerra os serviços sem apagar o volume; não use `down -v` se quiser preservar os dados.
- O front armazena token em localStorage; não trate a demonstração como sistema financeiro de produção.

## Arquitetura

```mermaid
flowchart LR
   UI[SPA] --> API[Controllers REST]
   API --> Security[Autenticação JWT]
   API --> Service[Serviços de domínio]
   Service --> Repo[Repositórios JPA]
   Scheduler[Agendador de recorrências] --> Service
   Repo --> DB[(PostgreSQL)]
```

Código Java em [`src/main/java/com/vitor/financas/`](src/main/java/com/vitor/financas/): `auth/` (autenticação), `domain/` (entidades e repositórios), `service/` (regras), `web/` (controllers, DTOs e mapeamento), `scheduler/` (recorrências) e `report/` (relatórios).

## Verificar

```bash
mvn test
```

O teste de integração [`AuthIntegrationTest`](src/test/java/com/vitor/financas/AuthIntegrationTest.java) usa um PostgreSQL descartável via Testcontainers e exercita cadastro e login. Docker precisa estar ativo para executá-lo. O teste não foi reexecutado nesta revisão documental.

Para explorar a API manualmente, use o Swagger com uma conta fictícia, cadastre contas e categorias, crie lançamentos e confira os relatórios. Antes de usar em produção, revise dependências, configuração, autorização por usuário, backup e restauração, e teste esses fluxos com contas isoladas.
