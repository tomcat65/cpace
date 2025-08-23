# Matching Algorithm Implementation

## Core Matching Engine
```typescript
class MatchingEngine {
  private weights = {
    technologyAlignment: 0.35,    // Primary compatibility factor
    geographicProximity: 0.25,   // Travel cost considerations
    projectSizefit: 0.20,        // Capability and capacity match
    availabilityScore: 0.20      // Response time and availability
  };

  calculateMatch(project: Project, contractor: ContractorProfile): MatchScore {
    const techScore = this.calculateTechAlignment(
      project.projectScope.technologies, 
      contractor.capabilities.technologies
    );
    const geoScore = this.calculateGeographicScore(
      project.facilityDetails.address, 
      contractor.serviceAreas
    );
    const sizeScore = this.calculateBudgetFit(
      project.budget, 
      contractor.capabilities.projectSizeRange
    );
    const availScore = this.calculateAvailabilityScore(contractor);
    
    const weightedScore = (
      techScore * this.weights.technologyAlignment + 
      geoScore * this.weights.geographicProximity +
      sizeScore * this.weights.projectSizefit +
      availScore * this.weights.availabilityScore
    );
    
    return Math.round(Math.min(100, Math.max(0, weightedScore)));
  }

  private calculateTechAlignment(projectTech: string[], contractorTech: string[]): number {
    const overlap = projectTech.filter(tech => contractorTech.includes(tech));
    const exactMatchScore = (overlap.length / projectTech.length) * 100;
    
    // Bonus for specialized technology matches
    const specialtyBonus = overlap.some(tech => 
      ['energy_storage', 'solar', 'geothermal'].includes(tech)
    ) ? 10 : 0;
    
    return Math.min(100, exactMatchScore + specialtyBonus);
  }

  private calculateGeographicScore(projectAddress: Address, serviceAreas: string[]): number {
    if (!serviceAreas.includes(projectAddress.county)) return 0;
    
    // Base score for serving the county
    let score = 80;
    
    // Bonus for local presence (same city)
    if (this.isLocalContractor(projectAddress, serviceAreas)) {
      score += 20;
    }
    
    return Math.min(100, score);
  }

  private calculateBudgetFit(projectBudget: BudgetRange, contractorRange: ProjectSizeRange): number {
    const projectMid = (projectBudget.min + projectBudget.max) / 2;
    
    if (projectMid < contractorRange.min || projectMid > contractorRange.max) {
      return 0; // Outside capability range
    }
    
    // Sweet spot scoring - peak at contractor's preferred range
    const contractorMid = (contractorRange.min + contractorRange.max) / 2;
    const distanceFromOptimal = Math.abs(projectMid - contractorMid) / contractorMid;
    
    return Math.max(50, 100 - (distanceFromOptimal * 50));
  }

  private calculateAvailabilityScore(contractor: ContractorProfile): number {
    const responseTime = contractor.responseTime || 48; // Default 48 hours
    const baseScore = Math.max(0, 100 - (responseTime * 2)); // Penalty for slow response
    
    // Bonus for verified and highly rated contractors
    const verificationBonus = contractor.verificationStatus.verified ? 10 : 0;
    const ratingBonus = contractor.ratings.averageRating > 4.5 ? 10 : 0;
    
    return Math.min(100, baseScore + verificationBonus + ratingBonus);
  }

  // Anti-bias measures
  randomizeEqualScores(matches: Match[]): Match[] {
    const grouped = this.groupByScore(matches);
    return Object.values(grouped)
      .flatMap(group => this.shuffleArray(group))
      .sort((a, b) => b.score - a.score);
  }
}
```

## Bias Prevention Strategy
```typescript
interface BiasPreventionRules {
  minimumDiversityInResults: number; // Require at least 3 different companies in top 10
  randomizationThreshold: number;    // Randomize matches within 5 points
  geographicDistribution: boolean;   // Ensure geographic diversity when possible
  companyCapLimits: number;         // Max 2 matches per company in single batch
}
```

**TypeScript Interface:**
```typescript
interface Match {
  id: string;
  projectId: string;
  contractorId: string;
  score: number; // 0-100 match confidence
  status: 'pending' | 'viewed' | 'interested' | 'accepted' | 'rejected';
  createdAt: Timestamp;
  respondedAt?: Timestamp;
  fee?: MatchFee;
  matchFactors: MatchFactors; // Why this match was made
}

interface MatchFee {
  amount: number; // in cents
  percentage: number; // 0.5-1%
  status: 'pending' | 'invoiced' | 'paid' | 'disputed';
  invoiceId?: string;
}

interface MatchFactors {
  technologyAlignment: number;
  geographicProximity: number;
  projectSizefit: number;
  availabilityScore: number;
}
```

**Relationships:**
- References Project
- References ContractorProfile
- Generates Notifications
- May create Invoice

## Conversation
**Purpose:** AI chatbot and user messaging threads

**Key Attributes:**
- id: string - Conversation identifier
- userId: string - User in conversation
- type: ConversationType - chatbot or user-to-user
- messages: Message[] - Conversation history
- context: ConversationContext - AI memory
- status: 'active' | 'archived' | 'escalated'

**TypeScript Interface:**
```typescript
interface Conversation {
  id: string;
  userId: string;
  type: 'ai_chatbot' | 'user_message' | 'support';
  messages: Message[];
  context: ConversationContext;
  status: 'active' | 'archived' | 'escalated';
  createdAt: Timestamp;
  lastMessageAt: Timestamp;
}

interface Message {
  id: string;
  senderId: string; // 'system' for AI
  content: string;
  timestamp: Timestamp;
  metadata?: MessageMetadata;
}

interface ConversationContext {
  userRole: string;
  projectId?: string;
  intent?: 'project_assessment' | 'contractor_search' | 'education' | 'support';
  aiConfidence?: number;
}
```

**Relationships:**
- Belongs to User
- May reference Project
- Contains Messages
