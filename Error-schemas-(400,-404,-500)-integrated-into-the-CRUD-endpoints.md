---

## Implementation Example (OpenAPI 3.0 YAML)

This production-ready template contains standard CRUD endpoints for managing users, complete with error responses.

```yaml
openapi: 3.0.3
info:
  title: User Management API
  version: 1.0.0
paths:
  /users:
    get:
      summary: List all users
      responses:
        '200':
          description: A JSON array of user objects
          content:
            application/json:
              schema:
                type: array
                items:
                  \$ref: '#/components/schemas/User'
        '500':
          \$ref: '#/components/responses/ServerError'
    post:
      summary: Create a new user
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
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    put:
      summary: Update an existing user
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
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    delete:
      summary: Remove a user by ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: User deleted successfully
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'

components:
  responses:
    BadRequest:
      description: Invalid request parameters or payload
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
          example: INVALID_INPUT
        message:
          type: string
          example: The provided email address is already registered.
        details:
          type: array
          items:
            type: string
          example: ["Field 'email' must be a valid email format."]
```
