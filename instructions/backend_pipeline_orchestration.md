# Backend Modular Migration Pipeline Orchestration Guide

> Master workflow and orchestration rules coordinating Backend Agent 1, Backend Agent 2, Backend Agent 3, and Backend Agent 4.

---

## 1. Pipeline Execution Flow

```
+-----------------------------------------------------------------------------------+
| STEP 1: BACKEND DISCOVERY (Run Once)                                             |
| Backend Agent 1 maps legacy navigation to primary beans & referenced Java classes |
| -> outputs backend_module_mapping.json                                            |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| STEP 2: MODULE-BY-MODULE LOOP                                                     |
|                                                                                   |
| 2A. Scope Selection (Backend Agent 2):                                            |
|     - Prompts user for Module & Submodule                                         |
|     - Queries backend_module_mapping.json                                         |
|     - Emits scope handoff payload (Module, Submodule, Java files)                 |
|                                                                                   |
| 2B. Logic & Query Optimization (Backend Agent 3):                                 |
|     - Prompts user for Java file paths & read permissions (Zero DB access)        |
|     - Extracts inline JDBC queries and optimizes them for Oracle                  |
|     - Maps target DataSources (@Qualifier primary vs secondary)                   |
|     - Designs OpenAPI/Swagger REST contracts and DTO schemas                      |
|     - Appends/merges into submodule_backend_specs.json (Never overwrites)         |
|                                                                                   |
| 2C. Java 21 Spring Boot Code Generation (Backend Agent 4):                        |
|     - Reads submodule_backend_specs.json                                          |
|     - Locates last completion flag; processes next unmigrated submodule           |
|     - Generates clean 4 layers: Controller, Service, Repository, DTO records      |
|     - Injects dependencies with @Lazy                                             |
|     - Enforces Veracode SAST compliance (CWE-89, CWE-117, CWE-209, CWE-798, CWE-400)|
|     - Generates compulsory JUnit 5 unit tests with Mockito                        |
|     - Appends [BACKEND_MIGRATION_COMPLETED: <Module> -> <Submodule>] flag         |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
| STEP 3: NEXT ITERATION                                                            |
| Repeat Step 2 for next submodule or module until backend migration is complete.   |
+-----------------------------------------------------------------------------------+
```

---

## 2. Checkpoint & Flag Resumption Protocol

Backend Agent 4 relies on state flags to maintain idempotency across modular migration runs:

### Flag Syntax
```markdown
<!-- [BACKEND_MIGRATION_COMPLETED: <ModuleName> -> <SubmoduleName> | TIMESTAMP: <ISO_8601>] -->
```

### Resumption Decision Matrix
1. **No flag present in file:** Start code generation from the very first submodule in `submodule_backend_specs.json`.
2. **Flags present:** Scan the file from top to bottom. Find the last completed submodule. Resume code generation with the next submodule that lacks a completion flag.
3. **All submodules flagged:** Report migration fully up to date for all parsed modules.

---

## 3. Veracode SAST Quality Gate (Pre-Commit Checklist)
Before completing code generation for any submodule, Backend Agent 4 verifies:
- [ ] Zero SQL concatenation (100% `JdbcClient` parameters) — CWE-89
- [ ] All logged user inputs sanitized against CRLF (`\r`, `\n`) — CWE-117
- [ ] No raw database or system exception messages returned to client — CWE-209
- [ ] Zero hardcoded passwords or connection strings — CWE-798
- [ ] Pagination limits and query timeouts configured — CWE-400
- [ ] All controllers tagged with `@Tag` and documented with `@Operation`
- [ ] All DTOs implemented as Java 21 `record` with `@Schema` and Jakarta `@Valid`
- [ ] Every component covered by JUnit 5 tests
