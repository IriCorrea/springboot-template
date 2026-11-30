---
mode: agent
description: Cria um novo recurso REST CRUD completo seguindo o fluxo Contract-First OpenAPI do projeto
---

Implemente um novo recurso REST no projeto seguindo rigorosamente o workflow [`.agents/workflows/novo-recurso.md`](../../.agents/workflows/novo-recurso.md) e as regras em [`.agents/rules/`](../../.agents/rules/):

1. Atualize `src/main/resources/openApi/openapi.yml` com os paths CRUD do recurso (`/api/v1/...`), schemas separados (`*CreateRequest`, `*UpdateRequest`, `*Response`, paginação) e respostas de erro padrão (`400`, `404`, `409`, `422` usando `ErrorResponse`). Inclua endpoints de soft delete/reativação caso o recurso possua exclusão lógica.
2. Execute a geração de código OpenAPI (`./mvnw generate-sources` ou `.\mvnw.cmd generate-sources`).
3. Crie a entidade JPA (`*Entity`) com JPA Auditing (`@CreatedDate`, `@LastModifiedDate`, sem `@Data`) e o `*Repository`.
4. Crie o `*Mapper` com `@Mapper(componentModel = "spring")`.
5. Implemente o `*Service` (`@RequiredArgsConstructor`, `@Transactional`) e o tratamento de exceções no `@RestControllerAdvice` se necessário.
6. Implemente o `*Controller` assinando a interface `*Api` gerada, sem expor entidades JPA.
7. Gere os testes unitários/fatia correspondentes e valide com `./mvnw clean compile` (ou `.\mvnw.cmd clean compile`).
