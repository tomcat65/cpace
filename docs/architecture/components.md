# Components

Based on the architectural patterns, tech stack, and data models, here are the major logical components across the fullstack:

## Frontend Components

### Web Application Shell
**Responsibility:** Root application container providing layout, routing, authentication context, and global state management

**Key Interfaces:**
- AuthProvider - Firebase authentication wrapper
- RouterProvider - React Router configuration
- ThemeProvider - shadcn/ui theme configuration
- GlobalStateProvider - Zustand store initialization

**Dependencies:** React, React Router, shadcn/ui, Tailwind CSS, Framer Motion, Firebase Auth SDK, Zustand

**Technology Stack:** React 18.2+, TypeScript, Vite build system

### Authentication Module
**Responsibility:** Handle user registration, login, role-based access control, and session management

**Key Interfaces:**
- useAuth() hook - Current user state and auth methods
- ProtectedRoute component - Route guards
- RoleBasedAccess component - Conditional rendering by role

**Dependencies:** Firebase Auth, Web Application Shell

**Technology Stack:** Firebase Auth SDK, React Context API, TypeScript

### Project Management Module
**Responsibility:** Create, edit, and manage CPACE projects with progressive disclosure forms

**Key Interfaces:**
- ProjectWizard component - Multi-step project creation
- ProjectList component - Browse and filter projects
- ProjectDetails component - View and edit project

**Dependencies:** API Client, Document Upload Module, Form Validation

**Technology Stack:** React Hook Form, shadcn/ui components with custom stepper, Framer Motion, Firestore real-time listeners

### AI Chat Interface
**Responsibility:** Conversational interface for project assessment and platform guidance

**Key Interfaces:**
- ChatWidget component - Floating chat interface
- MessageList component - Conversation history
- QuickActions component - Suggested responses

**Dependencies:** Conversation API, Web Application Shell

**Technology Stack:** React, WebSocket connection via Firestore, Markdown renderer

## Backend Components

### API Gateway
**Responsibility:** Route requests, handle authentication, rate limiting, and request validation

**Key Interfaces:**
- Express middleware stack
- Firebase Auth verification
- Rate limiting by tier
- Request/Response logging

**Dependencies:** Express.js, Firebase Admin SDK

**Technology Stack:** Cloud Functions, Express 4.18+, TypeScript

### Business Logic Services
**Responsibility:** Core business operations including matching algorithm, fee calculations, and workflow orchestration

**Key Interfaces:**
- ProjectService - Project CRUD and state management
- MatchingService - Contractor-project matching algorithm
- PaymentService - Fee calculation and Stripe integration
- NotificationService - Email and in-app notifications

**Dependencies:** Data Access Layer, External Service Integrations

**Technology Stack:** TypeScript classes, Dependency injection pattern

### AI Integration Service
**Responsibility:** Manage OpenAI API interactions, conversation context, and cost optimization

**Key Interfaces:**
- ChatCompletionService - OpenAI API wrapper
- ConversationManager - Context and memory management
- CostMonitor - Track and limit AI usage
- PromptTemplates - CPACE-specific prompts

**Dependencies:** OpenAI SDK, Firestore, Business Logic Services

**Technology Stack:** LangChain.js, OpenAI Node SDK, TypeScript
