# Backend Oracle JDBC & Multiple DataSource Architecture

> Technical reference for configuring Multiple Oracle DataSources with Spring Boot and optimizing legacy SQL queries for high performance.

---

## 1. Multiple Oracle DataSource Configuration

### Multi-DataSource Configuration Class
```java
package com.app.core.config;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.autoconfigure.jdbc.DataSourceProperties;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Lazy;
import org.springframework.context.annotation.Primary;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate;

import javax.sql.DataSource;

@Configuration(proxyBeanMethods = false)
public class MultipleOracleDataSourceConfig {

    // --- Primary Oracle DataSource ---
    @Bean
    @Primary
    @ConfigurationProperties("app.datasource.oracle-primary")
    public DataSourceProperties primaryDataSourceProperties() {
        return new DataSourceProperties();
    }

    @Bean(name = "oraclePrimaryDataSource")
    @Primary
    @Lazy
    public DataSource primaryDataSource() {
        return primaryDataSourceProperties().initializeDataSourceBuilder().build();
    }

    @Bean(name = "oraclePrimaryJdbcClient")
    @Primary
    @Lazy
    public JdbcClient primaryJdbcClient(@Qualifier("oraclePrimaryDataSource") DataSource dataSource) {
        return JdbcClient.create(dataSource);
    }

    // --- Secondary Oracle DataSource ---
    @Bean
    @ConfigurationProperties("app.datasource.oracle-secondary")
    public DataSourceProperties secondaryDataSourceProperties() {
        return new DataSourceProperties();
    }

    @Bean(name = "oracleSecondaryDataSource")
    @Lazy
    public DataSource secondaryDataSource() {
        return secondaryDataSourceProperties().initializeDataSourceBuilder().build();
    }

    @Bean(name = "oracleSecondaryJdbcClient")
    @Lazy
    public JdbcClient secondaryJdbcClient(@Qualifier("oracleSecondaryDataSource") DataSource dataSource) {
        return JdbcClient.create(dataSource);
    }
}
```

### Injecting Qualified JdbcClient in Repositories
```java
@Repository
public class ApplicantRepositoryImpl implements ApplicantRepository {

    private final JdbcClient jdbcClient;

    public ApplicantRepositoryImpl(@Lazy @Qualifier("oraclePrimaryJdbcClient") JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }
}
```

---

## 2. Oracle SQL Query Optimization Rules

| Legacy Inefficient Pattern | Modern Optimized Oracle Pattern | Performance Impact |
| :--- | :--- | :--- |
| `SELECT * FROM table` | `SELECT col1, col2, col3 FROM table` | Reduces I/O, network bandwidth, and memory consumption. |
| Legacy Nested `ROWNUM` Pagination (`SELECT * FROM (SELECT a.*, ROWNUM rnum FROM (...) a WHERE ROWNUM <= 20) WHERE rnum > 10`) | `OFFSET :offset ROWS FETCH NEXT :limit ROWS ONLY` | Oracle 12c+ cost-based optimizer optimization; 40-70% faster query execution. |
| N+1 Loop Queries (Iterating over rows in Java and executing a query for each row) | Batch Fetch with `IN (:ids)` or `batchUpdate` | Reduces round trips from N to 1. |
| `WHERE TRUNC(created_date) = :date` (Function on indexed column disables index) | `WHERE created_date >= :startOfDay AND created_date < :nextDay` | Allows Oracle index seek instead of full table scan. |
| Unindexed `LIKE '%keyword%'` | Text Block parameterized exact or prefix match: `LIKE :prefix` or Oracle Text index | Prevents catastrophic full table scan on large Oracle tables. |

---

## 3. High-Performance Repository Pattern (Java 21)

```java
@Repository
public class ApplicantRepositoryImpl implements ApplicantRepository {

    private static final String SQL_FIND_PAGINATED = """
        SELECT id, applicant_name, application_date, status
        FROM flms_applicants
        WHERE status = :status
        ORDER BY application_date DESC
        OFFSET :offset ROWS FETCH NEXT :limit ROWS ONLY
        """;

    private final JdbcClient jdbcClient;

    public ApplicantRepositoryImpl(@Lazy @Qualifier("oraclePrimaryJdbcClient") JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    @Override
    public List<ApplicantRecord> findByStatus(String status, int page, int size) {
        int offset = page * size;
        return jdbcClient.sql(SQL_FIND_PAGINATED)
            .param("status", status)
            .param("offset", offset)
            .param("limit", size)
            .query((rs, rowNum) -> new ApplicantRecord(
                rs.getLong("id"),
                rs.getString("applicant_name"),
                rs.getDate("application_date").toLocalDate(),
                rs.getString("status")
            ))
            .list();
    }
}
```
