# Core Workflows

Illustrating key system workflows using sequence diagrams to show component interactions:

## User Registration and Onboarding Flow

```mermaid
sequenceDiagram
    participant U as User
    participant WA as Web App
    participant API as API Gateway
    participant FA as Firebase Auth
    participant FS as Firestore
    participant SG as SendGrid
    participant AI as AI Service

    U->>WA: Navigate to signup
    WA->>U: Display role selection (Owner/Contractor)
    U->>WA: Select role & enter details
    WA->>FA: Create auth account
    FA-->>WA: Return UID & token
    
    WA->>API: POST /auth/register
    API->>FS: Create user document
    API->>FS: Create role-specific profile
    API->>SG: Send welcome email
    API-->>WA: Registration complete
    
    alt is Property Owner
        WA->>AI: Start onboarding chat
        AI->>U: "Tell me about your facility..."
        U->>AI: Provides facility details
        AI->>FS: Save conversation context
        AI->>U: Guide to project creation
    else is Contractor
        WA->>U: Show profile wizard
        U->>WA: Enter capabilities & certs
        WA->>API: Save contractor profile
        API->>FS: Store profile (unverified)
        API->>Admin: Notify for verification
    end
```
