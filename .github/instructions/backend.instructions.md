---
applyTo: "src/**"
---

# Backend Instructions (Spring Boot, JPA, MapStruct & OpenAPI)

Ao criar ou editar arquivos dentro de `src/**`, siga estas regras:

1. **Contratos OpenAPI (`src/main/resources/openApi/openapi.yml`)**
   - Separe schemas de request (`*CreateRequest`, `*UpdateRequest`) e response (`*Response`).
   - Reutilize `ErrorResponse` para respostas `400`, `404`, `409` e `422`.
   - Declare validações (`required`, `minLength`, `maxLength`, `format`, `pattern`) no contrato OpenAPI.

2. **Controllers (`controller/`)**
   - Implemente a interface `*Api` gerada em `oi.github.irianecorrea.springboot_template.api`.
   - Mantenha controllers enxutos: apenas orquestração HTTP (`ResponseEntity`, `URI` de `Location` no `201`) delegando regras ao `*Service`.
   - Nunca receba ou retorne `*Entity`.

3. **Services (`service/`)**
   - Use `@RequiredArgsConstructor` com dependências `private final`.
   - Use `@Transactional(readOnly = true)` em leituras e `@Transactional` em escritas.
   - Trate não encontrado (`404`), conflito de unicidade (`409`) e violação de regra/transição de estado (`422`) com exceções específicas de domínio tratadas por `@RestControllerAdvice`.

4. **Entidades JPA (`domain/` ou `entity/`) e Mappers (`mapper/`)**
   - Em entidades JPA, use `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@Builder` e `@EntityListeners(AuditingEntityListener.class)` com `@CreatedDate` e `@LastModifiedDate`. **Não use `@Data`**.
   - Em mappers MapStruct, use `@Mapper(componentModel = "spring")` e ignore `id` e campos de auditoria ao converter DTOs de entrada para entidades.

5. **Testes (`src/test/**`)**
   - Priorize testes unitários rápidos com JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`) para services e mappers, e `@WebMvcTest` para controllers.
