# Swagger / OpenAPI Specification with Pagination and Search (JSON Format)

This file can be directly pasted into [editor.swagger.io](https://swagger.io) to render the interactive documentation.

```json
{
  "openapi": "3.0.3",
  "info": {
    "title": "User Management API",
    "version": "1.0.0",
    "description": "Production-ready API for managing users with OAuth2 Role-Based Access Control (RBAC), pagination, and search filtering."
  },
  "paths": {
    "/users": {
      "get": {
        "summary": "List all users",
        "description": "Retrieves a paginated and filterable list of users. Requires read access.",
        "security": [
          {
            "OAuth2Auth": [
              "users:read"
            ]
          }
        ],
        "parameters": [
          {
            "name": "page",
            "in": "query",
            "description": "The page number to retrieve.",
            "required": false,
            "schema": {
              "type": "integer",
              "minimum": 1,
              "default": 1
            },
            "example": 1
          },
          {
            "name": "limit",
            "in": "query",
            "description": "The number of items to return per page.",
            "required": false,
            "schema": {
              "type": "integer",
              "minimum": 1,
              "maximum": 100,
              "default": 20
            },
            "example": 20
          },
          {
            "name": "search",
            "in": "query",
            "description": "Fuzzy search term to filter users by name or email.",
            "required": false,
            "schema": {
              "type": "string"
            },
            "example": "Jane"
          }
        ],
        "responses": {
          "200": {
            "description": "A JSON array of user objects matching the search and pagination criteria.",
            "headers": {
              "X-Total-Count": {
                "description": "The total number of matching resources across all pages.",
                "schema": {
                  "type": "integer"
                },
                "example": 1
              },
              "X-Total-Pages": {
                "description": "The total number of available pages based on the search query.",
                "schema": {
                  "type": "integer"
                },
                "example": 1
              }
            },
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "\$ref": "#/components/schemas/User"
                  }
                }
              }
            }
          },
          "401": {
            "\$ref": "#/components/responses/Unauthorized"
          },
          "403": {
            "\$ref": "#/components/responses/Forbidden"
          },
          "500": {
            "\$ref": "#/components/responses/ServerError"
          }
        }
      },
      "post": {
        "summary": "Create a new user",
        "description": "Administrative endpoint to create a user. Requires write access.",
        "security": [
          {
            "OAuth2Auth": [
              "users:write"
            ]
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "\$ref": "#/components/schemas/UserFields"
              }
            }
          }
        ],
        "responses": {
          "201": {
            "description": "User created successfully",
            "content": {
              "application/json": {
                "schema": {
                  "\$ref": "#/components/schemas/User"
                }
              }
            }
          },
          "400": {
            "\$ref": "#/components/responses/BadRequest"
          },
          "401": {
            "\$ref": "#/components/responses/Unauthorized"
          },
          "403": {
            "\$ref": "#/components/responses/Forbidden"
          },
          "500": {
            "\$ref": "#/components/responses/ServerError"
          }
        }
      }
    },
    "/users/{id}": {
      "get": {
        "summary": "Get user details by ID",
        "description": "Retrieves specific user details. Requires read access.",
        "security": [
          {
            "OAuth2Auth": [
              "users:read"
            ]
          }
        ],
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "User data retrieved",
            "content": {
              "application/json": {
                "schema": {
                  "\$ref": "#/components/schemas/User"
                }
              }
            }
          },
          "401": {
            "\$ref": "#/components/responses/Unauthorized"
          },
          "403": {
            "\$ref": "#/components/responses/Forbidden"
          },
          "404": {
            "\$ref": "#/components/responses/NotFound"
          },
          "500": {
            "\$ref": "#/components/responses/ServerError"
          }
        }
      },
      "put": {
        "summary": "Update an existing user",
        "description": "Modifies user records. Requires write access.",
        "security": [
          {
            "OAuth2Auth": [
              "users:write"
            ]
          }
        ],
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "\$ref": "#/components/schemas/UserFields"
              }
            }
          }
        ],
        "responses": {
          "200": {
            "description": "User updated successfully",
            "content": {
              "application/json": {
                "schema": {
                  "\$ref": "#/components/schemas/User"
                }
              }
            }
          },
          "400": {
            "\$ref": "#/components/responses/BadRequest"
          },
          "401": {
            "\$ref": "#/components/responses/Unauthorized"
          },
          "403": {
            "\$ref": "#/components/responses/Forbidden"
          },
          "404": {
            "\$ref": "#/components/responses/NotFound"
          },
          "500": {
            "\$ref": "#/components/responses/ServerError"
          }
        }
      },
      "delete": {
        "summary": "Remove a user by ID",
        "description": "Destructive operation. Restricted exclusively for full system admins.",
        "security": [
          {
            "OAuth2Auth": [
              "admin:all"
            ]
          }
        ],
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "User deleted successfully"
          },
          "401": {
            "\$ref": "#/components/responses/Unauthorized"
          },
          "403": {
            "\$ref": "#/components/responses/Forbidden"
          },
          "404": {
            "\$ref": "#/components/responses/NotFound"
          },
          "500": {
            "\$ref": "#/components/responses/ServerError"
          }
        }
      }
    }
  },
  "components": {
    "securitySchemes": {
      "OAuth2Auth": {
        "type": "oauth2",
        "description": "This API uses OAuth2 with JWT tokens and scope-based permissions.",
        "flows": {
          "authorizationCode": {
            "authorizationUrl": "https://example.com",
            "tokenUrl": "https://example.com",
            "scopes": {
              "users:read": "Grants read access to user profile data.",
              "users:write": "Grants permission to create and modify users.",
              "admin:all": "Grants full access to destructive actions like deletions."
            }
          }
        }
      }
    },
    "responses": {
      "BadRequest": {
        "description": "Invalid request parameters or payload",
        "content": {
          "application/json": {
            "schema": {
              "\$ref": "#/components/schemas/ErrorResponse"
            }
          }
        }
      },
      "Unauthorized": {
        "description": "Authentication token is missing, expired, or invalid",
        "content": {
          "application/json": {
            "schema": {
              "\$ref": "#/components/schemas/ErrorResponse"
            }
          }
        }
      },
      "Forbidden": {
        "description": "The authenticated client lacks the required OAuth2 scope",
        "content": {
          "application/json": {
            "schema": {
              "\$ref": "#/components/schemas/ErrorResponse"
            }
          }
        }
      },
      "NotFound": {
        "description": "The requested resource was not found",
        "content": {
          "application/json": {
            "schema": {
              "\$ref": "#/components/schemas/ErrorResponse"
            }
          }
        }
      },
      "ServerError": {
        "description": "An unexpected internal server error occurred",
        "content": {
          "application/json": {
            "schema": {
              "\$ref": "#/components/schemas/ErrorResponse"
            }
