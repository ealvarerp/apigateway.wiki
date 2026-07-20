---

## Implementation Example (OpenAPI 3.0 YAML)

This production-ready template contains standard CRUD endpoints for managing users, complete with error responses and JWT security configuration.

```yaml
openapi: 3.0.3
info:
  title: User Management API
  version: 1.0.0
paths:
  /users:
    get:
      summary: List all users
      security:
        - BearerAuth: []
      responses:
        '200':
          description: A JSON array of user objects
          content:
            application/json:
              schema:
                type: array
                items:
                  \$ref: '#/components/schemas/User'
        '401':
          \$ref: '#/components/responses/Unauthorized'
        '500':
          \$ref: '#/components/responses/ServerError'
    post:
      summary: Create a new user
      description: Public endpoint to register a new user. No authentication required.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              \$ref: '#/components/schemas/UserFields'
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/User'
        '400':
          \$ref: '#/components/responses/BadRequest'
        '500':
          \$ref: '#/components/responses/ServerError'

  /users/{id}:
    get:
      summary: Get user details by ID
      security:
        - BearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: User data retrieved
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/User'
        '401':
          \$ref: '#/components/responses/Unauthorized'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    put:
      summary: Update an existing user
      security:
        - BearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              \$ref: '#/components/schemas/UserFields'
      responses:
        '200':
          description: User updated successfully
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/User'
        '400':
          \$ref: '#/components/responses/BadRequest'
        '401':
          \$ref: '#/components/responses/Unauthorized'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    delete:
      summary: Remove a user by ID
      security:
        - BearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: User deleted successfully
        '401':
          \$ref: '#/components/responses/Unauthorized'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Enter your JWT token in the format 'Bearer <token>' to access protected endpoints.

  responses:
    BadRequest:
      description: Invalid request parameters or payload
      content:
        application/json:
          schema:
            \$ref: '#/components/schemas/ErrorResponse'
    Unauthorized:
      description: Authentication token is missing, expired, or invalid
      content:
        application/json:
          schema:
            \$ref: '#/components/schemas/ErrorResponse'
    NotFound:
      description: The requested resource was not found
      content:
        application/json:
          schema:
            \$ref: '#/components/schemas/ErrorResponse'
    ServerError:
      description: An unexpected internal server error occurred
      content:
        application/json:
          schema:
            \$ref: '#/components/schemas/ErrorResponse'

  schemas:
    UserFields:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
          example: Jane Doe
        email:
          type: string
          format: email
          example: jane.doe@example.com
    User:
      allOf:
        - type: object
          properties:
            id:
              type: integer
              example: 42
        - \$ref: '#/components/schemas/UserFields'
    
    ErrorResponse:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
          example: UNAUTHORIZED_ACCESS
        message:
          type: string
          example: Full authentication is required to access this resource.
        details:
          type: array
          items:
            type: string
          example: ["The 'Authorization' header is missing or malformed."]
```
