# Running the Full-Stack Modular Migration Pipeline with Claude 3.5 Sonnet

This master guide explains how to execute both the **Frontend** and **Backend** 4-agent modular migration pipelines using **Claude 3.5 Sonnet (Paid)** with minimal token consumption.

---

## Architecture Overview

```
+---------------------------------------------------------------------------------------------------------+
|                                    LEGACY SYSTEM (.xhtml + Java 8 + Spring + JDBC)                      |
+---------------------------------------------------------------------------------------------------------+
                                                     |
                         +---------------------------+---------------------------+
                         |                                                       |
                         v                                                       v
         [ FRONTEND PIPELINE ]                                   [ BACKEND PIPELINE ]
         Target: Angular 22.x + PrimeNG 22.x                     Target: Java 21 + Spring Boot 4.* + Oracle JDBC
         - Agent 1: Header & View Mapper                         - Backend Agent 1: Header & Bean Mapper
         - Agent 2: Feature Scope Extractor                      - Backend Agent 2: Scope Extractor
         - Agent 3: 6D Replica Blueprint & API Contracts         - Backend Agent 3: Logic & Query Optimizer
         - Agent 4: Angular 22 & PrimeNG 22 Coder                - Backend Agent 4: Java 21 Spring Boot Coder
                         |                                                       |
                         v                                                       v
       +-----------------------------------+                   +-----------------------------------+
       | Modern Angular 22 Standalone App  | <=== REST API ===>| Modern Spring Boot 4.* REST API   |
       | Signals, OnPush, Shared DataTable |   (OpenAPI/DTOs)  | Java 21, Multi-Oracle JDBC, @Lazy |
       | & Dynamic Form, Jasmine Tests     |                   | Veracode SAST Clean, JUnit 5      |
       +-----------------------------------+                   +-----------------------------------+
```

---

## Workspace & File Structure

All agent definitions, skills, and orchestrations are located in:
```
C:\Users\dell\Desktop\Legacy-to-modern\agent-updated\
├── agents/
│   ├── agent_1_header_mapper.md                 # Frontend: Header & route extractor (views only)
│   ├── agent_2_feature_extractor.md             # Frontend: Scope selector & handoff
│   ├── agent_3_behavior_parser.md               # Frontend: 6D UI blueprint & API contract collector
│   ├── agent_4_coder_migrator.md                # Frontend: Angular 22 & PrimeNG 22 coder + Jasmine
│   ├── backend_agent_1_mapper.md                # Backend: Header & backing bean mapper
│   ├── backend_agent_2_scope_extractor.md       # Backend: Java class scope extractor
│   ├── backend_agent_3_logic_extractor.md       # Backend: SQL optimizer & Swagger spec extractor
│   └── backend_agent_4_spring_boot_migrator.md  # Backend: Java 21 Spring Boot coder + Veracode + JUnit 5
├── skills/
│   ├── richfaces_to_primeng_matrix.md           # Frontend: RichFaces to PrimeNG 22 tag mapping
│   ├── shared_components_contract.md            # Frontend: @shared data-table and dynamic-form API
│   ├── security_and_coding_rules.md             # Frontend: 14 Angular security rules & Signals
│   ├── backend_java21_spring_boot_standards.md  # Backend: Java 21 records, text blocks, @Lazy, Swagger
│   ├── backend_veracode_security_rules.md       # Backend: Veracode SAST zero-flaw rules (CWE-89/117/209/798)
│   └── backend_oracle_jdbc_multi_datasource.md  # Backend: Multiple Oracle DataSources & SQL optimization
├── instructions/
│   ├── modular_pipeline_orchestration.md        # Master frontend orchestration & flags
│   └── backend_pipeline_orchestration.md        # Master backend orchestration & flags
└── CLAUDE_SONNET_EXECUTION_GUIDE.md            # This full-stack execution guide
```

---

# PART 1: FRONTEND MIGRATION WORKFLOW

### Step F1: Run Agent 1 (Header Analysis — Run Once Per Project)
1. Paste content of: `agents/agent_1_header_mapper.md`.
2. Provide header file path: `C:\...\views\templates\header.xhtml`.
3. Provide save location: `C:\...\agent-updated\module_header_mapping.json`.
4. Output: Hierarchical mapping of modules, submodules, canonical routes, and `.xhtml` views.

### Step F2: Run Agent 2 (Feature Scope Extraction)
1. Paste content of: `agents/agent_2_feature_extractor.md`.
2. Provide target scope:
   ```
   1. Module: FLMS
   2. Submodule: A
   ```
3. Attach/feed: `module_header_mapping.json`.
4. Output: Standardized handoff JSON payload with module, submodule, route, and `a.xhtml`.

### Step F3: Run Agent 3 (Exhaustive 6D Replica Blueprint & API Contracts)
1. Paste content of:
   - `agents/agent_3_behavior_parser.md`
   - Include `skills/richfaces_to_primeng_matrix.md`.
2. Feed Agent 2 handoff JSON and grant read permission to `a.xhtml`.
3. Agent 3 extracts the 6-dimensional UI blueprint (DOM hierarchy, form fields, table columns, dialogs, styles, and event triggers) and prompts you for API details for each operation found.
4. Provide the exact API URL, HTTP Method, Request Payload, and Response Payload.
5. Provide save location: `C:\...\agent-updated\submodule_behavior_specs.json`.

### Step F4: Run Agent 4 (Angular 22 & PrimeNG 22 Replica Synthesis)
1. Paste content of:
   - `agents/agent_4_coder_migrator.md`
   - Attach skills: `shared_components_contract.md`, `richfaces_to_primeng_matrix.md`, `security_and_coding_rules.md`.
2. Attach/feed: `submodule_behavior_specs.json`.
3. Agent 4 detects the checkpoint flag, skips previously completed submodules, and synthesizes:
   - TypeScript models (`models/<entity>.model.ts`)
   - Angular services (`services/<entity>.service.ts` & `.spec.ts`)
   - Standalone component (`<submodule>.component.ts`, `.html`, `.scss`, `.spec.ts`) utilizing `@shared/components/data-table` and `@shared/components/dynamic-form` with dynamic CSS properties.
   - Appends completion flag: `<!-- [MIGRATION_COMPLETED: FLMS -> A] -->`.

---

# PART 2: BACKEND MIGRATION WORKFLOW

### Step B1: Run Backend Agent 1 (Header & Backing Bean Discovery — Run Once)
1. Paste content of: `agents/backend_agent_1_mapper.md`.
2. Provide legacy header file path: `C:\...\views\templates\header.xhtml`.
3. Provide save location: `C:\...\agent-updated\backend_module_mapping.json`.
4. Output: Maps every module and submodule to its primary ManagedBean(s) and referenced Java classes without assuming clean Service/DAO layers.

---

### Step B2: Run Backend Agent 2 (Backend Scope Extraction)
1. Paste content of: `agents/backend_agent_2_scope_extractor.md`.
2. Provide target scope:
   ```
   1. Module: FLMS
   2. Submodule: A
   ```
3. Attach/feed: `backend_module_mapping.json`.
4. Output: Standardized handoff JSON payload listing `ApplicantBean.java` and referenced classes.

---

### Step B3: Run Backend Agent 3 (Logic, Query Optimizer & Swagger Specification)
1. Paste content of:
   - `agents/backend_agent_3_logic_extractor.md`
   - Include skills:
     - `skills/backend_java21_spring_boot_standards.md`
     - `skills/backend_veracode_security_rules.md`
     - `skills/backend_oracle_jdbc_multi_datasource.md`
2. Feed Backend Agent 2 handoff JSON.
3. Grant read permissions for target Java files (e.g. `ApplicantBean.java`).
   *(Remember: SEC-DB rule forbids connecting to any live DB or viewing credentials).*
4. Agent 3 parses the unmanaged Java code:
   - Extracts all SQL queries and **optimizes them for Oracle** (explicit columns, `OFFSET ... ROWS FETCH NEXT ... ROWS ONLY`, batching).
   - Identifies which DataSource each query uses (`oraclePrimaryDataSource` vs `oracleSecondaryDataSource`).
   - Extracts business rules, calculations, and transaction boundaries.
   - Formulates the OpenAPI/Swagger specification and Java 21 `record` DTO structures.
5. Provide save location: `C:\...\agent-updated\submodule_backend_specs.json`.

---

### Step B4: Run Backend Agent 4 (Java 21 Spring Boot Code Generation & Veracode Quality Gate)
1. Paste content of:
   - `agents/backend_agent_4_spring_boot_migrator.md`
   - Attach skills:
     - `skills/backend_java21_spring_boot_standards.md`
     - `skills/backend_veracode_security_rules.md`
     - `skills/backend_oracle_jdbc_multi_datasource.md`
2. Attach/feed: `submodule_backend_specs.json`.
3. Agent 4 checks the checkpoint flag (`[BACKEND_MIGRATION_COMPLETED: ...]`), skips completed submodules, and generates:
   - **Controller:** `@RestController`, `@Tag`, `@Operation`, `@ApiResponses`, `@CrossOrigin`.
   - **Service:** `@Service`, `@Lazy`, `@Transactional`, business logic.
   - **Repository:** `@Repository`, `@Lazy`, Spring JDBC `JdbcClient` with `@Qualifier("oraclePrimaryJdbcClient")` or `@Qualifier("oracleSecondaryJdbcClient")`, and multi-line SQL in Text Blocks (`"""`).
   - **DTOs:** Java 21 `record` with `@Schema` descriptions/examples and Jakarta validation (`@Valid`, `@NotBlank`, `@NotNull`, `@Size`).
   - **Veracode SAST Defense:** 100% parameterized SQL (CWE-89), CRLF log sanitization (CWE-117), `@RestControllerAdvice` hiding raw SQL/traces (CWE-209), zero hardcoded credentials (CWE-798), pagination caps and timeouts (CWE-400).
   - **Compulsory Testing:** Comprehensive JUnit 5 unit tests with Mockito for Controller, Service, and Repository.
4. Appends completion flag:
   ```markdown
   <!-- [BACKEND_MIGRATION_COMPLETED: FLMS -> A | TIMESTAMP: 2026-10-29T17:30:00Z] -->
   ```

---

## Token Optimization Tips for Claude 3.5 Sonnet

- **Claude Projects Prompt Caching:** Place the 6 skill files in your Claude Project Knowledge. Claude caches project files, reducing input token costs by up to 90% across turns.
- **Run Submodules in Fresh Threads:** Start a fresh chat for each submodule to prevent accumulating redundant chat history tokens.
- **Pass JSON via Attachments:** Attach `submodule_behavior_specs.json` and `submodule_backend_specs.json` as files rather than pasting raw text into the message box.
