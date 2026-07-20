# Service Layer & Request Validation Integration

This module introduces a robust intermediate Service Layer (`UserService`) to isolate business logic from controllers, and applies **Jakarta Validation** annotations to enforce clean incoming payloads.

## Updated Project Structure

```text
src/main/java/com/example/users/
├── config/
│   └── SecurityConfig.java
├── controller/
│   └── UserController.java       # Updated: Delegates to Service, triggers validation
├── dto/
│   ├── UserDTO.java              # Updated: Included Jakarta Validation constraints
│   └── ErrorResponse.java
├── entity/
│   └── UserEntity.java
├── exception/
│   └── GlobalExceptionHandler.java # Updated: Intercepts validation constraint errors (400)
├── repository/
│   └── UserRepository.java
└── service/
    └── UserService.java          # New: Contains clean business and transaction logic
```

---

## 1. Validated Data Transfer Object (`UserDTO.java`)

We add standard data validation annotations to ensure payload constraints match the API-First requirements.

```java
package com.example.users.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class UserDTO {

    private Long id;

    @NotBlank(message = "Name field cannot be blank.")
    @Size(min = 2, max = 100, message = "Name must be between 2 and 100 characters long.")
    private String name;

    @NotBlank(message = "Email field cannot be blank.")
    @Email(message = "Provide a valid email address format.")
    @Size(max = 150, message = "Email cannot exceed 150 characters.")
    private String email;

    public UserDTO() {}

    public UserDTO(Long id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## 2. Intermediate Service Layer (`UserService.java`)

This class handles mapping between Entities and DTOs and wraps database logic inside transactional contexts. It explicitly throws Spring's `ResponseStatusException` when items are missing.

```java
package com.example.users.service;

import com.example.users.dto.UserDTO;
import com.example.users.entity.UserEntity;
import com.example.users.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

@Service
public class UserService {

    @Autowired
    private UserRepository userRepository;

    @Transactional(readOnly = true)
    public Page<UserDTO> getPaginatedUsers(String search, Pageable pageable) {
        Page<UserEntity> entityPage;
        if (search != null && !search.trim().isEmpty()) {
            entityPage = userRepository.searchUsers(search, pageable);
        } else {
            entityPage = userRepository.findAll(pageable);
        }
        return entityPage.map(entity -> new UserDTO(entity.getId(), entity.getName(), entity.getEmail()));
    }

    @Transactional
    public UserDTO createUser(UserDTO dto) {
        UserEntity entity = new UserEntity(dto.getName(), dto.getEmail());
        UserEntity saved = userRepository.save(entity);
        dto.setId(saved.getId());
        return dto;
    }

    @Transactional(readOnly = true)
    public UserDTO getUserById(Long id) {
        UserEntity entity = userRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "User matching ID was not found."));
        return new UserDTO(entity.getId(), entity.getName(), entity.getEmail());
    }

    @Transactional
    public UserDTO updateUser(Long id, UserDTO dto) {
        UserEntity entity = userRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "User matching ID was not found."));
        
        entity.setName(dto.getName());
        entity.setEmail(dto.getEmail());
        userRepository.save(entity);
        
        dto.setId(id);
        return dto;
    }

    @Transactional
    public void deleteUser(Long id) {
        if (!userRepository.existsById(id)) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "User matching ID was not found.");
        }
        userRepository.deleteById(id);
    }
}
```

---

## 3. Decoupled REST Controller (`UserController.java`)

The controller now triggers incoming verification via the `@Valid` annotation and delegates execution directly to the service layer.

```java
package com.example.users.controller;

import com.example.users.dto.UserDTO;
import com.example.users.service.UserService;
import jakarta.validation.Valid;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping
    public ResponseEntity<List<UserDTO>> listUsers(
            @RequestParam(value = "page", defaultValue = "1") int page,
            @RequestParam(value = "limit", defaultValue = "20") int limit,
            @RequestParam(value = "search", required = false) String search) {
        
        Pageable pageable = PageRequest.of(page - 1, limit);
        Page<UserDTO> userPage = userService.getPaginatedUsers(search, pageable);

        HttpHeaders headers = new HttpHeaders();
        headers.add("X-Total-Count", String.valueOf(userPage.getTotalElements()));
        headers.add("X-Total-Pages", String.valueOf(userPage.getTotalPages()));

        return new ResponseEntity<>(userPage.getContent(), headers, HttpStatus.OK);
    }

    @PostMapping
    public ResponseEntity<UserDTO> createUser(@Valid @RequestBody UserDTO userDTO) {
        UserDTO createdUser = userService.createUser(userDTO);
        return new ResponseEntity<>(createdUser, HttpStatus.CREATED);
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUserById(@PathVariable Long id) {
        return ResponseEntity.ok(userService.getUserById(id));
    }

    @PutMapping("/{id}")
    public ResponseEntity<UserDTO> updateUser(@PathVariable Long id, @Valid @RequestBody UserDTO userDTO) {
        return ResponseEntity.ok(userService.updateUser(id, userDTO));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
    }
}
```

---

## 4. Enhanced Global Exception Handler (`GlobalExceptionHandler.java`)

We extend the handler to capture validation failures (`MethodArgumentNotValidException`) and transform those field constraints into our specific `400 Bad Request` structure.

```java
package com.example.users.exception;

import com.example.users.dto.ErrorResponse;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;
import java.util.stream.Collectors;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // Catch Spring Data validation payload issues (400 Bad Request)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors(MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult().getFieldErrors()
                .stream()
                .map(FieldError::getDefaultMessage)
                .collect(Collectors.toList());

        ErrorResponse errorPayload = new ErrorResponse(
            "INVALID_INPUT",
            "Provided JSON fields fail backend target validation criteria.",
            errors
        );
        return new ResponseEntity<>(errorPayload, HttpStatus.BAD_REQUEST);
    }

    // Catch individual ResponseStatusExceptions (like 404 Not Found explicitly thrown)
    @ExceptionHandler(ResponseStatusException.class)
    public ResponseEntity<ErrorResponse> handleResponseStatusException(ResponseStatusException ex) {
        ErrorResponse errorPayload = new ErrorResponse(
            ex.getStatusCode().equals(HttpStatus.NOT_FOUND) ? "RESOURCE_NOT_FOUND" : "CLIENT_ERROR",
            ex.getReason(),
            List.of(ex.getLocalizedMessage())
        );
        return new ResponseEntity<>(errorPayload, ex.getStatusCode());
    }

    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ErrorResponse> handleAccessDenied(AccessDeniedException ex) {
        ErrorResponse error = new ErrorResponse(
            "INSUFFICIENT_PERMISSIONS",
