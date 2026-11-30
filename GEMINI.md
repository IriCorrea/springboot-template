# Diretrizes do Projeto — `springboot-template`

Template padrão para desenvolvimento de APIs REST em **Spring Boot** seguindo a abordagem **Contract-First (OpenAPI)**.

> **Contexto adicional:** Caso exista o arquivo `AGENTS.md` na raiz do repositório (gerado via mapeamento local), consulte-o como fonte primária de mapa arquitetural e estado atual dos módulos.

## Stack & Versões Principais
- **Linguagem:** Java 21
- **Framework:** Spring Boot `4.2.0` (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`)
- **Banco de Dados:** MySQL (`com.mysql:mysql-connector-j`)
- **Produtividade & Mapeamento:** Lombok + MapStruct (`1.6.3`) + `lombok-mapstruct-binding` (`0.2.0`)
- **Contract-First:** OpenAPI 3.0+ (`openapi-generator-maven-plugin` `7.28.0` com `useSpringBoot4=true`, `interfaceOnly=true`, `useTags=true`)
- **Auditoria JPA:** Habilitada em `JpaAuditingConfig` (`@EnableJpaAuditing`)

## Pacote Base & Convenção de Estrutura
Pacote raiz: `oi.github.irianecorrea.springboot_template`

- **Já existente no template:**
  - `config/` — Configurações de infraestrutura (`JpaAuditingConfig`)
  - `api/` e `dto/` *(gerados em `target/generated-sources/openapi`)* — Interfaces `*Api` e DTOs gerados a partir de `src/main/resources/openApi/openapi.yml` (nunca edite arquivos gerados manualmente)
- **Convenção para novos recursos (criados sob demanda):**
  - `controller/` — Implementações das interfaces `*Api` geradas pelo OpenAPI
  - `service/` — Regras de negócio e controle transacional (`@Transactional`)
  - `repository/` — Interfaces Spring Data JPA (`JpaRepository`)
  - `domain/` (ou `entity/`) — Entidades JPA (`*Entity`) isoladas da camada HTTP
  - `mapper/` — Interfaces MapStruct (`@Mapper(componentModel = "spring")`)
  - `exception/` — Exceções de domínio e `@RestControllerAdvice`

## Comandos Principais
- **Gerar código OpenAPI e compilar:** `./mvnw clean compile` (Windows: `.\mvnw.cmd clean compile`)
- **Executar testes:** `./mvnw test` (Windows: `.\mvnw.cmd test`)
- **Executar aplicação local:** `./mvnw spring-boot:run` (requer `DB_NAME` e, se o banco exigir senha, `DB_PASSWORD`)

## Regras e Workflows Locais
- Padrões de código Java/Spring: [`.agents/rules/code-style.md`](.agents/rules/code-style.md)
- Convenções REST e OpenAPI: [`.agents/rules/api-conventions.md`](.agents/rules/api-conventions.md)
- Workflow para criar novo recurso CRUD: [`.agents/workflows/novo-recurso.md`](.agents/workflows/novo-recurso.md) (`/novo-recurso`)
