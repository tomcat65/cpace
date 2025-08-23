# API Specification

Based on the REST API choice from our Tech Stack, here's the OpenAPI 3.0 specification for CPACE-Texas.com:

## REST API Specification

```yaml
openapi: 3.0.0
info:
  title: CPACE-Texas Marketplace API
  version: 1.0.0
  description: REST API for Texas Industrial Clean Energy Marketplace
servers:
  - url: https://api.cpace-texas.com/v1
    description: Production API
  - url: http://localhost:5001/cpace-texas-dev/us-central1/api/v1
    description: Local development (Firebase Emulator)

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  
  schemas:
    Project:
      type: object
      properties:
        id: 
          type: string
        facilityDetails:
          $ref: '#/components/schemas/FacilityDetails'
        projectScope:
          $ref: '#/components/schemas/ProjectScope'
        status:
          type: string
          enum: [draft, active, matched, completed, cancelled]
    
    Match:
      type: object
      properties:
        id:
          type: string
        projectId:
          type: string
        contractorId:
          type: string
        score:
          type: number
          minimum: 0
          maximum: 100
        status:
          type: string
          enum: [pending, viewed, interested, accepted, rejected]

paths:
  /auth/register:
    post:
      summary: Register new user
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
                role:
                  type: string
                  enum: [property_owner, contractor]
                profile:
                  type: object
      responses:
        201:
          description: User created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  user:
                    $ref: '#/components/schemas/User'
                  token:
                    type: string

  /projects:
    get:
      summary: List projects (filtered by user role)
      tags: [Projects]
      security:
        - bearerAuth: []
      parameters:
        - name: status
          in: query
          schema:
            type: string
            enum: [draft, active, matched, completed]
        - name: county
          in: query
          schema:
            type: string
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
        - name: offset
          in: query
          schema:
            type: integer
            default: 0
      responses:
        200:
          description: List of projects
          content:
            application/json:
              schema:
                type: object
                properties:
                  projects:
                    type: array
                    items:
                      $ref: '#/components/schemas/Project'
                  total:
                    type: integer
    
    post:
      summary: Create new project
      tags: [Projects]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Project'
      responses:
        201:
          description: Project created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Project'

  /ai/assess-project:
    post:
      summary: AI assessment of CPACE project viability
      tags: [AI Services]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                facilityDetails:
                  $ref: '#/components/schemas/FacilityDetails'
                projectGoals:
                  type: array
                  items:
                    type: string
      responses:
        200:
          description: Assessment results
          content:
            application/json:
              schema:
                type: object
                properties:
                  viabilityScore:
                    type: number
                  recommendations:
                    type: array
                    items:
                      type: string
                  estimatedSavings:
                    type: object
                  eligiblePrograms:
                    type: array
                    items:
                      type: string
```

## API Authentication & Authorization

All authenticated endpoints use Firebase JWT tokens with custom claims:
```typescript
interface CustomClaims {
  role: 'property_owner' | 'contractor' | 'admin';
  subscriptionTier: 'free' | 'professional' | 'enterprise';
  verified?: boolean;
}
```

## Error Response Format
```typescript
interface ApiError {
  error: {
    code: string; // e.g., 'PROJECT_NOT_FOUND'
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

## Rate Limiting
- Anonymous: 10 requests/minute
- Authenticated Free: 60 requests/minute
- Professional: 300 requests/minute
- Enterprise: 1000 requests/minute
