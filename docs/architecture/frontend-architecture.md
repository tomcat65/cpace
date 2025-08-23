# Frontend Architecture

Define frontend-specific architecture details for the CPACE-Texas.com React application with emphasis on **premium UI design** that differentiates from generic Material-UI applications.

## UI Architecture Philosophy

**CRITICAL DESIGN PRINCIPLE**: The UI must look modern, sharp, and crisp - conveying professional competence to industrial facility owners making million-dollar investment decisions. We reject the "just another web app" aesthetic in favor of premium design patterns.

## Premium UI Technology Stack

### 1. Component System: shadcn/ui Foundation
**Rationale**: shadcn/ui provides customizable, modern components that avoid the generic Material-UI look while maintaining accessibility and developer experience.

**Implementation Strategy**:
- Base components from shadcn/ui catalog
- Custom theme extending Tailwind CSS variables  
- Component composition over configuration
- Consistent design tokens across all interfaces

### 2. Sophisticated Background Effects
**Library**: `@paper-design/shaders-react`

**Implementation Configuration**:
```typescript
// Layering Strategy: Two MeshGradient components stacked
// Speed Differential: Primary (0.3) vs. Wireframe (0.2) for depth
// Color Strategy: Black anchors + violet/purple accents + strategic white
// Opacity Control: Wireframe at 60% for subtle overlay effect
// Container: Black fallback background with overflow: hidden

<div className="relative min-h-screen bg-black overflow-hidden">
  <MeshGradient
    speed={0.3}
    colors={['#000000', '#6366f1', '#8b5cf6', '#ffffff']}
    className="absolute inset-0"
  />
  <MeshGradient
    speed={0.2}
    wireframe={true}
    colors={['#000000', '#6366f1']}
    className="absolute inset-0 opacity-60"
  />
  <div className="relative z-10">
    {/* Content */}
  </div>
</div>
```

### 3. Premium Animation System
**Primary Library**: Framer Motion with specific implementation patterns

**Animation Categories**:

**Gooey/Morphing Effects**:
- Button groups that merge/separate on interaction
- Navigation items with blob-together transitions
- Search bars expanding with liquid blob effects

**Magnetic/Attraction Effects**:
- Magnetic buttons pulling cursor toward them
- Elements following mouse movement subtly
- Sticky cursor with particle trails
- Proximity-based hover animations

**Card Premium Effects**:
- 3D tilt with layered depth shadows
- Parallax layered movement on scroll
- Gradient shifts responding to mouse position
- Floating/levitation animations for featured content
- Glow propagation to nearby elements

**Background Interactions**:
- Liquid cursor morphing shape based on hover targets
- Particle systems reacting to mouse movement
- Gradient backgrounds shifting with interaction
- Floating geometric shapes with physics
- Mesh distortion effects on scroll

**Advanced Micro-interactions**:
- Self-drawing SVG animations for icons
- Reveal animations with sophisticated mask effects
- Elastic scaling transitions with proper easing
- Staggered entrance animations for lists
- Breathing/pulse effects during idle states

**Implementation Note**: All animations must request Framer Motion implementation with: *"Can you use motion/react when implementing this"*

### 4. Advanced Typography Strategy
**Core Strategy**: Dynamic font switching within sentences for visual impact

**Implementation Example**:
```typescript
// Multiple fonts loaded from Google Fonts
// Strategic word emphasis within sentences
<p className="text-lg">
  Transform your <span className="font-display text-violet-400">industrial facility</span> into a 
  <span className="font-accent text-white">clean energy</span> powerhouse with 
  <span className="font-mono text-green-400">CPACE financing</span>.
</p>
```

**Reference Implementation**: [Composio.dev](https://composio.dev/) typography patterns
**Font Resources**: [Google Fonts](https://fonts.google.com/)

### 5. Premium Visual Assets
**SVG Resource Strategy**:
- **Icons**: [Simple Icons](https://simpleicons.org)
- **Logos**: [Vector Logo Zone](https://www.vectorlogo.zone)  
- **General Icons**: [SVG Repo](https://www.svgrepo.com)
- **Illustrations**: [Undraw](https://undraw.co/illustrations)
- **Additional**: [Softr Free SVG Illustrations](https://www.softr.io/blog/free-svg-illustrations)
- **Conversion Tool**: [Image to SVG Converter](https://webutility.io/image-to-svg-converter)

### 6. Subagent Architecture Strategy
**Two-Tier UI Development**:
1. **Primary Agent (Winston)**: Overall architecture and system design
2. **shadcn-expert Subagent**: Specialized UI component implementation focusing on:
   - shadcn/ui component customization and composition
   - Premium animation implementation with Framer Motion
   - Typography strategies and font management
   - SVG integration and optimization
   - Performance optimization for complex visual effects

**Subagent Coordination Protocol**:
- Primary agent defines component requirements and design intent
- shadcn-expert implements with premium aesthetics and performance optimization
- Continuous feedback loop for visual refinement

### 7. Design Inspiration References
- **Layout Patterns**: [Land-book](https://land-book.com/) - Modern web design showcase
- **Mobile Patterns**: [Mobbin](https://mobbin.com/) - Mobile interface patterns
- **Typography Examples**: [Composio.dev](https://composio.dev/) - Dynamic font usage

## Performance-Focused Implementation
- **60fps Animations**: Hardware acceleration with transform3d
- **Debounced Interactions**: Mouse tracking and scroll events
- **Intersection Observer**: Trigger animations only when visible
- **Lazy Loading**: Complex visual effects loaded progressively
- **Bundle Optimization**: Tree-shaking and code-splitting for visual libraries

## Component Architecture

### Component Organization
```
src/
├── components/          # Reusable UI components
│   ├── common/         # Generic components
│   │   ├── Button/
│   │   ├── Card/
│   │   ├── Dialog/
│   │   └── LoadingSpinner/
│   ├── forms/          # Form components
│   │   ├── ProjectWizard/
│   │   ├── ContractorProfileForm/
│   │   └── fields/
│   └── layout/         # Layout components
│       ├── AppShell/
│       ├── Navigation/
│       └── Footer/
├── features/           # Feature-specific components
│   ├── auth/
│   ├── projects/
│   ├── contractors/
│   ├── matching/
│   ├── chat/
│   └── payments/
├── pages/             # Route components
│   ├── Home/
│   ├── Dashboard/
│   ├── Projects/
│   ├── Contractors/
│   └── Settings/
├── hooks/             # Custom React hooks
│   ├── useAuth.ts
│   ├── useFirestore.ts
│   ├── useChat.ts
│   └── usePayment.ts
├── services/          # API and external services
│   ├── api/
│   ├── firebase/
│   └── stripe/
├── stores/            # Zustand state stores
│   ├── authStore.ts
│   ├── projectStore.ts
│   └── uiStore.ts
├── utils/             # Utility functions
├── types/             # TypeScript types
└── styles/            # Global styles
```

### Component Template
```typescript
// Example: ProjectCard.tsx - Premium shadcn/ui Implementation
import React, { memo } from 'react';
import { motion } from 'framer-motion';
import { Card, CardContent, CardHeader } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Project } from '@cpace/shared/types';
import { formatCurrency, formatDate } from '@/utils/formatters';
import { useNavigate } from 'react-router-dom';
import { cn } from '@/lib/utils';

interface ProjectCardProps {
  project: Project;
  onSelect?: (project: Project) => void;
  showOwnerInfo?: boolean;
  className?: string;
}

export const ProjectCard = memo<ProjectCardProps>(({ 
  project, 
  onSelect,
  showOwnerInfo = false,
  className 
}) => {
  const navigate = useNavigate();
  
  const handleClick = () => {
    if (onSelect) {
      onSelect(project);
    } else {
      navigate(`/projects/${project.id}`);
    }
  };

  const statusColor = {
    'active': 'bg-green-500/20 text-green-300 border-green-500/30',
    'draft': 'bg-gray-500/20 text-gray-300 border-gray-500/30',
    'matched': 'bg-violet-500/20 text-violet-300 border-violet-500/30',
    'completed': 'bg-blue-500/20 text-blue-300 border-blue-500/30'
  }[project.status] || 'bg-gray-500/20 text-gray-300 border-gray-500/30';

  return (
    <motion.div
      whileHover={{ 
        y: -4,
        scale: 1.02,
        transition: { type: "spring", stiffness: 300, damping: 20 }
      }}
      whileTap={{ scale: 0.98 }}
      className={cn("group cursor-pointer", className)}
      onClick={handleClick}
    >
      <Card className="relative bg-black/40 backdrop-blur-sm border-white/10 hover:border-violet-500/50 transition-all duration-300 hover:shadow-2xl hover:shadow-violet-500/20">
        {/* Subtle glow effect on hover */}
        <div className="absolute inset-0 bg-gradient-to-br from-violet-600/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 rounded-lg" />
        
        <CardHeader className="relative pb-3">
          <div className="flex items-start justify-between">
            <h3 className="text-lg font-display font-semibold text-white group-hover:text-violet-100 transition-colors">
              {project.facilityDetails.name}
            </h3>
            <Badge className={cn("text-xs font-medium", statusColor)}>
              {project.status}
            </Badge>
          </div>
          
          <div className="flex gap-2 mt-2">
            <Badge variant="outline" className="text-xs text-gray-300 border-gray-600 bg-gray-800/50">
              {project.facilityDetails.county}
            </Badge>
            <Badge variant="outline" className="text-xs text-gray-300 border-gray-600 bg-gray-800/50">
              {project.facilityDetails.facilityType}
            </Badge>
          </div>
        </CardHeader>
        
        <CardContent className="relative pt-0">
          <p className="text-gray-300 text-sm leading-relaxed mb-4 line-clamp-2">
            {project.projectScope.description}
          </p>
          
          <div className="space-y-2">
            <div className="flex justify-between text-sm">
              <span className="text-gray-400">Budget Range:</span>
              <span className="font-mono text-green-400 font-medium">
                {formatCurrency(project.budget.min)} - {formatCurrency(project.budget.max)}
              </span>
            </div>
            
            <div className="flex justify-between text-sm">
              <span className="text-gray-400">Posted:</span>
              <span className="text-gray-300 font-medium">
                {formatDate(project.createdAt)}
              </span>
            </div>
            
            {showOwnerInfo && (
              <div className="flex justify-between text-sm pt-2 border-t border-gray-800">
                <span className="text-gray-400">Owner:</span>
                <span className="text-white font-medium">
                  {project.ownerName}
                </span>
              </div>
            )}
          </div>
          
          {/* Subtle bottom accent line */}
          <div className="absolute bottom-0 left-0 right-0 h-0.5 bg-gradient-to-r from-transparent via-violet-500 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300" />
        </CardContent>
      </Card>
    </motion.div>
  );
});

ProjectCard.displayName = 'ProjectCard';
```

## State Management Architecture

### State Structure
```typescript
// stores/authStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';
import { User, UserProfile } from '@cpace/shared/types';

interface AuthState {
  user: User | null;
  isLoading: boolean;
  error: string | null;
  
  // Actions
  setUser: (user: User | null) => void;
  updateProfile: (profile: Partial<UserProfile>) => Promise<void>;
  logout: () => Promise<void>;
}

export const useAuthStore = create<AuthState>()(
  devtools(
    persist(
      (set, get) => ({
        user: null,
        isLoading: false,
        error: null,
        
        setUser: (user) => set({ user, error: null }),
        
        updateProfile: async (profile) => {
          const { user } = get();
          if (!user) throw new Error('No user logged in');
          
          set({ isLoading: true });
          try {
            // API call to update profile
            const updated = await api.updateUserProfile(user.id, profile);
            set({ user: updated, isLoading: false });
          } catch (error) {
            set({ error: error.message, isLoading: false });
          }
        },
        
        logout: async () => {
          set({ isLoading: true });
          try {
            await auth.signOut();
            set({ user: null, isLoading: false });
          } catch (error) {
            set({ error: error.message, isLoading: false });
          }
        }
      }),
      {
        name: 'auth-storage',
        partialize: (state) => ({ user: state.user }) // Only persist user
      }
    )
  )
);
```

## Frontend Services Layer

### API Client Setup
```typescript
// services/api/client.ts
import axios from 'axios';
import { auth } from '@/services/firebase';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:5001/api/v1';

export const apiClient = axios.create({
  baseURL: API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Request interceptor for auth
apiClient.interceptors.request.use(async (config) => {
  const user = auth.currentUser;
  if (user) {
    const token = await user.getIdToken();
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor for error handling
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      await auth.signOut();
      window.location.href = '/login';
    }
    
    // Extract error message
    const message = error.response?.data?.error?.message || 
                   error.message || 
                   'An unexpected error occurred';
    
    throw new Error(message);
  }
);
```
