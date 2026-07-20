
## Implementation Example (OpenAPI 3.0 YAML)

This production-ready template contains standard CRUD endpoints for managing users, complete with error responses and OAuth2 Role-Based Access Control (RBAC).

```yaml
openapi: 3.0.3
info:
  title: User Management API
  version: 1.0.0
paths:
  /users:
    get:
      summary: List all users
      description: Retrieves all users. Requires read access.
      security:
        - OAuth2Auth:
            - users:read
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
        '403':
          \$ref: '#/components/responses/Forbidden'
        '500':
          \$ref: '#/components/responses/ServerError'
    post:
      summary: Create a new user
      description: Administrative endpoint to create a user. Requires write access.
      security:
        - OAuth2Auth:
            - users:write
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
        '401':
          \$ref: '#/components/responses/Unauthorized'
        '403':
          \$ref: '#/components/responses/Forbidden'
        '500':
          \$ref: '#/components/responses/ServerError'

  /users/{id}:
    get:
      summary: Get user details by ID
      description: Retrieves specific user details. Requires read access.
      security:
        - OAuth2Auth:
            - users:read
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
        '403':
          \$ref: '#/components/responses/Forbidden'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    put:
      summary: Update an existing user
      description: Modifies user records. Requires write access.
      security:
        - OAuth2Auth:
            - users:write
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
        '403':
          \$ref: '#/components/responses/Forbidden'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'
    delete:
      summary: Remove a user by ID
      description: Destructive operation. Restructured exclusively for full system admins.
      security:
        - OAuth2Auth:
            - admin:all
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
        '403':
          \$ref: '#/components/responses/Forbidden'
        '404':
          \$ref: '#/components/responses/NotFound'
        '500':
          \$ref: '#/components/responses/ServerError'

components:
  securitySchemes:
    OAuth2Auth:
      type: oauth2
      description: This API uses OAuth2 with JWT tokens and scoped-based permissions.
      flows:
        authorizationCode:
          authorizationUrl: https://example.com
          tokenUrl: https://example.com
          scopes:
            users:read: Grants read access to user profile data.
            users:write: Grants permission to create and modify users.
            admin:all: Grants full access to destructive actions like deletions.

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
    Forbidden:
      description: The authenticated client lacks the required OAuth2 scope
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
          example: INSUFFICIENT_PERMISSIONS
        message:
          type: string
          example: Your token does not contain the required scopes for this operation.
        details:
          type: array
          items:
            type: string
          example: ["Missing scope: 'admin:all'"]
```
