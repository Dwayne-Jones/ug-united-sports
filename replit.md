# Under God, United Sports

## Overview

Under God, United Sports is a Christian-based youth multi-sports marketing platform that unites athletes under faith-based values. The platform provides registration management, team organization, email marketing, payment processing, and administrative dashboards for managing youth sports programs including NFL Flag Football, basketball, soccer, and training camps.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **Styling**: Tailwind CSS v4 with CSS variables for theming
- **UI Components**: shadcn/ui component library (New York style) with Radix UI primitives
- **State Management**: TanStack React Query for server state
- **Forms**: React Hook Form with Zod validation
- **Animations**: Framer Motion for page transitions and interactions
- **Charts**: Chart.js with react-chartjs-2 for analytics visualizations

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ESM modules
- **API Pattern**: RESTful endpoints under `/api/` prefix
- **Session Management**: express-session for admin authentication
- **Build Tool**: Custom build script using esbuild for server, Vite for client

### Database Layer
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Drizzle Kit for schema migrations (`db:push` command)
- **Tables**: Users, registrations, admins, subscribers, scheduled emails, email analytics, programs, teams, players, events, attendance, stats, documents, site settings

### Payment Processing
- **Provider**: Stripe integration via Replit Stripe connector
- **Features**: Payment intents, webhook processing, product/price management
- **Sync**: stripe-replit-sync package for schema synchronization
- **Client**: Stripe Elements for secure payment forms

### Email System
- **Provider**: Resend API for transactional and marketing emails
- **Features**: Newsletter subscriptions, scheduled emails, email analytics tracking
- **Subscriber Management**: Unsubscribe tokens, program-based segmentation

### Authentication
- **Admin Auth**: Session-based authentication with bcrypt password hashing
- **Session Store**: In-memory with express-session (24-hour cookie expiry)
- **Protected Routes**: Admin middleware guards `/admin/*` endpoints

## External Dependencies

### Third-Party Services
- **Stripe**: Payment processing and subscription management
- **Resend**: Email delivery service (requires RESEND_API_KEY)
- **PostgreSQL**: Primary database (requires DATABASE_URL)

### Replit-Specific Integrations
- **Stripe Connector**: Automatic credential management via Replit connectors
- **Development Tools**: vite-plugin-cartographer, vite-plugin-dev-banner
- **Error Handling**: vite-plugin-runtime-error-modal

### Key NPM Packages
- `drizzle-orm` / `drizzle-kit`: Database ORM and migrations
- `stripe` / `@stripe/react-stripe-js`: Payment integration
- `resend`: Email API client
- `bcrypt`: Password hashing
- `chart.js` / `react-chartjs-2`: Data visualization
- `react-csv`: CSV export functionality
- `framer-motion`: Animations
- `zod`: Schema validation