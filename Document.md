# EasySeeking Documentation

## Project Overview
EasySeeking is an AI-powered resume builder platform that helps users create, optimize, and manage professional resumes. The platform leverages Gemini 1.5 Flash for AI-based content generation and optimization.

## Tech Stack
- **Frontend**: React (Vite), TailwindCSS, Clerk (Authentication)
- **Backend**: Strapi (Headless CMS), PostgreSQL
- **AI**: Gemini 1.5 Flash
- **Authentication**: Clerk

## Project Structure

### Frontend (`/frontend`)

#### Core Directories
- **`/src/components`**: Reusable UI components
  - `ResumeBuilder.tsx`: Main component for resume creation
  - `ResumePreview.tsx`: Component for previewing resumes
  - `ResumeSection.tsx`: Component for managing resume sections
  - `TemplateSelector.tsx`: Component for selecting resume templates

- **`/src/Pages`**: Page components
  - `Home.tsx`: Landing page
  - `ResumeBuilder.tsx`: Main resume creation page
  - `Templates.tsx`: Template selection page
  - `Profile.tsx`: User profile management

- **`/src/context`**: React Context Providers
  - `ResumeContextInfo.tsx`: Manages resume state and data flow
  - `AuthContext.tsx`: Handles authentication state

- **`/src/lib`**: Utility functions and helpers
  - `api.ts`: API client configuration
  - `utils.ts`: Common utility functions

- **`/src/auth`**: Authentication integration
  - `ClerkProvider.tsx`: Clerk authentication provider
  - `ProtectedRoute.tsx`: Route protection component

- **`/src/my-resume`**: Resume-specific components
  - `ResumeForm.tsx`: Form for resume data input
  - `ResumePreview.tsx`: Preview component
  - `SectionEditor.tsx`: Section editing interface

- **`/src/service`**: API service layer
  - `ResumeService.ts`: Resume-related API calls
  - `AIService.ts`: AI generation service
  - `UserService.ts`: User-related API calls

### Backend (`/strapi-backend`)

#### Core Directories
- **`/src/api`**: Custom API endpoints
  - `user-resume/`: Resume management endpoints
  - `ai/`: AI generation endpoints

- **`/src/components`**: Shared Strapi components
  - `resume/`: Resume-related components
  - `user/`: User-related components

- **`/src/extensions`**: Strapi plugins and extensions
  - `ai-service/`: AI integration service
  - `resume-generator/`: Resume generation logic

- **`/config`**: Environment configuration
  - `database.js`: Database configuration
  - `server.js`: Server configuration

## Data Flow

### Frontend to Backend
1. User interacts with `ResumeBuilder` component
2. Data is managed by `ResumeContextInfo`
3. API calls are made through service layer (`ResumeService`, `AIService`)
4. Requests are sent to Strapi backend endpoints

### Backend Processing
1. Strapi controllers receive requests
2. Services process the data
3. AI service (Gemini) is called for content generation
4. Data is stored in PostgreSQL database
5. Response is sent back to frontend

### Database Schema
- **User**: Stores user information and authentication details
- **Resume**: Main resume entity with metadata
- **Section**: Individual sections of a resume
- **Template**: Predefined resume templates

## Authentication Flow
1. User authentication is handled by Clerk
2. `ClerkProvider` manages auth state
3. `ProtectedRoute` components ensure authenticated access
4. JWT tokens are used for API authentication

## AI Integration
1. User triggers AI generation from frontend
2. Request is sent to Strapi backend
3. Gemini 1.5 Flash processes the request
4. Generated content is returned and integrated into resume

## State Management
- React Context (`ResumeContextInfo`) manages resume state
- Local state for component-specific data
- Clerk manages authentication state
- Strapi manages backend state and data persistence

## API Endpoints
- `/api/resumes`: Resume CRUD operations
- `/api/ai/generate`: AI content generation
- `/api/templates`: Template management
- `/api/users`: User profile management

## Content Types (Strapi)
- **Resume**: Title, sections, template, user reference
- **Section**: Type, content, order
- **Template**: Name, structure, styles
- **User**: Profile information, preferences

## Cross-References
- `ResumeBuilder` → `ResumeContextInfo` → `ResumeService` → `/api/resumes`
- `AIService` → `/api/ai/generate` → `GeminiService`
- `ClerkProvider` → `ProtectedRoute` → API authentication
- `TemplateSelector` → `ResumeBuilder` → `ResumePreview` 