# Error Handling Strategy

Define unified error handling across frontend and backend for CPACE-Texas.com.

## Error Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as API Gateway
    participant SVC as Service Layer
    participant DB as Database
    participant EXT as External API
    participant LOG as Logging
    participant USER as User

    FE->>API: Request with invalid data
    API->>API: Validation error
    API->>LOG: Log validation failure
    API-->>FE: 400 + structured error
    FE->>FE: Parse error response
    FE->>USER: User-friendly message
    
    FE->>API: Valid request
    API->>SVC: Process request
    SVC->>EXT: Call external API
    EXT-->>SVC: Network timeout
    SVC->>LOG: Log external failure
    SVC->>SVC: Implement fallback
    SVC-->>API: Partial success response
    API-->>FE: 200 + warning message
    FE->>USER: Success with warning
```

## Error Response Format

```typescript
// Standardized error response structure
interface ApiError {
  error: {
    code: string;           // Machine-readable error code
    message: string;        // Human-readable error message
    details?: Record<string, any>; // Additional error context
    timestamp: string;      // ISO timestamp
    requestId: string;      // Unique request identifier
    retryable?: boolean;    // Whether client should retry
  };
}
```

## Frontend Error Handling

```typescript
// Global error boundary component
export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo): void {
    logger.error('React Error Boundary caught error', {
      error: error.message,
      stack: error.stack,
      componentStack: errorInfo.componentStack
    });
  }

  render(): ReactNode {
    if (this.state.hasError) {
      return (
        <Alert severity="error">
          <strong>Something went wrong</strong>
          <br />
          We apologize for the inconvenience. Our team has been notified.
        </Alert>
      );
    }
    return this.props.children;
  }
}
```

## Backend Error Handling

```typescript
// Custom error classes
export class AppError extends Error {
  public readonly statusCode: number;
  public readonly code: string;
  public readonly retryable: boolean;
  
  constructor(
    message: string,
    statusCode: number = 500,
    code?: string,
    retryable: boolean = false
  ) {
    super(message);
    this.statusCode = statusCode;
    this.code = code || this.getDefaultCode(statusCode);
    this.retryable = retryable;
  }
}

// Global error handler middleware
export function errorHandler(
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
): void {
  const requestId = req.headers['x-request-id'] as string || generateRequestId();
  
  let statusCode = 500;
  let errorCode = 'SERVER_ERROR';
  let message = 'Internal server error';
  
  if (error instanceof AppError) {
    statusCode = error.statusCode;
    errorCode = error.code;
    message = error.message;
  }
  
  // Log error with context
  logger.error('API error occurred', {
    requestId,
    errorCode,
    message: error.message,
    statusCode,
    url: req.url,
    method: req.method,
    userId: (req as any).user?.uid
  });
  
  // Send error response
  const errorResponse: ApiError = {
    error: {
      code: errorCode,
      message: statusCode >= 500 ? 'Internal server error' : message,
      timestamp: new Date().toISOString(),
      requestId
    }
  };
  
  res.status(statusCode).json(errorResponse);
}
```
