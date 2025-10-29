# Andromeda Team Website

## Overview

This is a bilingual (English/Arabic) website for the Iraqi Andromeda Team, an astronomy education and research organization. The application showcases team achievements, certificates, competitions, and provides educational content about astronomy. It features a dark astronomical theme with immersive 3D graphics, interactive elements, and full RTL (right-to-left) language support.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript, built using Vite for fast development and optimized production builds.

**Routing**: wouter - A lightweight client-side routing library for single-page application navigation.

**UI Component Library**: shadcn/ui (Radix UI primitives) - Provides accessible, customizable components following the "New York" style variant. Components are locally defined and styled with Tailwind CSS.

**Styling Approach**: 
- Tailwind CSS with custom design tokens defined in CSS variables
- Dark mode only (enforced throughout the application)
- Custom color palette for astronomical theme (cosmic blue, nebula purple, star white)
- Typography uses Inter (UI/body/Arabic) and Orbitron (display/3D text)
- Material Design foundation with scientific aesthetics

**3D Graphics**: Three.js for rendering the 3D "ANDROMEDA" landing page with starfield background.

**State Management**: 
- React Query (@tanstack/react-query) for server state management, data fetching, and caching
- React Context API for global state (LanguageContext for bilingual support)
- Local component state with useState/useEffect

**Key Architectural Decisions**:
1. **Welcome Flow**: First-time visitors see WelcomePage → LandingPage3D → Main Site. Returning visitors skip directly to main content (tracked via localStorage).
2. **Bilingual Support**: All content has English and Arabic versions. Language preference stored in localStorage, with RTL layout switching handled by LanguageContext.
3. **Responsive Design**: Mobile-first approach with collapsible sidebar navigation for smaller screens.

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript.

**API Design**: RESTful API with conventional HTTP methods (GET, POST) and JSON payloads.

**Data Storage Strategy**: 
- Abstracted through IStorage interface for future flexibility
- Current implementation: MemStorage (in-memory storage) for development
- Designed to be swappable with database-backed storage (schema defined with Drizzle ORM)
- **Note**: Application is configured for PostgreSQL via Drizzle but currently uses in-memory storage

**Authentication**: 
- Simple owner-only authentication for admin actions (uploading founder image)
- Credentials: Hardcoded email/bcrypt-hashed password for single owner
- No session management or user system required

**Logging**: Custom request/response logging middleware for API endpoints with duration tracking and truncated JSON responses.

**Development Environment**: Vite middleware integration for HMR (Hot Module Replacement) in development mode. Production serves static build from dist/public.

### Data Models

**Comments**: User-submitted comments with name, content, and timestamp.

**Articles**: Bilingual articles with publish dates and optional links to previous articles (for sequential reading).

**Daily Quotes**: Astronomy-themed quotes tied to day-of-year, displayed on the landing page.

**Founder Image**: Single uploadable image for the founder's biography page (base64-encoded).

**Team Data**: Static TypeScript objects defining team members, competitions (IAAC, ISAC camps, NASA hackathons), and certificates.

### Key Features

1. **Dynamic Content Sections**:
   - Home page with comments system
   - Team founders page with vision and structure
   - Team certificates page showcasing international competition results
   - Founder biography with uploadable photo
   - Event applications placeholder
   - Contact page with social media links
   - Magazine placeholder (coming soon)

2. **3D Landing Experience**: Interactive Three.js scene with animated starfield and 3D "ANDROMEDA" text.

3. **Educational Content**: Welcome page teaches visitors about Andromeda (mythology, astronomy, ancient origins) before site entry.

4. **Daily Quotes**: Rotating astronomy quotes displayed on the 3D landing page.

## External Dependencies

### Core Technologies
- **Node.js/Express**: Backend server runtime and framework
- **React**: Frontend UI library
- **TypeScript**: Type-safe development across full stack
- **Vite**: Build tool and development server

### UI & Styling
- **Tailwind CSS**: Utility-first CSS framework
- **Radix UI**: Headless accessible component primitives (@radix-ui/react-*)
- **shadcn/ui**: Pre-built component patterns using Radix UI
- **Lucide React**: Icon library
- **Three.js**: 3D graphics rendering

### Data Management
- **@tanstack/react-query**: Server state management and caching
- **Drizzle ORM**: Database schema definition and migrations (configured for PostgreSQL via @neondatabase/serverless)
- **Zod**: Schema validation for API inputs

### Authentication & Security
- **bcryptjs**: Password hashing for owner authentication

### Forms & Validation
- **React Hook Form**: Form state management
- **@hookform/resolvers**: Integration between React Hook Form and Zod

### Routing
- **wouter**: Lightweight client-side routing

### Development Tools
- **tsx**: TypeScript execution for development server
- **esbuild**: Production server bundling
- **@replit/vite-plugin-***: Replit-specific development enhancements (error overlay, cartographer, dev banner)

### Database
- **PostgreSQL** (via Neon serverless): Configured but not currently connected - application uses in-memory storage as fallback

### Fonts
- **Google Fonts**: Inter (UI/Arabic support) and Orbitron (display/3D text) loaded via CDN in index.html

### Social Media Integration
- Static links to Instagram and Facebook (defined in teamData.ts)
- Email contact (mailto: links)