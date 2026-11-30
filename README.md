GitHub Repository URL: https://github.com/khalidhasan4a/SPRING-BOOT-COGNITIVE-SKILLS-ASSESSMENT

# Spring Boot Cognitive Skills Assessment

### Q1. Framework Basics (Main Class)

There are three issues preventing this class from running properly as a Spring Boot application:
- **`@SpringBootApplication` is missing:** Without this annotation, Spring Boot does not trigger auto-configuration (`@EnableAutoConfiguration`) or scan the `com.example.demo` package for components (`@ComponentScan`).
- **Missing imports:** Neither `SpringApplication` nor `SpringBootApplication` is imported, so the code will not compile.
- **Command-line arguments are not passed:** `SpringApplication.run(DemoApplication.class)` omits the `args` array, meaning runtime flags or profile arguments passed at startup get ignored.

Because auto-configuration and component scanning never run, Spring does not start an embedded server (like Tomcat) or initialize an application context, causing the program to terminate immediately.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

### Q2. Annotation: Stereotypes

1. **Misused `@Repository` on `OrderService`:** `OrderService` contains business logic, not database access logic, so it should be annotated with `@Service`. Putting `@Repository` here misrepresents its architectural role and enables persistence exception translation on the wrong layer.
2. **No stereotype annotation on `OrderRepository`:** `OrderRepository` is a plain class without `@Repository` (or `@Component`), so Spring skips it during component scanning.

Since Spring never creates a bean for `OrderRepository` in the container, injecting it into `OrderService` fails at startup with a `NoSuchBeanDefinitionException`.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

---

### Q3. Dependency Injection

This code throws a **`NullPointerException`** (wrapped inside a `BeanCreationException`) when the application starts. In Spring's bean creation lifecycle, the constructor runs before field-level `@Autowired` dependencies are injected. When `PaymentService()` executes `gateway.init()`, `gateway` is still `null`.

**Approach 1: Constructor Injection**
Passing `PaymentGateway` through the constructor guarantees the dependency is initialized before `gateway.init()` runs.

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Approach 2: `@PostConstruct` Lifecycle Callback**
Spring calls `@PostConstruct` methods right after dependency injection finishes, so `gateway` is guaranteed to be non-null.

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void setup() {
        gateway.init();
    }
}
```

---

### Q4. Dependency Injection: Ambiguity

At startup, Spring throws a **`NoUniqueBeanDefinitionException`** (wrapped in `UnsatisfiedDependencyException`). By default, Spring autowires dependencies by type. Since both `EmailNotifier` and `SmsNotifier` implement `Notifier` and are registered as beans, Spring finds two candidates for `AlertService`'s constructor parameter and cannot resolve the conflict on its own.

**Fix 1: Specify the bean name using `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Fix 2: Mark one implementation as `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    @Override
    public void send(String msg) { /* email */ }
}
```

---

### Q5. IoC: Bean Configuration

Calling `new AppConfig().dataSource()` inside `ReportService` violates Inversion of Control because the service manually instantiates a dependency instead of letting the Spring container inject it.

In Spring, `@Bean` methods only enforce singleton behavior when called through Spring's CGLIB-proxied configuration bean. Instantiating `AppConfig` directly with `new` bypasses the Spring container completely. Every time `run()` is called, it spins up a brand-new `HikariDataSource` connection pool that Spring never tracks or closes, leading to connection leaks.

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use injected singleton dataSource
    }
}
```

---

### Q6. JPA: Entity Mapping

1. **Missing semicolon:** `private String email` does not end with a `;`, causing a syntax error.
2. **Missing `@Id` annotation:** Every JPA entity requires a primary key field marked with `@Id`, otherwise Hibernate throws an `AnnotationException` on startup.
3. **Missing `@GeneratedValue` (and accessor methods):** Without `@GeneratedValue`, primary keys are not auto-generated by the database. Standard getters and setters should also be included for JPA/serialization access.

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

### Q7. JPA: Repository

- **`class` instead of `interface`:** Spring Data JPA repositories must be interfaces so Spring can generate proxy implementations at runtime. (`@Repository` is also redundant here.)
- **Incomplete generic parameters:** `JpaRepository<T, ID>` needs both the entity type and the primary key type (`JpaRepository<Student, Long>`), not just `JpaRepository<Student>`.
- **Wrong parameter count in derived query:** `findByNameAndAge` filters by two properties (`Name` and `Age`), so it must accept two parameters (`name` and `age`) rather than only `String name`.

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

---

### Q8. JDBC

**Problems in the original code:**
1. **SQL Injection:** Appending `city` directly into the SQL query (`"... WHERE city = '" + city + "'"`) allows malicious input to alter the SQL command.
2. **Resource Leaks:** `Connection`, `Statement`, and `ResultSet` are never closed, which eventually exhausts the database connection pool.

Using Spring's `JdbcTemplate` handles connection lifecycle management automatically and safely binds parameters using `?` placeholders:

```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        String sql = "SELECT name FROM users WHERE city = ?";
        return jdbcTemplate.queryForList(sql, String.class, city);
    }
}
```

---

### Q9. REST API: Controller

- **`@Controller` instead of `@RestController`:** Without `@ResponseBody` (which `@RestController` includes), Spring treats the returned `User` object as an HTML template name rather than serializing it into JSON.
- **Missing `@PathVariable`:** In `getUser(Long id)`, Spring does not extract `{id}` from `/api/users/5` without `@PathVariable`. Instead, it looks for a query parameter `?id=` and passes `null` to `findById()`.
- **Missing `@RequestBody`:** In `create(User user)`, Spring will not deserialize the incoming JSON payload into the `User` object unless `@RequestBody` is present, leaving all fields `null`.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

### Q10. REST API: HTTP Semantics and Error Handling

1. **Calling `.get()` directly on `Optional`:** If `findById(id)` returns empty, `.get()` throws an unhandled `NoSuchElementException` (resulting in a `500 Internal Server Error`) instead of returning `404 Not Found`.
2. **Wrong HTTP method and URI style:** Using `@PostMapping("/delete/{id}")` puts an action verb in the URI. RESTful APIs use the HTTP `DELETE` method (`@DeleteMapping("/{id}")`) on the resource URI.
3. **Incorrect response status codes:** Returning `"deleted"` sends `200 OK` even if nothing existed. Standard REST practice is returning `204 No Content` after a successful deletion and `404 Not Found` if the ID does not exist.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
