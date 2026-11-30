# Spring Boot Template (`springboot-template`)

Template padrão para desenvolvimento de APIs REST em **Spring Boot**, estruturado sob a abordagem **Contract-First (OpenAPI 3.0+)** com separação estrita entre contratos HTTP (DTOs gerados) e modelo de domínio JPA.

---

## Stack Tecnológica

- **Java:** 21
- **Spring Boot:** `4.2.0`
  - `spring-boot-starter-webmvc` (REST / MVC)
  - `spring-boot-starter-data-jpa` (Persistência + JPA Auditing)
  - `spring-boot-starter-validation` (Bean Validation)
- **Banco de Dados:** MySQL (`com.mysql:mysql-connector-j`)
- **Mapeamento & Produtividade:**
  - Lombok
  - MapStruct (`1.6.3`) + `lombok-mapstruct-binding` (`0.2.0`)
- **Contract-First:** OpenAPI Generator Maven Plugin (`7.28.0` — geração automática de interfaces `*Api` e DTOs compatíveis com Spring Boot 4)
- **Testes:** JUnit 5, Mockito, `@WebMvcTest` e `@DataJpaTest`

---

## Pré-requisitos

- **JDK 21** (ou superior compatível com `--release 21`)
- **MySQL 8+** em execução local (porta padrão `3306`)
- *(Opcional)* Maven instalado globalmente — o projeto já inclui o **Maven Wrapper** (`mvnw` / `mvnw.cmd`)

---

## Configuração e Execução

### 1. Configurar variáveis de ambiente
As configurações de conexão ficam centralizadas em [`src/main/resources/application.yaml`](src/main/resources/application.yaml) utilizando variáveis de ambiente:

- **URL padrão:** `jdbc:mysql://localhost:3306/${DB_NAME}?useTimezone=true&serverTimezone=UTC`
- **Banco de dados:** lido da variável de ambiente `DB_NAME`
- **Usuário padrão:** `root`
- **Senha:** lida da variável de ambiente `DB_PASSWORD` (vazia por padrão em ambiente local)

No **PowerShell (Windows)**:
```powershell
$env:DB_NAME="nome_do_banco"
$env:DB_PASSWORD="sua_senha_aqui"
```

No **Linux / macOS**:
```bash
export DB_NAME="nome_do_banco"
export DB_PASSWORD="sua_senha_aqui"
```

### 2. Gerar código OpenAPI e compilar
```powershell
# Windows
.\mvnw.cmd clean compile

# Linux / macOS
./mvnw clean compile
```

### 3. Executar a aplicação
```powershell
# Windows
.\mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

### 4. Executar os testes
```powershell
# Windows
.\mvnw.cmd test

# Linux / macOS
./mvnw test
```

---

## Estrutura do Projeto

Pacote raiz: `oi.github.irianecorrea.springboot_template`

### Estrutura Inicial Existente

```text
springboot-template/
├── .agents/                                   # Regras e workflows para o Antigravity
├── .github/                                   # Instruções e prompts para o GitHub Copilot
├── src/
│   ├── main/
│   │   ├── java/oi/github/irianecorrea/springboot_template/
│   │   │   ├── config/
│   │   │   │   └── JpaAuditingConfig.java     # Habilita JPA Auditing (@EnableJpaAuditing)
│   │   │   └── SpringbootTemplateApplication.java
│   │   └── resources/
│   │       ├── openApi/openapi.yml            # Contrato OpenAPI (fonte única da API)
│   │       └── application.yaml               # Configurações da aplicação
│   └── test/
│       └── java/oi/github/irianecorrea/springboot_template/
│           └── SpringbootTemplateApplicationTests.java
├── GEMINI.md                                  # Contexto principal para agentes de IA
└── pom.xml                                    # Dependências e plugins Maven
```

### Convenção de Pacotes (criados sob demanda)

À medida que novos recursos forem implementados (ex.: via `/novo-recurso`), siga esta organização dentro do pacote raiz:

- `controller/` — Implementações das interfaces `*Api` geradas pelo OpenAPI
- `service/` — Regras de negócio e controle transacional (`@Transactional`)
- `repository/` — Repositórios Spring Data JPA (`JpaRepository`)
- `domain/` — Entidades JPA (`*Entity`) isoladas da camada HTTP
- `mapper/` — Mappers MapStruct (`@Mapper(componentModel = "spring")`)
- `exception/` — Exceções de negócio e `@RestControllerAdvice`

> **Nota:** As interfaces `oi.github.irianecorrea.springboot_template.api.*` e os DTOs `oi.github.irianecorrea.springboot_template.dto.*` são gerados automaticamente em `target/generated-sources/openapi` durante a fase `generate-sources`. **Nunca edite arquivos gerados manualmente.**

---

## Fluxo de Desenvolvimento (Contract-First)

1. Especifique ou atualize os endpoints, validações e schemas (`*CreateRequest`, `*UpdateRequest`, `*Response`, `ErrorResponse`) em [`src/main/resources/openApi/openapi.yml`](src/main/resources/openApi/openapi.yml).
2. Gere as interfaces e DTOs com `./mvnw generate-sources` (ou `.\mvnw.cmd generate-sources`).
3. Crie/atualize a entidade JPA (`*Entity`), o `*Repository` e o `*Mapper` (MapStruct).
4. Implemente as regras de negócio e controle transacional no `*Service`.
5. Implemente a interface `*Api` correspondente no `@RestController` sem expor entidades JPA.
6. Adicione testes unitários/fatia e valide com `./mvnw clean test`.

---

## Assistentes de IA (Antigravity & GitHub Copilot)

Este repositório já possui instruções, convenções arquiteturais e automação de scaffolding configuradas:

- **Contexto e Regras:** [`GEMINI.md`](GEMINI.md), [`.agents/rules/`](.agents/rules/) e [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
- **Criar novo recurso CRUD:** utilize o comando/workflow **`/novo-recurso`** ([`.agents/workflows/novo-recurso.md`](.agents/workflows/novo-recurso.md) ou [`.github/prompts/novo-recurso.prompt.md`](.github/prompts/novo-recurso.prompt.md)) para guiar a criação ponta a ponta a partir do contrato OpenAPI.
