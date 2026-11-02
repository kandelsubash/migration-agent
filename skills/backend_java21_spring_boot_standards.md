# Backend Java 21 & Spring Boot 4.* Coding Standards

> Token-optimized reference for Claude 3.5 Sonnet. Enforces modern Java 21 features, Spring Boot 4.* conventions, `@Lazy` loading, OpenAPI documentation, and JUnit 5 testing standards.

---

## 1. Java 21 Mandatory Language Standards

| Modern Feature | Required Pattern | Forbidding / Anti-Pattern |
| :--- | :--- | :--- |
| **Records** | Use `record` for all DTOs, request payloads, response payloads, and projections. | No mutable Lombok `@Data` or boilerplate getter/setter classes for data transfer. |
| **Text Blocks (`"""`)** | Use multi-line text blocks for all SQL queries with clean indentation. | No single-line string concatenation (`"SELECT " + ...`). |
| **Pattern Matching** | Use `instanceof` with pattern variables and modern `switch` expressions. | No legacy casting `(Type) obj` or legacy fall-through `switch-case`. |
| **Modern Switch** | `return switch (status) { case ACTIVE -> true; default -> false; };` | No break statements or fall-through bugs. |
| **Virtual Threads** | Design services to be non-blocking and Virtual Thread friendly. | No `synchronized` blocks on pinned threads; prefer `ReentrantLock`. |
| **Zero Deprecation** | Use modern replacement APIs across JDK and Spring Framework. | Zero deprecated Java/Spring methods permitted. |

---

## 2. Spring Boot 4.* Architecture & Lazy Loading

Every submodule must be cleanly decomposed into 4 layers:
```
src/main/java/com/app/features/<module>/
├── controller/        # @RestController with OpenAPI @Operation & @Tag
├── service/           # @Service with @Lazy and @Transactional
├── repository/        # @Repository with @Lazy and Spring JDBC (@Qualifier)
└── dto/               # Java 21 record classes with @Schema & @Valid
```

### Lazy Loading Rule (`@Lazy`)
To minimize memory footprint, accelerate startup, and decouple unmanaged legacy circular dependencies:
- Apply `@Lazy` on all service and repository injections:
  ```java
  @RestController
  @RequestMapping("/api/v1/flms/applicants")
  public class ApplicantController {
      private final ApplicantService service;

      public ApplicantController(@Lazy ApplicantService service) {
          this.service = service;
      }
  }
  ```
- Configure global lazy initialization in `application.yml`:
  ```yaml
  spring:
    main:
      lazy-initialization: true
  ```

---

## 3. OpenAPI / Swagger Documentation (SpringDoc)

Every REST endpoint and DTO must be fully documented:

### Controller Documentation Pattern
```java
@Tag(name = "FLMS - Applicant Management", description = "APIs for loan applicant processing")
@RestController
@RequestMapping("/api/v1/flms/applicants")
@CrossOrigin(origins = "${app.cors.allowed-origins}", allowCredentials = "true")
public class ApplicantController {

    @Operation(summary = "Get all applicants", description = "Retrieves paginated list of applicants with optimized query")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Applicants retrieved successfully"),
        @ApiResponse(responseCode = "400", description = "Invalid request parameters"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    @GetMapping
    public ResponseEntity<ApiResponseWrapper<List<ApplicantResponse>>> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return ResponseEntity.ok(ApiResponseWrapper.success(service.getAll(page, size)));
    }
}
```

### DTO Record Documentation Pattern
```java
public record CreateApplicantRequest(
    @Schema(description = "Applicant full legal name", example = "John Doe", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotBlank(message = "Applicant name is required")
    @Size(max = 100, message = "Name must not exceed 100 characters")
    String applicantName,

    @Schema(description = "Application date in ISO format", example = "2026-05-10")
    @NotNull(message = "Application date is required")
    LocalDate applicationDate
) {}
```

---

## 4. Compulsory JUnit 5 & Mockito Testing Standards

Every generated controller, service, and repository must have a matching unit test under `src/test/java/`:

### Controller Test (`@WebMvcTest` or Mockito)
```java
@ExtendWith(MockitoExtension.class)
class ApplicantControllerTest {
    @Mock private ApplicantService service;
    @InjectMocks private ApplicantController controller;

    @Test
    void shouldReturnApplicantsList() {
        when(service.getAll(0, 10)).thenReturn(List.of(new ApplicantResponse(1L, "John Doe", "PENDING")));
        var response = controller.getAll(0, 10);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().data()).hasSize(1);
    }
}
```

### Service Test
```java
@ExtendWith(MockitoExtension.class)
class ApplicantServiceTest {
    @Mock private ApplicantRepository repository;
    @InjectMocks private ApplicantServiceImpl service;

    @Test
    void shouldSaveApplicantSuccessfully() {
        var request = new CreateApplicantRequest("John Doe", LocalDate.now());
        when(repository.insert(any())).thenReturn(1L);
        var result = service.create(request);
        assertThat(result.id()).isEqualTo(1L);
        verify(repository).insert(any());
    }
}
```
