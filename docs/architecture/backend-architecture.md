# Backend Architecture

Define backend-specific architecture details using Firebase Cloud Functions and serverless patterns.

## Service Architecture

### Serverless Architecture

#### Function Organization
```
functions/
├── src/
│   ├── api/                    # HTTP endpoints
│   │   ├── auth/
│   │   │   ├── register.ts
│   │   │   └── profile.ts
│   │   ├── projects/
│   │   │   ├── create.ts
│   │   │   ├── update.ts
│   │   │   └── list.ts
│   │   ├── matching/
│   │   │   ├── calculate.ts
│   │   │   └── respond.ts
│   │   ├── chat/
│   │   │   └── message.ts
│   │   └── payments/
│   │       ├── subscription.ts
│   │       └── webhook.ts
│   ├── triggers/              # Firestore/Auth triggers
│   │   ├── onUserCreate.ts
│   │   ├── onProjectCreate.ts
│   │   ├── onMatchUpdate.ts
│   │   └── onDocumentUpload.ts
│   ├── scheduled/             # Cron jobs
│   │   ├── expireMatches.ts
│   │   ├── sendDigest.ts
│   │   └── updateMetrics.ts
│   ├── services/              # Business logic
│   │   ├── matching/
│   │   ├── ai/
│   │   ├── email/
│   │   └── payment/
│   ├── repositories/          # Data access layer
│   │   ├── userRepository.ts
│   │   ├── projectRepository.ts
│   │   └── matchRepository.ts
│   ├── utils/                 # Shared utilities
│   │   ├── validation.ts
│   │   ├── errors.ts
│   │   └── logger.ts
│   ├── middleware/            # Express middleware
│   │   ├── auth.ts
│   │   ├── rateLimiter.ts
│   │   └── errorHandler.ts
│   └── index.ts              # Function exports
├── test/                      # Tests
├── package.json
└── tsconfig.json
```

#### Function Template
```typescript
// functions/src/api/projects/create.ts
import * as functions from 'firebase-functions';
import { Request, Response } from 'express';
import { authenticate } from '../../middleware/auth';
import { validateRequest } from '../../middleware/validation';
import { projectService } from '../../services/project/projectService';
import { CreateProjectDTO } from '@cpace/shared/types';
import { logger } from '../../utils/logger';
import { AppError, handleError } from '../../utils/errors';

export const createProject = functions
  .runWith({
    timeoutSeconds: 30,
    memory: '512MB'
  })
  .https.onRequest(async (req: Request, res: Response) => {
    try {
      // Middleware
      const user = await authenticate(req);
      if (user.role !== 'property_owner') {
        throw new AppError('Only property owners can create projects', 403);
      }
      
      // Validation
      const projectData = validateRequest<CreateProjectDTO>(req.body, CreateProjectDTO);
      
      // Business logic
      logger.info('Creating project', { userId: user.uid, data: projectData });
      const project = await projectService.createProject(user.uid, projectData);
      
      // Response
      res.status(201).json({
        success: true,
        data: project
      });
      
    } catch (error) {
      handleError(error, res);
    }
  });
```

## Database Architecture

### Data Access Layer
```typescript
// functions/src/repositories/projectRepository.ts
import { firestore } from '../config/firebase';
import { Project, CreateProjectDTO } from '@cpace/shared/types';
import { Timestamp } from 'firebase-admin/firestore';

export class ProjectRepository {
  private collection = firestore.collection('projects');
  
  async create(ownerId: string, data: CreateProjectDTO): Promise<Project> {
    const docRef = this.collection.doc();
    
    const project: Project = {
      id: docRef.id,
      ownerId,
      ...data,
      status: 'draft',
      createdAt: Timestamp.now(),
      updatedAt: Timestamp.now(),
      activeMatchCount: 0,
      interestedContractorCount: 0
    };
    
    await docRef.set(project);
    return project;
  }
  
  async findById(id: string): Promise<Project | null> {
    const doc = await this.collection.doc(id).get();
    if (!doc.exists) return null;
    return { id: doc.id, ...doc.data() } as Project;
  }
  
  async update(id: string, updates: Partial<Project>): Promise<void> {
    await this.collection.doc(id).update({
      ...updates,
      updatedAt: Timestamp.now()
    });
  }
}

export const projectRepository = new ProjectRepository();
```
