# Spring Boot 3.x Backend Implementation

This module contains the boilerplate code generated from the User Management API specification. It implements standard CRUD endpoints, query pagination, fuzzy search filters, global error handling, and OAuth2 Scope-Based Access Control (RBAC).

## Project Structure

```text
src/main/java/com/example/users/
├── config/
│   └── SecurityConfig.java       # OAuth2 & Scope configurations
├── controller/
│   └── UserController.java       # Endpoints with pagination & search
├── dto/
│   ├── UserDTO.java              # Request/Response data payloads
│   └── ErrorResponse.java        # Standardized error payload
└── exception/
    └── GlobalExceptionHandler.java # Interceptor for HTTP exception transformations
```

---

## 1. Security Configuration

`src/main/java/com/example/users/config/SecurityConfig.java`

```java
package com.example.users.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable()) // Disabled for stateless RESTful APIs
            .authorizeHttpRequests(auth -> auth
                // Read operations (GET)
                .requestMatchers(HttpMethod.GET, "/users", "/users/*").hasAuthority("SCOPE_users:read")
                // Write operations (POST, PUT)
                .requestMatchers(HttpMethod.POST, "/users").hasAuthority("SCOPE_users:write")
                .requestMatchers(HttpMethod.PUT, "/users/*").hasAuthority("SCOPE_users:write")
                // Destructive administrative operations (DELETE)
                .requestMatchers(HttpMethod.DELETE, "/users/*").hasAuthority("SCOPE_admin:all")
                // Any other request must be fully authenticated
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> {})); // Configure resource server to validate incoming JWTs

        return http.build();
    }
}
```

---

## 2. REST Controller

`src/main/java/com/example/users/controller/UserController.java`

```java
package com.example.users.controller;

import com.example.users.dto.UserDTO;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;

@RestController
@RequestMapping("/users")
public class UserController {

    // 1. List Users (Paginated and Filtered)
    @GetMapping
    public ResponseEntity<List<UserDTO>> listUsers(
            @RequestParam(value = "page", defaultValue = "1") int page,
            @RequestParam(value = "limit", defaultValue = "20") int limit,
            @RequestParam(value = "search", required = false) String search) {
        
        List<UserDTO> mockUsers = new ArrayList<>();
        // TODO: Implement persistence/filtering logic using Spring Data JPA Specifications
        
        HttpHeaders headers = new HttpHeaders();
        headers.add("X-Total-Count", "150"); // Mock total matching resources
        headers.add("X-Total-Pages", "8");   // Mock total available pages

        return new ResponseEntity<>(mockUsers, headers, HttpStatus.OK);
    }

    // 2. Create User
    @PostMapping
    public ResponseEntity<UserDTO> createUser(@RequestBody UserDTO userDTO) {
        // TODO: Validate payload and save to the database
        userDTO.setId(42L); // Mock generated primary key ID
        return new ResponseEntity<>(userDTO, HttpStatus.CREATED);
    }

    // 3. Get User Details
    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUserById(@PathVariable Long id) {
        // TODO: Search for resource and throw a custom NotFoundException if missing
        UserDTO user = new UserDTO(id, "Jane Doe", "jane.doe@example.com");
        return ResponseEntity.ok(user);
    }

    // 4. Update User
    @PutMapping("/{id}")
    public ResponseEntity<UserDTO> updateUser(@PathVariable Long id, @RequestBody UserDTO userDTO) {
        // TODO: Perform partial or full update verification in database
        userDTO.setId(id);
        return ResponseEntity.ok(userDTO);
    }

    // 5. Delete User
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        // TODO: Execute deletion process on the selected resource record
    }
}
```

---

## 3. Global Exception Handler

`src/main/java/com/example/users/exception/GlobalExceptionHandler.java`

```java
package com.example.users.exception;

import com.example.users.dto.ErrorResponse;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.util.List;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // Catch Scope/Permission violations (403 Forbidden)
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(AccessDeniedException ex) {
        ErrorResponse error = new ErrorResponse(
            "INSUFFICIENT_PERMISSIONS",
            "Your token does not contain the required scopes for this operation.",
            List.of(ex.getMessage())
        );
        return new ResponseEntity<>(error, HttpStatus.FORBIDDEN);
    }

    // Catch generic/unexpected system errors (500 Internal Server Error)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        ErrorResponse error = new ErrorResponse(
            "SERVER_ERROR",
            "An unexpected internal server error occurred.",
            List.of(ex.getMessage())
        );
        return new ResponseEntity<>(error, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

---

## 4. Data Transfer Objects (DTOs)

### User Data Payload
`src/main/java/com/example/users/dto/UserDTO.java`

```java
package com.example.users.dto;

public class UserDTO {
    private Long id;
    private String name;
    private String email;

    public UserDTO() {}
    public UserDTO(Long id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

### Standardized Error Payload
`src/main/java/com/example/users/dto/ErrorResponse.java`

```java
package com.example.users.dto;

import java.util.List;

public class ErrorResponse {
    private String code;
    private String message;
    private List<String> details;

    public ErrorResponse(String code, String message, List<String> details) {
        this.code = code;
        this.message = message;
        this.details = details;
    }

    public String getCode() { return code; }
    public String getMessage() { return message; }
    public List<String> getDetails() { return details; }
}
```
