# Tech Stack

This is the DEFINITIVE technology selection for the entire project. All development must use these exact versions.

## Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| Frontend Language | TypeScript | 5.3+ | Type-safe development | Enterprise credibility, catch errors early, better AI code generation |
| Frontend Framework | React | 18.2+ | UI component library | Mature ecosystem, extensive component libraries, PWA support |
| UI Component Library | shadcn/ui | Latest | Modern component system | Premium aesthetics over generic MUI, modern design patterns, customizable |
| State Management | Zustand | 4.5+ | Global state management | Simpler than Redux, TypeScript-first, perfect for single dev |
| Backend Language | TypeScript | 5.3+ | Cloud Functions development | Shared types with frontend, type safety across stack |
| Backend Framework | Express.js | 4.18+ | HTTP framework for Functions | Mature, well-documented, extensive middleware ecosystem |
| API Style | REST | - | API architecture | Simple, well-understood, sufficient for marketplace needs |
| Database | Cloud Firestore | 10.7+ | NoSQL document database | Real-time updates, offline support, built-in security rules |
| Cache | Firestore Memory Cache | Built-in | Client-side caching | Automatic, reduces reads and costs |
| File Storage | Firebase Storage | 10.7+ | Document and image storage | Integrated security, CDN distribution, resumable uploads |
| Authentication | Firebase Auth | 10.7+ | User authentication | Multiple providers, custom claims, integrated with Firestore |
| Frontend Testing | Vitest | 1.2+ | Unit and integration tests | Fast, Jest-compatible, excellent TypeScript support |
| Backend Testing | Jest | 29.7+ | Cloud Functions testing | Mature, extensive mocking capabilities |
| E2E Testing | Playwright | 1.41+ | End-to-end testing | Modern, fast, excellent debugging tools |
| Build Tool | Vite | 5.0+ | Frontend build tool | Lightning fast HMR, excellent DX for single developer |
| Bundler | Rollup (via Vite) | 4.9+ | Module bundling | Tree-shaking, code-splitting, optimal bundle sizes |
| IaC Tool | Terraform | 1.7+ | Infrastructure as Code | Manage Firebase and GCP resources declaratively |
| CI/CD | GitHub Actions | - | Continuous deployment | Free for public repos, excellent ecosystem |
| Monitoring | Firebase Monitoring | - | Performance and crash tracking | Built-in, no additional setup |
| Logging | Cloud Logging | - | Centralized logging | Integrated with Cloud Functions |
| CSS Framework | Tailwind CSS | 3.4+ | Utility-first CSS | Rapid styling, consistent design system, small bundle size |
| Animation Library | Framer Motion | 11.0+ | Premium animation system | High-performance animations, spring physics, gesture handling |
| Background Effects | @paper-design/shaders-react | Latest | Sophisticated background shaders | Premium visual effects, WebGL-based gradients, performance optimized |

## Additional Technology Choices

**Premium UI Enhancement Stack:**
- shadcn/ui for base component system (replaces Material-UI for modern aesthetics)
- @paper-design/shaders-react for sophisticated background implementations
- Framer Motion for premium animations and micro-interactions
- Google Fonts for advanced typography strategies
- SVG libraries: Simple Icons, SVG Repo, Undraw for premium iconography
- Subagent Strategy: shadcn-expert for UI component optimization

**AI/ML Integration:**
- OpenAI API (GPT-4) for chatbot conversations
- LangChain.js for conversation management
- Firebase Extensions for AI cost monitoring

**Payment Processing:**
- Stripe Connect for marketplace payments
- Stripe Billing for subscriptions
- Webhook handling via Cloud Functions

**Email Services:**
- SendGrid for transactional emails
- Firebase Extensions for email triggers
- Handlebars for email templates

**Development Tools:**
- ESLint + Prettier for code quality
- Husky for pre-commit hooks
- TypeDoc for API documentation

## Version Management Strategy
- Pin major versions in package.json
- Automated dependency updates via Dependabot
- Quarterly dependency review cycles
