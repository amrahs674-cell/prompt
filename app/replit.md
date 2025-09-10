# Overview

This is a full-stack prompt expansion tool built with React, Express, and TypeScript. The application helps users transform simple prompts into detailed, professional instructions by leveraging OpenAI's GPT-5 model. Users can input basic prompts, select an intent category (marketing, code, creative, technical, analysis, or education), and receive expanded prompts that can then be executed to generate AI-powered content.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React with TypeScript**: Modern React application using functional components and hooks
- **Vite**: Build tool and development server for fast compilation and hot module replacement
- **Wouter**: Lightweight client-side routing library for navigation
- **TanStack Query**: Server state management for API calls and caching
- **Shadcn/ui Components**: Pre-built, accessible UI components built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens and theme variables
- **React Hook Form**: Form state management with Zod schema validation

## Backend Architecture  
- **Express.js**: REST API server with TypeScript
- **Modular Route Structure**: Clean separation of concerns with dedicated route handlers
- **Middleware Pipeline**: Request logging, JSON parsing, and error handling
- **Memory Storage**: In-memory data storage using Map for development (ready for database integration)
- **OpenAI Integration**: Direct API integration with GPT-5 for prompt expansion and execution

## Data Storage Solutions
- **Development Storage**: In-memory storage using Map data structure for rapid prototyping
- **Database Ready**: Drizzle ORM configured for PostgreSQL with schema definitions and migrations
- **Neon Database**: Cloud PostgreSQL provider integration configured
- **Schema Design**: Well-defined prompt entity with fields for original text, intent, expanded content, and AI output

## Authentication and Authorization
- **Session-Based**: Express session configuration with PostgreSQL session store
- **Development Ready**: Authentication infrastructure in place but not actively enforced
- **Secure Defaults**: CORS and security middleware configured for production deployment

## External Service Integrations
- **OpenAI API**: Primary AI service using GPT-5 model for prompt processing
- **Intent-Based Processing**: Specialized prompt templates for different use cases (marketing, technical, creative, etc.)
- **Error Handling**: Comprehensive error management for API failures and validation issues
- **Rate Limiting Ready**: Architecture supports rate limiting and API key management

The application follows a clean architecture pattern with clear separation between presentation, business logic, and data layers. The frontend uses modern React patterns with excellent TypeScript support, while the backend provides a robust API foundation that can easily scale from development to production.