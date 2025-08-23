# Data Migration & Rollback Strategy

## Database Migration Framework
```typescript
// apps/functions/src/migrations/MigrationManager.ts
interface Migration {
  version: string;
  description: string;
  up(): Promise<void>;
  down(): Promise<void>;
  validate(): Promise<boolean>;
}

class MigrationManager {
  private migrationsCollection = firestore.collection('_migrations');
  
  async runMigration(migration: Migration): Promise<void> {
    const migrationDoc = await this.migrationsCollection.doc(migration.version).get();
    
    if (migrationDoc.exists) {
      logger.info(`Migration ${migration.version} already applied`);
      return;
    }
    
    logger.info(`Starting migration ${migration.version}: ${migration.description}`);
    
    // Create backup before migration
    const backupId = await this.createBackup();
    
    try {
      // Run migration
      await migration.up();
      
      // Validate migration success
      const isValid = await migration.validate();
      if (!isValid) {
        throw new Error('Migration validation failed');
      }
      
      // Record successful migration
      await this.migrationsCollection.doc(migration.version).set({
        version: migration.version,
        description: migration.description,
        appliedAt: Timestamp.now(),
        backupId,
        status: 'completed'
      });
      
      logger.info(`Migration ${migration.version} completed successfully`);
      
    } catch (error) {
      logger.error(`Migration ${migration.version} failed, rolling back`, { error: error.message });
      
      // Attempt rollback
      await this.rollbackMigration(migration, backupId);
      throw error;
    }
  }
  
  private async rollbackMigration(migration: Migration, backupId: string): Promise<void> {
    try {
      // Run down migration
      await migration.down();
      
      // Restore from backup if needed
      await this.restoreFromBackup(backupId);
      
      logger.info(`Migration ${migration.version} rolled back successfully`);
    } catch (rollbackError) {
      logger.critical(`CRITICAL: Migration rollback failed`, { 
        migration: migration.version,
        error: rollbackError.message 
      });
      
      // Alert operations team immediately
      await this.alertOpsTeam('CRITICAL: Migration rollback failed', {
        migration: migration.version,
        backupId,
        error: rollbackError.message
      });
    }
  }
  
  private async createBackup(): Promise<string> {
    const backupId = `backup_${Date.now()}`;
    
    // Export critical collections
    const collections = ['users', 'projects', 'contractors', 'matches'];
    
    for (const collectionName of collections) {
      const snapshot = await firestore.collection(collectionName).get();
      const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      
      await firestore.collection('_backups').doc(backupId).collection(collectionName).doc('data').set({ data });
    }
    
    logger.info(`Backup ${backupId} created successfully`);
    return backupId;
  }
}

// Example migration: Add new field to all projects
class AddProjectStatusMigration implements Migration {
  version = '2024_01_15_001';
  description = 'Add aiAssessmentScore field to all projects';
  
  async up(): Promise<void> {
    const batch = firestore.batch();
    const projects = await firestore.collection('projects').get();
    
    projects.docs.forEach(doc => {
      const ref = firestore.collection('projects').doc(doc.id);
      batch.update(ref, { 
        aiAssessmentScore: null,
        updatedAt: Timestamp.now()
      });
    });
    
    await batch.commit();
    logger.info(`Updated ${projects.size} projects with aiAssessmentScore field`);
  }
  
  async down(): Promise<void> {
    const batch = firestore.batch();
    const projects = await firestore.collection('projects').get();
    
    projects.docs.forEach(doc => {
      const ref = firestore.collection('projects').doc(doc.id);
      batch.update(ref, { 
        aiAssessmentScore: FieldValue.delete(),
        updatedAt: Timestamp.now()
      });
    });
    
    await batch.commit();
    logger.info(`Removed aiAssessmentScore field from ${projects.size} projects`);
  }
  
  async validate(): Promise<boolean> {
    const projects = await firestore.collection('projects').limit(10).get();
    return projects.docs.every(doc => doc.data().hasOwnProperty('aiAssessmentScore'));
  }
}
```

## Disaster Recovery Plan
```yaml
# Disaster Recovery Procedures
Recovery Time Objectives (RTO):
  Critical Services: 15 minutes
  Full System Restore: 2 hours
  Data Recovery: 4 hours

Recovery Point Objectives (RPO):
  User Data: 15 minutes (real-time replication)
  System Configuration: 1 hour
  Analytics Data: 24 hours

Backup Strategy:
  Real-time: Firestore automatic replication
  Daily: Full database export to Cloud Storage
  Weekly: Complete system snapshot
  Monthly: Long-term archive backup

Incident Response Levels:
  P0 - Critical: System down, data loss risk
    Response Time: 15 minutes
    Actions: Immediate escalation, war room
    
  P1 - High: Major feature unavailable
    Response Time: 1 hour
    Actions: Engineering team notification
    
  P2 - Medium: Performance degradation
    Response Time: 4 hours
    Actions: Standard issue tracking

Rollback Procedures:
  Code Deployment: Automated rollback via CI/CD
  Database Changes: Migration rollback scripts
  Configuration: Infrastructure as Code revert
  Feature Flags: Immediate toggle disable
```
