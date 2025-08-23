# Development Workflow

Define the development setup and workflow for the fullstack CPACE-Texas.com application.

## Local Development Setup

### Prerequisites
```bash
# Node.js 18+ (LTS)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Firebase CLI
npm install -g firebase-tools
firebase login

# Git (if not installed)
sudo apt-get install git
```

### Initial Setup
```bash
# Clone repository
git clone https://github.com/tomcat65/cpace.git
cd cpace

# Install all dependencies
npm install

# Copy environment templates
cp .env.example .env
cp apps/web/.env.local.example apps/web/.env.local

# Initialize Firebase project
firebase use --add

# Start Firebase emulators
npm run emulators:start

# Verify setup
npm run test
npm run build
```

### Development Commands
```bash
# Start all services (web + functions + emulators)
npm run dev

# Testing commands
npm run test             # Run all tests once
npm run test:watch       # Run tests in watch mode
npm run test:e2e         # End-to-end tests

# Code quality
npm run lint             # ESLint check
npm run type-check       # TypeScript checking

# Build commands
npm run build            # Build all packages
npm run build:web        # Frontend build only
npm run build:functions  # Functions build only
```

## Environment Configuration

### Required Environment Variables

```bash
# Frontend (.env.local)
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
VITE_ENVIRONMENT=development

# Backend (.env)
OPENAI_API_KEY=sk-...
STRIPE_SECRET_KEY=sk_test_...
SENDGRID_API_KEY=SG....
GOOGLE_MAPS_API_KEY=AIza...

# Shared (both)
NODE_ENV=development
FIREBASE_PROJECT_ID=your-project-id
```
