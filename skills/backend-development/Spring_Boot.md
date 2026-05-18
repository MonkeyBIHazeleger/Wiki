---
topic: "Spring Boot Framework for Java"
created: "2026-05-05"
tags: ["spring-boot", "java", "backend", "framework", "enterprise"]
---

# Spring Boot Framework

Spring Boot is a Java framework that simplifies building production-grade Spring applications. It's widely used in enterprise environments for building robust, scalable applications.

## Why Spring Boot?

- **Rapid Development**: Minimal configuration with sensible defaults
- **Enterprise Grade**: Built for production environments
- **Microservices**: Perfect for building microservice architectures
- **Spring Ecosystem**: Access to entire Spring portfolio (Data, Security, Cloud)
- **Embedded Server**: No need for separate application server
- **Auto-configuration**: Automatically configures Spring based on dependencies
- **Actuator**: Built-in monitoring and management endpoints
- **Cloud Native**: Excellent support for containerization and cloud deployment

## Core Concepts

- **Dependency Injection**: Loose coupling through IoC container
- **Spring Context**: Application container managing beans
- **Bean**: Objects managed by Spring
- **Annotations**: Metadata driving configuration and behavior
- **Starter Dependencies**: Pre-configured dependency bundles

## Project Structure

```
spring-app/
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │   ├── controller/    # REST endpoints
│   │   │   ├── service/       # Business logic
│   │   │   ├── repository/    # Data access
│   │   │   ├── model/         # Entity classes
│   │   │   ├── config/        # Configuration
│   │   │   └── Application.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── pom.xml                     # Maven configuration
└── README.md
```

## Getting Started

### Using Spring Initializr

Visit [start.spring.io](https://start.spring.io/) and generate a project with:
- Group: `com.example`
- Artifact: `myapp`
- Dependencies: Spring Web, Spring Data JPA, H2 Database

### Create Controller

```java
package com.example.controller;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping
    public List<String> getUsers() {
        return Arrays.asList("John", "Jane");
    }
    
    @GetMapping("/{id}")
    public String getUser(@PathVariable Integer id) {
        return "User " + id;
    }
    
    @PostMapping
    public String createUser(@RequestBody String name) {
        return "Created: " + name;
    }
}
```

## Data Models

```java
package com.example.model;

import javax.persistence.*;
import lombok.Data;

@Data
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Temporal(TemporalType.TIMESTAMP)
    @CreationTimestamp
    private LocalDateTime createdAt;
}
```

## Repositories

```java
package com.example.repository;

import com.example.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    List<User> findByNameContaining(String name);
}
```

## Services

```java
package com.example.service;

import com.example.model.User;
import com.example.repository.UserRepository;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class UserService {
    private final UserRepository userRepository;
    
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public User getUserById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("User not found"));
    }
    
    public User createUser(User user) {
        return userRepository.save(user);
    }
    
    public User updateUser(Long id, User userDetails) {
        User user = getUserById(id);
        user.setName(userDetails.getName());
        user.setEmail(userDetails.getEmail());
        return userRepository.save(user);
    }
    
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
}
```

## REST Controllers

```java
package com.example.controller;

import com.example.model.User;
import com.example.service.UserService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping
    public ResponseEntity<List<User>> getAllUsers() {
        return ResponseEntity.ok(userService.getAllUsers());
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        return ResponseEntity.ok(userService.getUserById(id));
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User created = userService.createUser(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(
            @PathVariable Long id,
            @RequestBody User userDetails) {
        User updated = userService.updateUser(id, userDetails);
        return ResponseEntity.ok(updated);
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Configuration

### application.yml
```yaml
spring:
  application:
    name: myapp
  
  datasource:
    url: jdbc:mysql://localhost:3306/myapp
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
    show-sql: false
  
  jackson:
    serialization:
      write-dates-as-timestamps: false

server:
  port: 8080
```

## Security

```java
package com.example.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            .authorizeHttpRequests()
            .antMatchers("/api/public/**").permitAll()
            .antMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
            .and()
            .httpBasic();
        
        return http.build();
    }
}
```

## Testing

```java
package com.example.controller;

import com.example.model.User;
import com.example.service.UserService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.MockBean;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetAllUsers() throws Exception {
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk());
    }
}
```

## Maven Dependencies

```xml
<dependencies>
    <!-- Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    
    <!-- Database -->
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.33</version>
    </dependency>
    
    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    
    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Running Application

```bash
# Using Maven
mvn spring-boot:run

# Using Java
java -jar target/myapp-0.0.1-SNAPSHOT.jar

# With custom properties
java -jar target/myapp-0.0.1-SNAPSHOT.jar --server.port=8888
```

## Best Practices

1. **Use Constructor Injection**: Prefer constructor to field injection
2. **Externalize Configuration**: Use application.yml/properties
3. **Error Handling**: Implement global exception handling
4. **Logging**: Use SLF4J with Logback
5. **Testing**: Write unit and integration tests
6. **API Documentation**: Use Springfox for Swagger
7. **Security**: Implement proper Spring Security configuration
8. **Performance**: Use database indexing and caching
9. **Monitoring**: Enable Actuator endpoints
10. **Containerization**: Use Docker for deployment

## Useful Annotations

- `@SpringBootApplication`: Main application class
- `@RestController`: REST endpoint controller
- `@Service`: Business logic component
- `@Repository`: Data access component
- `@Configuration`: Spring configuration class
- `@Bean`: Define Spring-managed bean
- `@Autowired`: Dependency injection
- `@Transactional`: Transaction management
- `@Scheduled`: Schedule periodic tasks
- `@Cacheable`: Cache method results
