---
description: Cria um novo recurso REST completo (CRUD) a partir do contrato OpenAPI até testes e validação de build
---

# Workflow: Novo Recurso (`/novo-recurso`)

Siga este passo a passo sempre que criar um novo recurso/endpoint REST no projeto:

1. **Atualizar o Contrato OpenAPI (`src/main/resources/openApi/openapi.yml`)**
   - Defina a `tag` do recurso e os endpoints em `/api/v1/{recursos}` (`POST`, `GET` paginado, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` e, se solicitado, `PATCH /{id}/soft-delete` e `PATCH /{id}/reativar`).
   - Crie schemas separados (`*CreateRequest`, `*UpdateRequest`, `*Response`, `*PageResponse`) e referencie as respostas de erro padrão (`400`, `404`, `409`, `422`) com `ErrorResponse`.

2. **Gerar Interfaces e DTOs**
   - Execute `.\mvnw.cmd generate-sources` (ou `./mvnw generate-sources`) e confirme a geração de `*Api` em `oi.github.irianecorrea.springboot_template.api` e DTOs em `oi.github.irianecorrea.springboot_template.dto`.

3. **Criar Entidade JPA e Repositório**
   - Crie `*Entity` em `domain/` (ou `entity/`) com `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor` e auditoria (`@EntityListeners(AuditingEntityListener.class)`, `@CreatedDate`, `@LastModifiedDate`).
   - Crie `*Repository extends JpaRepository<*Entity, ID>` em `repository/` com métodos auxiliares de unicidade/filtro necessários.

4. **Criar Mapper MapStruct**
   - Crie `*Mapper` em `mapper/` com `@Mapper(componentModel = "spring")` convertendo entre `*CreateRequest`/`*UpdateRequest`, `*Entity` e `*Response` (ignorando `id` e campos de auditoria na entrada).

5. **Implementar Service**
   - Crie `*Service` em `service/` com injeção por construtor (`@RequiredArgsConstructor`), `@Transactional(readOnly = true)` para consultas e `@Transactional` para mutações.
   - Valide regras de unicidade (`409`), existência (`404`) e transições de estado (`422`), lançando exceções tratadas pelo `@RestControllerAdvice`.

6. **Implementar Controller**
   - Crie `*Controller` em `controller/` implementando a interface `*Api` gerada, delegando integralmente ao `*Service` e retornando `ResponseEntity` adequado (incluindo `Location` no `201 Created`).

7. **Criar Testes e Validar Build**
   - Adicione testes unitários (JUnit 5 + Mockito) para `*Service` e testes de fatia (`@WebMvcTest`) para `*Controller`.
   - Execute `.\mvnw.cmd clean test` (ou `.\mvnw.cmd clean compile` caso ainda não haja perfil de teste configurado) e garanta zero erros de compilação e mapeamento (`*MapperImpl`).
