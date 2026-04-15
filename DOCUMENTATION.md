# SkillSwap Project Documentation

This document provides a comprehensive overview of the SkillSwap (also referred to as SkillFlow) application architecture, including the purpose of each file, backend connections, database configuration, plugins, and API keys.

## Architecture Overview
The application is built using a modern frontend stack:
- **Framework**: React 19 via Vite
- **Routing**: React Router DOM
- **Styling**: Tailwind CSS v4 & PostCSS
- **Icons**: Lucide React
- **Backend Services (BaaS)**: Firebase (Authentication & Realtime Database)
- **Language**: TypeScript

## Directory & File Structure

### Configuration Files
- **`package.json` & `package-lock.json`**: Define project dependencies, scripts (dev, build, lint), and package versions.
- **`vite.config.ts`**: Configuration for Vite, defining React plugins and build settings.
- **`eslint.config.js`**: Rules for ESLint to maintain code quality and consistency.
- **`tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`**: TypeScript compiler options, splitting configurations between Node and DOM environments.
- **`.env.local`**: Stores local environment variables (like API keys) safely without committing them to version control.

### Core Application Files (Inside `src/`)
- **`main.tsx`**: Entry point of the React app. Mounts the application to the DOM and wraps it in `StrictMode`.
- **`App.tsx`**: The root component. Configures `react-router-dom` to manage navigation between pages and wraps the application using context providers (e.g., `AuthProvider`).
- **`index.css` & `App.css`**: Define global stylesheets, including Tailwind CSS imports and base custom styles.
- **`firebase.ts`**: Initializes the Firebase SDK using environment variables. Exports initialized instances of `auth` (Authentication) and `db` (Realtime Database).
- **`seedData.ts`**: Contains dummy/mock data used to initially seed the application for testing and development.

### Contexts (`src/contexts/`)
- **`AuthContext.tsx`**: A React Context provider that manages the user's authentication state globally. It listens to Firebase auth state changes and exposes current user details to the rest of the app.

### Components (`src/components/`)
- **`Layout.tsx`**: A higher-order layout component that wraps the main content. Usually contains the navigation bar, sidebar, and a common structural frame.
- **`ProtectedRoute.tsx`**: A wrapper component to guard routes meant only for authenticated users. It redirects unauthenticated users to the login screen.
- **`CreateCourseModal.tsx`**: A modal UI component handling the form and logic required for users to create and publish a new course.

### Pages (`src/pages/`)
- **`Login.tsx`**: Handles user authentication (Sign up / Sign in) using Firebase Auth.
- **`Dashboard.tsx`**: The main landing page for an authenticated user, showing enrolled courses and personal statistics.
- **`Explore.tsx`**: A browse page where users can discover available courses posted by others.
- **`CourseDetails.tsx`**: Displays detailed information, syllabus, and enrollment options for a single specific course.

### Types (`src/types/`)
- **`index.ts`**: Holds globally used TypeScript interfaces and type definitions (e.g., `User`, `Course`) ensuring type safety across the application.

## Backend Connections & Database
The project operates functionally as a serverless application, using **Firebase** as the Backend-as-a-Service (BaaS).

1. **Firebase Authentication**: Used for managing user identities. It handles session tokens, login via email/password or OAuth, and integrates with the `AuthContext` to secure the frontend routes.
2. **Firebase Realtime Database**: A NoSQL cloud-hosted database. Data is stored as JSON and synchronized in real-time to every connected client. It holds data related to users, available courses, and enrollments.

## API Keys & Environment Variables
To keep the application secure, API keys are injected at build/runtime via `.env.local` (which is excluded via gitignore).

Keys required for the project:
- **`VITE_FIREBASE_API_KEY`**: The main API key to communicate with backend Firebase services securely.
- **`VITE_FIREBASE_APP_ID`**: Identifier for this specific client application within the Firebase project.
- **`VITE_FIREBASE_DATABASE_URL`**: The endpoint for the region-specific Firebase Realtime database instance (`https://skillflow-frontend-default-rtdb.asia-southeast1.firebasedatabase.app`).
- **Other mocked fallback configs**: Found in `firebase.ts` (like `authDomain`, `projectId`, `storageBucket`, etc.), currently hardcoded or using fallback values to bypass initialization crashes if env variables are missing.

---
*Created by Antigravity*
