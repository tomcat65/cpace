# Unified Project Structure

Create a monorepo structure that accommodates both frontend and backend, adapted for Firebase and npm workspaces:

```plaintext
cpace-texas/
├── .github/                           # CI/CD workflows
│   └── workflows/
│       ├── ci.yaml                    # Test and lint
│       ├── deploy-staging.yaml        # Staging deployment
│       └── deploy-production.yaml     # Production deployment
├── apps/                              # Application packages
│   ├── web/                           # Frontend React application
│   │   ├── src/
│   │   │   ├── components/            # UI components
│   │   │   ├── features/              # Feature modules
│   │   │   ├── pages/                 # Route components
│   │   │   ├── hooks/                 # Custom React hooks
│   │   │   ├── services/              # API client services
│   │   │   ├── stores/                # Zustand state stores
│   │   │   └── styles/                # Global styles/themes
│   │   ├── public/                    # Static assets
│   │   ├── tests/                     # Frontend tests
│   │   ├── vite.config.ts
│   │   └── package.json
│   └── functions/                     # Firebase Cloud Functions
│       ├── src/
│       │   ├── api/                   # HTTP endpoints
│       │   ├── triggers/              # Firestore triggers
│       │   ├── services/              # Business logic
│       │   ├── repositories/          # Data access layer
│       │   └── middleware/            # Express middleware
│       ├── tests/                     # Backend tests
│       └── package.json
├── packages/                          # Shared packages
│   ├── shared/                        # Shared types/utilities
│   │   ├── src/
│   │   │   ├── types/                 # TypeScript interfaces
│   │   │   ├── constants/             # Shared constants
│   │   │   ├── utils/                 # Shared utilities
│   │   │   └── schemas/               # Zod validation schemas
│   │   └── package.json
│   └── config/                        # Shared configuration
│       ├── eslint/
│       ├── typescript/
│       └── jest/
├── infrastructure/                    # Firebase and GCP config
│   ├── firebase/
│   │   ├── firestore.rules
│   │   ├── firestore.indexes.json
│   │   └── firebase.json
│   └── terraform/                     # Additional GCP resources
├── scripts/                           # Build/deploy scripts
├── docs/                              # Documentation
│   ├── prd.md
│   ├── architecture.md
│   └── api.md
├── .env.example                       # Environment template
├── package.json                       # Root package.json
├── firebase.json                      # Firebase configuration
└── README.md
```

## Package.json Workspace Configuration

```json
// Root package.json
{
  "name": "cpace-texas",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces",
    "test": "npm run test --workspaces",
    "lint": "eslint . --ext .ts,.tsx --fix",
    "dev": "concurrently \"npm run dev -w apps/web\" \"npm run dev -w apps/functions\"",
    "deploy:staging": "./scripts/deploy-staging.sh",
    "deploy:production": "./scripts/deploy-production.sh"
  },
  "devDependencies": {
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "concurrently": "^8.0.0",
    "eslint": "^8.40.0",
    "prettier": "^3.0.0",
    "typescript": "^5.3.0"
  }
}
```
