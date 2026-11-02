# Backend Veracode SAST Security Standards (Zero-Flaw Policy)

> Mandatory security rules for passing enterprise Veracode Static Application Security Testing (SAST) with zero findings.

---

## 1. Zero Live Database Access & Credentials (SEC-DB Rule)

> [!CAUTION]
> **ABSOLUTE RULE:** No agent or generated code may connect to a live database during analysis or migration.
> **Zero Credential Exposure:** Database usernames, passwords, and raw connection strings must NEVER appear in source code or agent output. All credentials must be injected at runtime via environment variables or secret vaults.

---

## 2. Veracode CWE Mitigation Rules

### CWE-89: SQL Injection (Improper Neutralization of Special Elements used in an SQL Command)
- **Veracode Trigger:** String concatenation (`+`), `StringBuilder.append()`, or `String.format()` inside SQL query strings.
- **Mandatory Fix:** 100% of SQL queries must use Spring's `JdbcClient` or `NamedParameterJdbcTemplate` with named/positional parameters.
- **Example Compliant Code:**
  ```java
  // COMPLIANT: Veracode verified clean
  private static final String SQL_FIND_BY_STATUS = """
      SELECT id, applicant_name, status
      FROM flms_applicants
      WHERE status = :status AND tenant_id = :tenantId
      """;

  return jdbcClient.sql(SQL_FIND_BY_STATUS)
      .param("status", status)
      .param("tenantId", tenantId)
      .query(ApplicantRowMapper.INSTANCE)
      .list();
  ```

### CWE-117: Log Forging / Log Injection (Improper Output Neutralization for Logs)
- **Veracode Trigger:** Logging user input directly without sanitizing newline characters (`\r`, `\n`).
- **Mandatory Fix:** Sanitize any user-derived data before logging, or use a security logging utility:
  ```java
  public static String sanitizeLog(String input) {
      if (input == null) return "null";
      return input.replaceAll("[\r\n]", "_");
  }

  // Usage:
  log.info("Processing application for user: {}", sanitizeLog(request.applicantName()));
  ```

### CWE-209: Information Exposure Through an Error Message
- **Veracode Trigger:** Returning `e.getMessage()`, `e.printStackTrace()`, or SQL error details in HTTP response bodies.
- **Mandatory Fix:** Implement `@RestControllerAdvice` that logs internal details securely but returns sanitized, generic error responses to clients:
  ```java
  @RestControllerAdvice
  public class GlobalExceptionHandler {
      private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

      @ExceptionHandler(DataAccessException.class)
      public ResponseEntity<ApiResponseWrapper<Void>> handleDatabaseError(DataAccessException ex) {
          log.error("Database operation failed: {}", ex.getMessage()); // Logged internally
          return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
              .body(ApiResponseWrapper.error("An internal error occurred. Please contact support."));
      }

      @ExceptionHandler(MethodArgumentNotValidException.class)
      public ResponseEntity<ApiResponseWrapper<Void>> handleValidationError(MethodArgumentNotValidException ex) {
          return ResponseEntity.badRequest().body(ApiResponseWrapper.error("Validation failed for input fields."));
      }
  }
  ```

### CWE-798: Use of Hardcoded Credentials
- **Veracode Trigger:** Variables named `password`, `secret`, `key`, `apiKey`, or `token` initialized with literals.
- **Mandatory Fix:** Externalize all configuration in `application.yml`:
  ```yaml
  app:
    datasource:
      oracle-primary:
        url: ${ORACLE_PRIMARY_URL}
        username: ${ORACLE_PRIMARY_USERNAME}
        password: ${ORACLE_PRIMARY_PASSWORD}
  ```

### CWE-400: Uncontrolled Resource Consumption
- **Veracode Trigger:** Database queries without row limits, streaming large files without size checks, missing query timeouts.
- **Mandatory Fix:**
  - Enforce pagination limits (default max 100 rows per request).
  - Configure statement timeouts on JdbcClient: `.timeout(Duration.ofSeconds(10))`.

### CWE-73: External Control of File Name or Path
- **Veracode Trigger:** Using user input in `File`, `Path.of()`, or `FileInputStream`.
- **Mandatory Fix:** Normalize paths and verify they start with the authorized base directory:
  ```java
  Path target = basePath.resolve(fileName).normalize();
  if (!target.startsWith(basePath)) {
      throw new SecurityException("Unauthorized path traversal attempt");
  }
  ```
