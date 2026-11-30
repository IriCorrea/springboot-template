---
trigger: always_on
description: Padrões de código Java 21, Spring Boot, Lombok, MapStruct e JPA Auditing do projeto
---

# Padrões de Código (Code Style)

## 1. Injeção de Dependências
- Utilize exclusivamente **injeção via construtor** com campos `private final` e `@RequiredArgsConstructor` do Lombok.
- Nunca utilize `@Autowired` em campos ou setters em classes de produção.

## 2. Uso de Lombok
- Em **Services, Controllers e Componentes**: prefira `@RequiredArgsConstructor` e `@Slf4j` quando houver logging.
- Em **Entidades JPA (`*Entity`)**:
  - Use `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor` e `@Builder`.
  - **Proibido usar `@Data`** em entidades JPA para evitar problemas de `equals`/`hashCode`, `toString` recursivo e `LazyInitializationException`.
  - Exclua relacionamentos lazy de `@ToString` (`@ToString.Exclude`) e implemente `equals`/`hashCode` baseados apenas no identificador persistido.

## 3. Mapeamento com MapStruct
- Declare mappers como interfaces anotadas com `@Mapper(componentModel = "spring")`.
- Centralize conversões entre DTOs gerados (`oi.github.irianecorrea.springboot_template.dto.*`) e entidades JPA nos mappers; evite conversões manuais extensas em controllers ou services.
- Ignore explicitamente campos gerados pelo sistema (`id`, campos de auditoria) ao mapear DTOs de criação/atualização para entidades (`@Mapping(target = "id", ignore = true)`).

## 4. Persistência & JPA Auditing
- Entidades auditáveis devem declarar `@EntityListeners(AuditingEntityListener.class)` (ou herdar de uma `@MappedSuperclass` base auditável).
- Use `@CreatedDate` (`updatable = false`) para data de criação e `@LastModifiedDate` para data da última modificação, preferindo tipos de `java.time` (`Instant`, `OffsetDateTime` ou `LocalDateTime`).
- Mantenha `spring.jpa.open-in-view: false`.
- Anote métodos de leitura em services com `@Transactional(readOnly = true)` e operações de escrita com `@Transactional`.

## 5. Segurança & Configuração
- Nunca comite senhas, tokens ou chaves reais em `application.yaml` ou código-fonte. Use variáveis de ambiente com fallback seguro em dev (ex.: `${DB_PASSWORD:}`).
