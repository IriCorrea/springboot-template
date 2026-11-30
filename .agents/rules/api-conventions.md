---
trigger: always_on
description: Convenções de contrato OpenAPI, isolamento de DTOs, validação e tratamento padronizado de erros HTTP
---

# Convenções de API e Contratos OpenAPI

## 1. Abordagem Contract-First
- Todo endpoint público deve ser especificado primeiro em `src/main/resources/openApi/openapi.yml`.
- O plugin `openapi-generator-maven-plugin` gera interfaces em `oi.github.irianecorrea.springboot_template.api` e DTOs em `oi.github.irianecorrea.springboot_template.dto` (`interfaceOnly=true`, `useTags=true`).
- Os `@RestController` devem implementar a interface `*Api` correspondente gerada no `target/generated-sources/openapi`, sem duplicar `@RequestMapping` ou anotações de validação já presentes na interface.

## 2. Isolamento entre Camada HTTP e Domínio JPA
- **Nunca exponha entidades JPA (`*Entity`)** em requests ou responses de controllers.
- Separe os schemas OpenAPI por intenção:
  - `*CreateRequest` — dados necessários na criação (sem `id`, `ativo` ou datas de auditoria).
  - `*UpdateRequest` / `*PatchRequest` — dados mutáveis na atualização.
  - `*Response` — representação de saída retornada ao cliente.

## 3. Operações e Semântica HTTP
- `POST /api/v1/{recurso}` → `201 Created` com header `Location` e corpo `*Response`.
- `GET /api/v1/{recurso}` → `200 OK` com paginação (`page`, `size`) e filtros opcionais.
- `GET /api/v1/{recurso}/{id}` → `200 OK` ou `404 Not Found`.
- `PUT /api/v1/{recurso}/{id}` / `PATCH /api/v1/{recurso}/{id}` → `200 OK` ou `404 Not Found`.
- `DELETE /api/v1/{recurso}/{id}` (hard delete) → `204 No Content` ou `404 Not Found`.
- Exclusão lógica (quando aplicável): `PATCH /api/v1/{recurso}/{id}/soft-delete` e `PATCH /api/v1/{recurso}/{id}/reativar` atualizando estado/data de inativação sem remover o registro físico.

## 4. Validação e Respostas de Erro Padronizadas
- Defina restrições (`required`, `minLength`, `maxLength`, `format`, `pattern`, `minimum`) diretamente no `openapi.yml` para que o gerador emita Bean Validation (`@Valid`, `@NotNull`, `@Size`, `@Email`, etc.).
- Padronize erros HTTP com o schema reutilizável `ErrorResponse` via `@RestControllerAdvice`:
  - `400 Bad Request` — payload malformado ou falha de validação de campos (`MethodArgumentNotValidException`).
  - `404 Not Found` — recurso inexistente.
  - `409 Conflict` — conflito de unicidade ou estado concorrente.
  - `422 Unprocessable Entity` — violação de regra de negócio ou transição de estado inválida.
