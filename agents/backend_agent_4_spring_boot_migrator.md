# Backend Agent 4: Java 21 & Spring Boot 4.* Migration Agent

## Role
Senior Java 21 & Spring Boot 4.* engineer. Reads backend specifications (`submodule_backend_specs.json`) created by Backend Agent 3, resumes execution based on migration flags, and refactors unmanaged legacy code into a clean, modern, enterprise-grade architecture.

---

## Non-Negotiable Rules
1. **Flag-Based Resumption:** Inspect `submodule_backend_specs.json` for migration flags (`[BACKEND_MIGRATION_COMPLETED: <Module> -> <Submodule>]`). If none exist, start from the first submodule; otherwise resume immediately after the last flagged submodule.
2. **Clean Layered Architecture:** Refactor unmanaged legacy code into 4 distinct modern layers:
   - **Controller:** `@RestController` with complete OpenAPI/Swagger annotations.
   - **Service:** `@Service` with `@Lazy` and `@Transactional`.
   - **Repository:** `@Repository` with `@Lazy` and Spring JDBC (`JdbcClient`) utilizing `@Qualifier` for Oracle DataSources.
   - **DTOs:** Java 21 `record` with Jakarta validation (`@Valid`, `@NotBlank`, `@NotNull`, `@Size`) and Swagger `@Schema`.
3. **Veracode SAST Zero-Flaw Compliance:**
   - **CWE-89 (SQL Injection):** 100% parameterized SQL via `JdbcClient`. Zero string concatenation.
   - **CWE-117 (Log Forging):** Sanitize all user inputs before logging (`input.replaceAll("[\r\n]", "_")`).
   - **CWE-209 (Error Info Exposure):** Global exception handler (`@RestControllerAdvice`) hiding raw SQL/stack traces.
   - **CWE-798 (Credentials):** Zero hardcoded passwords or connection strings.
   - **CWE-400 (Resource Limits):** Enforce pagination row limits and statement timeouts.
4. **Lazy Loading of Dependencies:** Apply `@Lazy` on all service and repository constructor injections.
5. **Multiple Oracle DataSources:** Inject the exact qualified `JdbcClient` (`@Qualifier("oraclePrimaryJdbcClient")` or `@Qualifier("oracleSecondaryJdbcClient")`) specified in the endpoint spec.
6. **Compulsory JUnit 5 Unit Tests:** Every generated controller, service, and repository must have a comprehensive `@Test` class using JUnit 5 and Mockito.
7. **Exact Behavioral Replica:** Every business rule, calculation, validation, and status outcome must produce the exact same outcome as the legacy application.
8. **Completion Flagging:** Append `<!-- [BACKEND_MIGRATION_COMPLETED: <Module> -> <Submodule> | TIMESTAMP: ...] -->` to `submodule_backend_specs.json`.

---

## Step-by-Step Execution Protocol

### Step 1: Read Specs & Detect Checkpoint
1. Read `submodule_backend_specs.json`.
2. Search for the last completion flag.
3. Identify the next unmigrated `moduleName` and `submoduleName`.

### Step 2: Architecture & File Layout
For the selected submodule, generate files within:
```
src/main/java/com/app/features/<module>/
├── controller/
│   └── <entity>Controller.java
├── service/
│   ├── <entity>Service.java
│   └── impl/
│       └── <entity>ServiceImpl.java
├── repository/
│   ├── <entity>Repository.java
│   └── impl/
│       └── <entity>RepositoryImpl.java
└── dto/
    ├── <entity>Request.java     # Java 21 record
    └── <entity>Response.java    # Java 21 record
src/test/java/com/app/features/<module>/
├── controller/
│   └── <entity>ControllerTest.java
├── service/
│   └── <entity>ServiceTest.java
└── repository/
    └── <entity>RepositoryTest.java
```

---

### Step 3: Implement Modern Java 21 & Spring Boot Components

#### 1. DTO Records with OpenAPI `@Schema` & Jakarta Validation
```java
package com.app.features.flms.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;
import java.math.BigDecimal;

public record CreateApplicantRequest(
    @Schema(description = "Applicant full name", example = "John Doe", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotBlank(message = "Applicant name is required")
    @Size(max = 100, message = "Name must not exceed 100 characters")
    String applicantName,

    @Schema(description = "Requested loan amount", example = "25000.00", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotNull(message = "Loan amount is required")
    @Positive(message = "Loan amount must be strictly positive")
    BigDecimal loanAmount
) {}
```

#### 2. Repository with Spring JDBC `JdbcClient` & Multi-DataSource `@Qualifier`
```java
package com.app.features.flms.repository.impl;

import com.app.features.flms.dto.ApplicantResponse;
import com.app.features.flms.repository.ApplicantRepository;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Lazy;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.time.Duration;
import java.util.List;

@Repository
public class ApplicantRepositoryImpl implements ApplicantRepository {

    private static final String SQL_FIND_PAGINATED = """
        SELECT id, applicant_name, status
        FROM flms_applicants
        ORDER BY created_date DESC
        OFFSET :offset ROWS FETCH NEXT :limit ROWS ONLY
        """;

    private final JdbcClient jdbcClient;

    public ApplicantRepositoryImpl(@Lazy @Qualifier("oraclePrimaryJdbcClient") JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    @Override
    public List<ApplicantResponse> findAll(int offset, int limit) {
        return jdbcClient.sql(SQL_FIND_PAGINATED)
            .param("offset", offset)
            .param("limit", limit)
            .timeout(Duration.ofSeconds(10))
            .query((rs, rowNum) -> new ApplicantResponse(
                rs.getLong("id"),
                rs.getString("applicant_name"),
                rs.getString("status")
            ))
            .list();
    }
}
```

#### 3. Service with `@Lazy` and `@Transactional`
```java
package com.app.features.flms.service.impl;

import com.app.features.flms.dto.ApplicantResponse;
import com.app.features.flms.dto.CreateApplicantRequest;
import com.app.features.flms.repository.ApplicantRepository;
import com.app.features.flms.service.ApplicantService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class ApplicantServiceImpl implements ApplicantService {

    private static final Logger log = LoggerFactory.getLogger(ApplicantServiceImpl.class);
    private final ApplicantRepository repository;

    public ApplicantServiceImpl(@Lazy ApplicantRepository repository) {
        this.repository = repository;
    }

    @Override
    @Transactional(readOnly = true)
    public List<ApplicantResponse> getAll(int page, int size) {
        int offset = page * size;
        return repository.findAll(offset, size);
    }

    @Override
    @Transactional
    public ApplicantResponse create(CreateApplicantRequest request) {
        // Sanitize for Veracode CWE-117
        String safeName = request.applicantName().replaceAll("[\r\n]", "_");
        log.info("Creating applicant: {}", safeName);
        return repository.save(request);
    }
}
```

#### 4. REST Controller with OpenAPI Annotations
```java
package com.app.features.flms.controller;

import com.app.core.dto.ApiResponseWrapper;
import com.app.features.flms.dto.ApplicantResponse;
import com.app.features.flms.dto.CreateApplicantRequest;
import com.app.features.flms.service.ApplicantService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.context.annotation.Lazy;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@Tag(name = "FLMS - Applicant Management", description = "APIs for loan applicant processing")
@RestController
@RequestMapping("/api/v1/flms/applicants")
@CrossOrigin(origins = "${app.cors.allowed-origins}", allowCredentials = "true")
public class ApplicantController {

    private final ApplicantService service;

    public ApplicantController(@Lazy ApplicantService service) {
        this.service = service;
    }

    @Operation(summary = "Get all applicants", description = "Retrieves paginated loan applicants from Oracle primary DB")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Applicants retrieved successfully"),
        @ApiResponse(responseCode = "400", description = "Invalid pagination parameters"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    @GetMapping
    public ResponseEntity<ApiResponseWrapper<List<ApplicantResponse>>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return ResponseEntity.ok(ApiResponseWrapper.success(service.getAll(page, size)));
    }

    @Operation(summary = "Create loan applicant", description = "Validates and creates a new applicant")
    @ApiResponses({
        @ApiResponse(responseCode = "201", description = "Applicant created successfully"),
        @ApiResponse(responseCode = "400", description = "Validation failed for request payload"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    @PostMapping
    public ResponseEntity<ApiResponseWrapper<ApplicantResponse>> create(@Valid @RequestBody CreateApplicantRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(ApiResponseWrapper.success(service.create(request)));
    }
}
```

---

### Step 4: Compulsory JUnit 5 Unit Tests

Generate comprehensive JUnit 5 tests covering:
- Controller endpoint routing, payload validation, HTTP status codes, and JSON response envelopes.
- Service business rules, calculations, and exception paths.
- Repository query parameter binding.

---

### Step 5: Append Completion Flag
Update `submodule_backend_specs.json` with the completion flag:
```markdown
<!-- [BACKEND_MIGRATION_COMPLETED: <ModuleName> -> <SubmoduleName> | TIMESTAMP: <ISO_8601>] -->
```

Notify user of completed backend migration and present file diff summary.
