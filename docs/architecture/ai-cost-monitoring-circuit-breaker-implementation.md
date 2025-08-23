# AI Cost Monitoring & Circuit Breaker Implementation

## AI Cost Control System
```typescript
class AICostMonitor {
  private monthlyBudget = 1000; // $1000 monthly limit
  private currentSpend = 0;
  private usageHistory: AIUsageRecord[] = [];
  
  async checkBudget(estimatedCost: number): Promise<{ allowed: boolean; reason?: string }> {
    // Hard limit check
    if (this.currentSpend + estimatedCost > this.monthlyBudget) {
      await this.triggerEmergencyFallback();
      return { allowed: false, reason: 'Monthly budget exceeded' };
    }
    
    // Soft warning at 90%
    if (this.currentSpend + estimatedCost > this.monthlyBudget * 0.9) {
      await this.triggerCostWarning();
      return { allowed: false, reason: 'Approaching budget limit' };
    }
    
    // Rate limiting for expensive operations
    const recentExpensiveOps = this.getRecentExpensiveOperations();
    if (recentExpensiveOps > 10) { // Max 10 expensive ops per hour
      return { allowed: false, reason: 'Rate limited for cost control' };
    }
    
    return { allowed: true };
  }
  
  private async triggerEmergencyFallback(): Promise<void> {
    // Switch to template responses
    await this.enableTemplateMode();
    
    // Notify admins
    await this.sendBudgetAlert('CRITICAL: AI budget exceeded');
    
    // Log incident
    logger.critical('AI budget exceeded, fallback activated');
  }
  
  async trackUsage(model: string, tokens: number, cost: number): Promise<void> {
    this.currentSpend += cost;
    this.usageHistory.push({
      timestamp: new Date(),
      model,
      tokens,
      cost,
      userId: this.getCurrentUserId()
    });
    
    // Persist to Firestore for analytics
    await this.persistUsageRecord();
  }
}

## Fallback Response System
class AIFallbackService {
  private templateResponses = {
    'project_assessment': [
      'Based on your facility details, CPACE financing could be a good fit. Let me connect you with our specialists.',
      'Your project shows potential for energy savings. Would you like to explore contractor options?'
    ],
    'general_inquiry': [
      'I can help you understand CPACE financing options. What specific questions do you have?',
      'Let me provide some general information about clean energy projects for industrial facilities.'
    ]
  };
  
  async getFallbackResponse(intent: string, context: ConversationContext): Promise<string> {
    const templates = this.templateResponses[intent] || this.templateResponses['general_inquiry'];
    const randomTemplate = templates[Math.floor(Math.random() * templates.length)];
    
    // Log fallback usage for improvement
    logger.info('AI fallback response used', { intent, userId: context.userId });
    
    return randomTemplate;
  }
}
```

## Circuit Breaker Pattern Implementation
```typescript
class CircuitBreaker {
  private failures = 0;
  private nextAttempt = Date.now();
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private readonly failureThreshold = 5;
  private readonly recoveryTimeout = 60000; // 1 minute
  
  async execute<T>(operation: () => Promise<T>, serviceName: string): Promise<T> {
    if (this.state === 'OPEN') {
      if (this.nextAttempt <= Date.now()) {
        this.state = 'HALF_OPEN';
        logger.info(`Circuit breaker ${serviceName} attempting recovery`);
      } else {
        throw new ServiceUnavailableError(`${serviceName} circuit breaker is OPEN`);
      }
    }
    
    try {
      const result = await this.executeWithTimeout(operation, 30000); // 30s timeout
      this.onSuccess(serviceName);
      return result;
    } catch (error) {
      this.onFailure(serviceName, error);
      throw error;
    }
  }
  
  private async executeWithTimeout<T>(operation: () => Promise<T>, timeout: number): Promise<T> {
    return Promise.race([
      operation(),
      new Promise<never>((_, reject) => 
        setTimeout(() => reject(new TimeoutError('Operation timed out')), timeout)
      )
    ]);
  }
  
  private onSuccess(serviceName: string): void {
    this.failures = 0;
    this.state = 'CLOSED';
    logger.info(`Circuit breaker ${serviceName} reset to CLOSED`);
  }
  
  private onFailure(serviceName: string, error: Error): void {
    this.failures++;
    logger.warn(`Circuit breaker ${serviceName} failure ${this.failures}/${this.failureThreshold}`, { error: error.message });
    
    if (this.failures >= this.failureThreshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.recoveryTimeout;
      logger.error(`Circuit breaker ${serviceName} opened due to repeated failures`);
    }
  }
}

// Service implementations with circuit breakers
class ExternalServiceManager {
  private openAICircuitBreaker = new CircuitBreaker();
  private stripeCircuitBreaker = new CircuitBreaker();
  private sendGridCircuitBreaker = new CircuitBreaker();
  
  async callOpenAI(prompt: string): Promise<string> {
    return this.openAICircuitBreaker.execute(async () => {
      const response = await openai.chat.completions.create({
        model: 'gpt-4-turbo-preview',
        messages: [{ role: 'user', content: prompt }]
      });
      return response.choices[0].message.content;
    }, 'OpenAI');
  }
  
  async processPayment(paymentData: PaymentRequest): Promise<PaymentResult> {
    return this.stripeCircuitBreaker.execute(async () => {
      return await stripe.paymentIntents.create(paymentData);
    }, 'Stripe');
  }
  
  async sendEmail(emailData: EmailRequest): Promise<void> {
    return this.sendGridCircuitBreaker.execute(async () => {
      await sendGrid.send(emailData);
    }, 'SendGrid');
  }
}
```

### Data Access Layer
**Responsibility:** Abstract Firestore operations with repository pattern for future migration flexibility

**Key Interfaces:**
- UserRepository
- ProjectRepository
- MatchRepository
- ConversationRepository

**Dependencies:** Firestore Admin SDK

**Technology Stack:** Firestore Admin SDK, TypeScript interfaces

## Shared Components

### Type Definitions Package
**Responsibility:** Shared TypeScript interfaces and constants used across frontend and backend

**Key Interfaces:**
- Data model interfaces
- API request/response types
- Validation schemas
- Constants and enums

**Dependencies:** None (leaf package)

**Technology Stack:** TypeScript, Zod for runtime validation
