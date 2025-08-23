# Testing Strategy

Define comprehensive testing approach for the fullstack CPACE-Texas.com application.

## Testing Pyramid

```
        E2E Tests (10%)
       /              \
    Integration Tests (20%)
   /                    \
Frontend Unit (35%)  Backend Unit (35%)
```

## Test Organization

### Frontend Tests
```
apps/web/tests/
├── unit/                           # Component and hook unit tests
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── stores/
├── integration/                    # Feature integration tests
│   ├── auth-flow.test.tsx
│   ├── project-creation.test.tsx
│   └── contractor-matching.test.tsx
├── e2e/                           # End-to-end tests
│   ├── user-registration.spec.ts
│   ├── project-workflow.spec.ts
│   └── contractor-onboarding.spec.ts
└── __mocks__/                     # Test mocks
    ├── firebase.ts
    ├── stripe.ts
    └── openai.ts
```

### Backend Tests
```
apps/functions/tests/
├── unit/                          # Service and utility unit tests
│   ├── services/
│   ├── repositories/
│   ├── utils/
│   └── middleware/
├── integration/                   # API and workflow integration tests
│   ├── api/
│   ├── triggers/
│   └── external/
└── fixtures/                      # Test data and factories
    ├── users.json
    ├── projects.json
    └── factories/
```
