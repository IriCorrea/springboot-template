# GitHub Copilot Instructions — `springboot-template`

Este repositório é um template **Spring Boot 4.2 (Java 21)** para APIs REST **Contract-First (OpenAPI 3.0+)**.

> Se o arquivo `AGENTS.md` existir na raiz do projeto, consulte-o para o mapa atualizado de arquitetura e módulos. As diretrizes detalhadas também estão em [`GEMINI.md`](../GEMINI.md) e na pasta [`.agents/`](../.agents/).

## Diretrizes Gerais
- **Pacote base:** `oi.github.irianecorrea.springboot_template`
- **Contract-First obrigatório:** Atualize `src/main/resources/openApi/openapi.yml` antes de criar controllers ou DTOs. Nunca edite classes geradas em `target/generated-sources/openapi` (`api.*` e `dto.*`).
- **Isolamento de domínio:** Nunca exponha entidades JPA (`*Entity`) na API; use DTOs gerados + MapStruct (`@Mapper(componentModel = "spring")`).
- **Injeção de dependências:** Sempre via construtor (`private final` + `@RequiredArgsConstructor`).
- **Persistência:** MySQL em runtime, `open-in-view: false`, JPA Auditing (`@CreatedDate`, `@LastModifiedDate`) habilitado em `JpaAuditingConfig`.
- **Segurança:** Jamais inclua credenciais, nomes reais de banco ou segredos em arquivos versionados; utilize variáveis de ambiente (`${DB_NAME}`, `${DB_PASSWORD:}`).
- **Build & Verificação:** Use `./mvnw clean compile` (ou `.\mvnw.cmd clean compile` no Windows) para validar geração OpenAPI e processadores Lombok + MapStruct.
