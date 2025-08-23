# External APIs

For each external service integration required by the CPACE-Texas.com platform:

## OpenAI API
- **Purpose:** Power the AI chatbot for CPACE project assessment, user guidance, and intelligent Q&A
- **Documentation:** https://platform.openai.com/docs/api-reference
- **Base URL(s):** https://api.openai.com/v1
- **Authentication:** Bearer token (API key stored in Firebase Functions config)
- **Rate Limits:** 
  - GPT-4: 10,000 TPM (tokens per minute)
  - 500 RPM (requests per minute)
  - Monthly budget cap: $1,000

**Key Endpoints Used:**
- `POST /chat/completions` - Main conversational AI endpoint for chatbot interactions
- `POST /embeddings` - Generate embeddings for semantic search in educational content
- `POST /moderations` - Check user input for inappropriate content

**Integration Notes:** 
- Implement exponential backoff for rate limit handling
- Cache common responses to reduce API calls
- Monitor token usage per conversation to stay within budget
- Use GPT-4-turbo for cost optimization

## Stripe API
- **Purpose:** Handle marketplace payments, subscription billing, and contractor payouts
- **Documentation:** https://stripe.com/docs/api
- **Base URL(s):** https://api.stripe.com/v1
- **Authentication:** Secret key with restricted scopes for security
- **Rate Limits:** 100 requests/second per IP

**Key Endpoints Used:**
- `POST /customers` - Create customer profiles for users
- `POST /payment_intents` - Process lead generation fees
- `POST /subscriptions` - Manage Professional/Enterprise tiers
- `POST /connect/accounts` - Onboard contractors for payouts
- `POST /invoices` - Generate invoices for B2B transactions
- `POST /webhooks` - Handle payment events

**Integration Notes:**
- Use Stripe Connect for marketplace fee splitting
- Implement idempotency keys for payment operations
- Store webhook endpoints in environment config
- PCI compliance handled by Stripe Elements

## SendGrid API
- **Purpose:** Transactional emails for notifications, lead alerts, and marketing campaigns
- **Documentation:** https://docs.sendgrid.com/api-reference
- **Base URL(s):** https://api.sendgrid.com/v3
- **Authentication:** API key with email sending permissions
- **Rate Limits:** 10,000 emails/day on Pro plan

**Key Endpoints Used:**
- `POST /mail/send` - Send transactional emails
- `POST /marketing/contacts` - Manage email lists
- `POST /templates` - Manage email templates
- `GET /stats` - Track email engagement

**Integration Notes:**
- Use dynamic templates for consistent branding
- Implement unsubscribe handling for compliance
- Track email engagement for lead quality metrics
- Separate transactional vs marketing sends
