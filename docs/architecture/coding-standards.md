# Coding Standards

Define MINIMAL but CRITICAL standards for AI agents and developers working on CPACE-Texas.com.

## Critical Fullstack Rules

- **Type Sharing:** Always define types in `packages/shared` and import from there. Never duplicate type definitions between frontend and backend.
- **API Calls:** Never make direct HTTP calls - use the service layer (`@/services/api/*`). All API communication must go through centralized client with error handling.
- **Environment Variables:** Access only through config objects, never `process.env` directly. Use `@/config/environment.ts` for frontend and `src/config/index.ts` for backend.
- **Error Handling:** All API routes must use the standard error handler. All promises must have proper error boundaries and user-friendly error messages.
- **State Updates:** Never mutate state directly - use proper state management patterns (Zustand actions, Firestore transactions).
- **Authentication:** Always verify auth state before protected operations. Use `useAuth()` hook on frontend, `authenticate` middleware on backend.
- **Data Validation:** Validate all inputs using Zod schemas from `packages/shared/schemas`. Server-side validation is mandatory for all endpoints.
- **AI Interactions:** Monitor token usage and costs. Always have fallback for AI failures. Cache common responses when appropriate.

## Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `ProjectCard.tsx`, `ContractorProfile.tsx` |
| Hooks | camelCase with 'use' | - | `useAuth.ts`, `useFirestore.ts` |
| API Routes | - | kebab-case | `/api/user-profile`, `/api/project-matches` |
| Database Collections | - | snake_case | `user_profiles`, `project_matches` |
| Functions | camelCase | camelCase | `calculateScore()`, `sendNotification()` |
| Constants | SCREAMING_SNAKE_CASE | SCREAMING_SNAKE_CASE | `API_BASE_URL`, `MAX_FILE_SIZE` |

## TypeScript Standards

```typescript
// Strict TypeScript configuration - NO exceptions
{
  "strict": true,
  "noImplicitAny": true,
  "noImplicitReturns": true
}

// Function signatures - always specify return types
export async function createProject(data: CreateProjectDTO): Promise<Project> {
  // implementation
}

// Error handling - always type errors
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  if (error instanceof ValidationError) {
    throw new AppError('Invalid input', 400);
  }
  logger.error('Unexpected error', { error: error.message });
  throw new AppError('Internal server error', 500);
}
```
