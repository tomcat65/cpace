# Data Models

Define the core data models/entities that will be shared between frontend and backend. These TypeScript interfaces will live in `/packages/shared` for cross-stack type safety.

## User
**Purpose:** Represents all platform users with role-based access control

**Key Attributes:**
- id: string - Firebase Auth UID
- email: string - Primary contact email
- role: 'property_owner' | 'contractor' | 'admin' - User type
- profile: UserProfile - Extended profile information
- createdAt: Timestamp - Account creation date
- lastActive: Timestamp - Last platform activity

**TypeScript Interface:**
```typescript
interface User {
  id: string;
  email: string;
  role: 'property_owner' | 'contractor' | 'admin';
  profile: UserProfile;
  createdAt: Timestamp;
  lastActive: Timestamp;
  emailVerified: boolean;
  subscriptionTier: 'free' | 'professional' | 'enterprise';
}

interface UserProfile {
  firstName: string;
  lastName: string;
  company?: string;
  phone?: string;
  title?: string;
  photoURL?: string;
  preferences: UserPreferences;
}
```

**Relationships:**
- Owns Projects (if property_owner)
- Owns ContractorProfile (if contractor)
- Has Notifications
- Creates Conversations

## Project
**Purpose:** Industrial facility CPACE project seeking contractor matches

**Key Attributes:**
- id: string - Auto-generated project ID
- ownerId: string - Reference to User
- facilityDetails: FacilityDetails - Size, location, energy usage
- projectScope: ProjectScope - Desired improvements, timeline
- status: ProjectStatus - draft, active, matched, completed
- visibility: ProjectVisibility - Privacy settings
- createdAt: Timestamp - Creation date
- budget: BudgetRange - Estimated project value

**TypeScript Interface:**
```typescript
interface Project {
  id: string;
  ownerId: string;
  facilityDetails: FacilityDetails;
  projectScope: ProjectScope;
  status: 'draft' | 'active' | 'matched' | 'completed' | 'cancelled';
  visibility: ProjectVisibility;
  createdAt: Timestamp;
  updatedAt: Timestamp;
  budget: BudgetRange;
  matchedContractors: string[]; // Contractor IDs
  county: string; // Texas county for CPACE eligibility
}

interface FacilityDetails {
  name: string;
  address: Address;
  squareFootage: number;
  facilityType: 'manufacturing' | 'warehouse' | 'office' | 'mixed' | 'other';
  currentEnergyUsage: EnergyUsage;
  yearBuilt?: number;
}

interface ProjectScope {
  technologies: TechnologyType[];
  timeline: 'immediate' | '3_months' | '6_months' | '12_months' | 'planning';
  description: string;
  goals: string[];
}
```

**Relationships:**
- Owned by User (property_owner)
- Has many Matches
- Has many Documents
- Has Conversations

## ContractorProfile
**Purpose:** Detailed contractor capabilities and verification status

**Key Attributes:**
- userId: string - Reference to User account
- companyName: string - Business name
- capabilities: Capabilities - Technologies, certifications
- serviceAreas: string[] - Texas counties served
- portfolio: PortfolioItem[] - Past projects
- verificationStatus: VerificationStatus - Admin approval
- ratings: ContractorRatings - Performance metrics

**TypeScript Interface:**
```typescript
interface ContractorProfile {
  userId: string;
  companyName: string;
  capabilities: Capabilities;
  serviceAreas: string[]; // Texas county codes
  portfolio: PortfolioItem[];
  verificationStatus: VerificationStatus;
  ratings: ContractorRatings;
  insuranceVerified: boolean;
  licenseNumbers: LicenseInfo[];
  createdAt: Timestamp;
  responseTime: number; // Average hours to respond
}

interface Capabilities {
  technologies: TechnologyType[];
  certifications: Certification[];
  projectSizeRange: {
    min: number; // in dollars
    max: number;
  };
  yearsExperience: number;
}

interface VerificationStatus {
  verified: boolean;
  verifiedAt?: Timestamp;
  verifiedBy?: string; // Admin ID
  documents: string[]; // Storage URLs
}
```

**Relationships:**
- Belongs to User (contractor)
- Has many Matches
- Receives Leads

## Match
**Purpose:** Represents a potential project-contractor pairing

**Key Attributes:**
- id: string - Match identifier
- projectId: string - Reference to Project
- contractorId: string - Reference to ContractorProfile
- score: number - Algorithm confidence (0-100)
- status: MatchStatus - pending, accepted, rejected
- createdAt: Timestamp - When match was made
- fee: MatchFee - Lead generation fee if successful
