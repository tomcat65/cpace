# Monitoring and Observability

Define monitoring strategy for the fullstack CPACE-Texas.com application.

## Monitoring Stack

- **Frontend Monitoring:** Google Analytics 4 + Firebase Performance Monitoring + Sentry
- **Backend Monitoring:** Google Cloud Monitoring + Cloud Logging + Firebase Functions Insights
- **Error Tracking:** Sentry with custom error grouping and alert rules
- **Performance Monitoring:** Firebase Performance SDK + Web Core Vitals
- **Business Analytics:** Google Analytics 4 + Custom BigQuery exports
- **Uptime Monitoring:** Google Cloud Monitoring uptime checks

## Key Metrics

### Frontend Metrics

**Core Web Vitals:**
- First Contentful Paint (FCP): Target < 1.8s
- Largest Contentful Paint (LCP): Target < 2.5s
- First Input Delay (FID): Target < 100ms
- Cumulative Layout Shift (CLS): Target < 0.1

**JavaScript Performance:**
- Bundle size: Target < 500KB gzipped
- JavaScript errors: Target < 0.1% error rate
- API response times: Target < 500ms p95

### Backend Metrics

**API Performance:**
- Request rate: Monitor requests/second
- Error rate: Target < 1% of all requests
- Response time: Target < 200ms p95
- Database query performance: Target < 100ms p95

**Business Metrics:**
- User registration rate: Track daily/weekly trends
- Project creation rate: Track conversion funnel
- Matching success rate: Track algorithm effectiveness
- AI cost per interaction: Monitor budget adherence

## Implementation Details

### Frontend Monitoring Setup

```typescript
// Performance monitoring initialization
import { getPerformance, trace } from 'firebase/performance';
import { getAnalytics, logEvent } from 'firebase/analytics';
import * as Sentry from '@sentry/react';

const performance = getPerformance(app);
const analytics = getAnalytics(app);

Sentry.init({
  dsn: process.env.VITE_SENTRY_DSN,
  environment: process.env.VITE_ENVIRONMENT,
  integrations: [
    new Sentry.BrowserTracing({
      tracingOrigins: ['localhost', 'cpace-texas.com'],
    }),
  ],
  tracesSampleRate: 0.1,
});

export class PerformanceTracker {
  static trackPageLoad(pageName: string): void {
    const pageTrace = trace(performance, `page_${pageName}`);
    pageTrace.start();
    
    window.addEventListener('load', () => {
      pageTrace.stop();
      logEvent(analytics, 'page_view', {
        page_title: pageName,
        page_location: window.location.href
      });
    });
  }
  
  static trackAPICall(endpoint: string, startTime: number, success: boolean): void {
    const duration = Date.now() - startTime;
    
    if (duration > 2000) {
      Sentry.addBreadcrumb({
        message: 'Slow API call',
        category: 'performance',
        level: 'warning',
        data: { endpoint, duration, success }
      });
    }
    
    logEvent(analytics, 'api_call', {
      endpoint,
      duration,
      success
    });
  }
}
```

### Backend Monitoring Setup

```typescript
// Cloud Functions monitoring
import { logger } from 'firebase-functions';

export class BackendMonitoring {
  static trackFunctionPerformance<T>(
    functionName: string,
    operation: () => Promise<T>
  ): Promise<T> {
    const startTime = Date.now();
    
    return operation()
      .then(result => {
        const duration = Date.now() - startTime;
        
        if (duration > 5000) {
          logger.warn('Slow function execution', {
            functionName,
            duration
          });
        }
        
        return result;
      })
      .catch(error => {
        logger.error('Function error', {
          functionName,
          error: error.message
        });
        throw error;
      });
  }
  
  static trackAICosts(model: string, tokens: number, cost: number): void {
    logger.info('AI usage tracked', { model, tokens, cost });
    
    if (cost > 5.0) {
      logger.warn('High AI cost detected', { model, tokens, cost });
    }
  }
}
```
