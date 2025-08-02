# Web 2.0 Dustbin - Smart Monitoring System

## Overview

Web 2.0 Dustbin is a real-time smart waste management system that monitors dustbin fill levels using ultrasonic sensors, GPS tracking with NEO-6 modules, battery status, and generates alerts for collection optimization. The application provides a comprehensive dashboard for waste management operators to track dustbin status across multiple locations, view analytics, and manage collection routes efficiently. The system is designed to integrate with ESP32 microcontrollers for real-world sensor data collection.

**Project Created by:** Kishan

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management with automatic caching, background updates, and optimistic updates
- **UI Framework**: Shadcn/ui components built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for theming support (light/dark mode ready)
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for modern JavaScript features
- **API Design**: RESTful API with structured JSON responses
- **Data Storage**: In-memory storage with interface abstraction for easy database migration
- **Session Management**: Express sessions with PostgreSQL session store (connect-pg-simple)
- **Development**: Hot module replacement and error overlay for enhanced developer experience

### Data Layer
- **ORM**: Drizzle ORM configured for PostgreSQL with type-safe database operations
- **Schema**: Shared TypeScript schema definitions between client and server
- **Validation**: Zod for runtime type validation and schema inference
- **Database**: PostgreSQL (configured but using in-memory storage for development)
- **Migrations**: Drizzle Kit for database schema migrations

### Core Data Models
- **Dustbins**: Location tracking with GPS coordinates, fill levels (0-100%), status (empty/half/full), battery monitoring, and unique identification codes
- **Alerts**: Multi-level alert system (critical/warning/info) with resolution tracking (pending/dispatched/completed) and automatic dustbin association

### API Structure
- **GET /api/dustbins** - Retrieve all dustbins with current status
- **GET /api/dustbins/:id** - Get individual dustbin details
- **POST /api/dustbins** - Create new dustbin with validation
- **PATCH /api/dustbins/:id** - Update dustbin status and properties
- **GET /api/alerts** - Fetch all alerts with filtering capabilities
- **POST /api/alerts** - Create new alerts for dustbin events
- **GET /api/stats** - Dashboard statistics and analytics

### Real-time Features
- **Auto-refresh**: 10-second polling intervals for live data updates
- **Status Monitoring**: Real-time fill level and battery status tracking
- **Alert Generation**: Automatic alert creation based on thresholds and conditions

## External Dependencies

### Core Framework Dependencies
- **@tanstack/react-query**: Server state management with caching and synchronization
- **wouter**: Lightweight routing library for single-page application navigation
- **drizzle-orm**: Type-safe ORM for database operations
- **@neondatabase/serverless**: Serverless PostgreSQL driver for production deployments

### UI and Design System
- **@radix-ui/**: Complete suite of accessible UI primitives (dialog, dropdown, tooltip, etc.)
- **tailwindcss**: Utility-first CSS framework with custom configuration
- **class-variance-authority**: Type-safe variant-based component styling
- **lucide-react**: Modern icon library with tree-shaking support

### Development and Build Tools
- **vite**: Fast build tool with HMR and optimized production builds
- **typescript**: Static type checking and enhanced developer experience
- **@replit/vite-plugin-runtime-error-modal**: Development error handling
- **@replit/vite-plugin-cartographer**: Replit-specific development enhancements

### Validation and Forms
- **zod**: Runtime type validation and schema definition
- **react-hook-form**: Performant form handling with minimal re-renders
- **@hookform/resolvers**: Zod integration for form validation

### Utility Libraries
- **date-fns**: Comprehensive date manipulation and formatting
- **clsx**: Conditional className utility for dynamic styling
- **nanoid**: Secure unique ID generation for development purposes