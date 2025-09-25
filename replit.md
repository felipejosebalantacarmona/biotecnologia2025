# Biotechnology and Molecular Machines Web Application

## Overview

This is a full-stack web application focused on biotechnology and molecular machines, built with a modern React frontend and Express.js backend. The application serves as an educational platform exploring the science of molecular biology and its revolutionary applications. It features a responsive design with a comprehensive UI component library and PostgreSQL database integration.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for build tooling
- **Routing**: Wouter for lightweight client-side routing
- **UI Library**: Comprehensive component system based on Radix UI primitives with shadcn/ui styling
- **Styling**: Tailwind CSS with CSS variables for theming and PostCSS for processing
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation through Hookform resolvers

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Development**: tsx for TypeScript execution in development
- **Build**: esbuild for production bundling with external package handling
- **API Design**: RESTful API structure with /api prefix routing

### Database Layer
- **Database**: PostgreSQL with Neon Database serverless driver
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Validation**: Drizzle-Zod integration for runtime type validation

### Project Structure
- **Monorepo Layout**: Organized into `/client`, `/server`, and `/shared` directories
- **Shared Code**: Common schemas and types in `/shared` directory
- **Asset Management**: Dedicated `/attached_assets` directory with Vite alias support

### Development Environment
- **Hot Reload**: Vite HMR with development server integration
- **Error Handling**: Runtime error overlay for development debugging
- **Session Management**: connect-pg-simple for PostgreSQL session storage
- **Environment**: Replit-optimized with cartographer and dev banner plugins

### UI/UX Design
- **Design System**: New York style variant of shadcn/ui components
- **Theme**: Neutral base color with CSS custom properties for theming
- **Responsiveness**: Mobile-first responsive design with custom breakpoints
- **Icons**: Lucide React for consistent iconography
- **Components**: Extensive component library including forms, navigation, data display, and feedback elements

### Data Flow
- **Client-Server Communication**: HTTP-based REST API with JSON payloads
- **Authentication**: Cookie-based sessions with PostgreSQL storage
- **Error Handling**: Centralized error handling with custom error responses
- **Type Safety**: End-to-end TypeScript with shared schema definitions

## External Dependencies

### Core Infrastructure
- **Database**: Neon Database (PostgreSQL-compatible serverless)
- **Session Storage**: PostgreSQL via connect-pg-simple

### Development Tools
- **Build System**: Vite with React plugin and TypeScript support
- **Code Quality**: TypeScript compiler for type checking
- **Development Experience**: Replit-specific plugins for enhanced development workflow

### UI and Styling
- **Component Library**: Radix UI primitives for accessible components
- **Icons**: Lucide React icon library
- **Fonts**: Google Fonts integration (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)
- **Animations**: Class Variance Authority for component variants

### Data and State Management
- **HTTP Client**: Native fetch API with custom request wrapper
- **Client State**: TanStack Query for server state caching and synchronization
- **Form Management**: React Hook Form with Zod schema validation
- **Date Handling**: date-fns for date manipulation and formatting

### Utilities
- **Styling**: clsx and tailwind-merge for conditional CSS classes
- **Command Interface**: cmdk for command palette functionality
- **Carousel**: Embla Carousel for image/content carousels
- **Unique IDs**: nanoid for generating unique identifiers