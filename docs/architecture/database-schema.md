# Database Schema

Transform the conceptual data models into concrete Firestore NoSQL schemas with collections, documents, and subcollections:

## Firestore Collection Structure

```javascript
// Root Collections
/users/{userId}
/projects/{projectId}
/contractors/{userId}
/matches/{matchId}
/conversations/{conversationId}
/notifications/{notificationId}
/config/{configDoc}

// Subcollections
/users/{userId}/notifications/{notificationId}
/projects/{projectId}/documents/{documentId}
/projects/{projectId}/matches/{matchId}
/conversations/{conversationId}/messages/{messageId}
```

## User Collection Schema

```typescript
// Collection: /users/{userId}
{
  // Document ID: Firebase Auth UID
  id: string,
  email: string,
  role: 'property_owner' | 'contractor' | 'admin',
  profile: {
    firstName: string,
    lastName: string,
    company?: string,
    phone?: string,
    title?: string,
    photoURL?: string,
    preferences: {
      emailNotifications: boolean,
      smsNotifications: boolean,
      marketingEmails: boolean
    }
  },
  subscriptionTier: 'free' | 'professional' | 'enterprise',
  subscription: {
    stripeCustomerId?: string,
    stripeSubscriptionId?: string,
    currentPeriodEnd?: Timestamp,
    status: 'active' | 'canceled' | 'past_due'
  },
  createdAt: Timestamp,
  lastActive: Timestamp,
  emailVerified: boolean,
  
  // Denormalized data for queries
  stats: {
    projectsCreated?: number,      // for property owners
    leadsReceived?: number,        // for contractors
    matchesAccepted?: number,      // for contractors
    averageResponseTime?: number   // for contractors (hours)
  }
}
```

## Project Collection Schema

```typescript
// Collection: /projects/{projectId}
{
  // Document ID: Auto-generated
  id: string,
  ownerId: string,
  ownerName: string, // Denormalized for display
  
  facilityDetails: {
    name: string,
    address: {
      street: string,
      city: string,
      state: 'TX',
      zipCode: string,
      county: string, // Critical for CPACE eligibility
      coordinates: {  // From Google Maps geocoding
        lat: number,
        lng: number
      }
    },
    squareFootage: number,
    facilityType: 'manufacturing' | 'warehouse' | 'office' | 'mixed' | 'other',
    currentEnergyUsage: {
      monthlyKwh: number,
      monthlyGas?: number,
      annualCost: number
    },
    yearBuilt?: number
  },
  
  projectScope: {
    technologies: string[], // ['solar', 'hvac', 'lighting', 'energy_storage']
    timeline: 'immediate' | '3_months' | '6_months' | '12_months' | 'planning',
    description: string,
    goals: string[]
  },
  
  budget: {
    min: number,
    max: number,
    showToContractors: boolean
  },
  
  status: 'draft' | 'active' | 'matched' | 'in_progress' | 'completed' | 'cancelled',
  visibility: 'public' | 'invited_only' | 'hidden',
  
  // AI Assessment results
  assessment: {
    viabilityScore: number, // 0-100
    eligiblePrograms: string[],
    estimatedSavings: {
      annual: number,
      totalOver20Years: number
    },
    recommendations: string[],
    assessedAt: Timestamp
  },
  
  createdAt: Timestamp,
  updatedAt: Timestamp,
  
  // Denormalized for queries
  activeMatchCount: number,
  interestedContractorCount: number
}
```

## Performance Optimization Strategies

1. **Composite Indexes** - Create for all common query patterns
2. **Denormalization** - Store user names, counts to avoid joins
3. **Subcollection Usage** - Messages under conversations for scalability
4. **Batch Operations** - Update counters in batches
5. **Offline Persistence** - Enable for mobile users
6. **Query Cursors** - Implement pagination for large result sets
