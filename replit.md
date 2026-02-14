# 47DaPunjab - Heritage Roots Tracing App

## Overview
A heritage tracing web application designed to help families reconnect with their roots in Punjab/Pakistan. The platform serves as a digital archive for individuals and families who migrated during the 1947 partition, offering profile directories, heritage tours, and inquiry systems.

## System Architecture

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Routing**: Wouter
- **State Management**: TanStack React Query
- **Styling**: Tailwind CSS v3 with shadcn/ui components
- **Authentication**: Firebase Auth (email/password + Google sign-in)
- **Hosting**: Vercel (custom domain: www.47dapunjab.com)

### Backend (Vercel Serverless)
- **Runtime**: Vercel Serverless Functions (Node.js)
- **Language**: TypeScript
- **API**: RESTful endpoints under `/api/`
- **Database**: Firebase Firestore (via Firebase Admin SDK)
- **Auth**: Firebase Auth token verification (server-side)
- **File Storage**: Firebase Storage
- **Email**: Gmail SMTP (nodemailer)
- **Translation**: Google Gemini API

### Key Configuration
- Fully serverless architecture on Vercel
- No Replit backend dependency for production
- Replit dev server still available for local development (port 5000)

## Project Structure
```
api/              - Vercel Serverless Functions (production backend)
  _lib/           - Shared utilities (not exposed as routes)
    firebaseAdmin.ts  - Firebase Admin SDK initialization
    auth.ts           - Auth middleware (token verification)
    storage.ts        - Firestore storage layer
    email.ts          - Gmail email service
  auth/
    me.ts             - GET /api/auth/me
    send-verification.ts - POST /api/auth/send-verification
  profiles/
    index.ts          - GET/POST /api/profiles
    [id]/
      index.ts        - GET/PUT/DELETE /api/profiles/:id
      comments.ts     - GET/POST /api/profiles/:id/comments
  comments/
    [id].ts           - PUT/DELETE /api/comments/:id
  products/
    index.ts          - GET /api/products
    [id].ts           - GET /api/products/:id
  orders/
    index.ts          - POST /api/orders
    [id].ts           - GET /api/orders/:id
  admin/
    users/
      index.ts        - GET /api/admin/users
      [userId]/role.ts - POST /api/admin/users/:userId/role
    products/
      index.ts        - GET/POST /api/admin/products
      [id].ts         - PUT/DELETE /api/admin/products/:id
    orders/
      index.ts        - GET /api/admin/orders
      [id]/status.ts  - PUT /api/admin/orders/:id/status
    subscription-requests/
      index.ts        - GET /api/admin/subscription-requests
      [id].ts         - PUT /api/admin/subscription-requests/:id
  inquiries.ts        - POST /api/inquiries
  tours.ts            - POST /api/tours
  my-profiles.ts      - GET /api/my-profiles
  my-orders.ts        - GET /api/my-orders
  subscription-requests.ts - POST /api/subscription-requests
  translate.ts        - POST /api/translate
  tsconfig.json       - TypeScript config for serverless functions
client/             - React frontend
  src/
    components/     - UI components (shadcn/ui + custom)
    pages/          - Route pages
    hooks/          - Custom React hooks
    lib/            - Utilities, Firebase config
    contexts/       - React contexts
server/             - Express backend (Replit dev only, legacy)
shared/             - Shared types and schemas
  schema.ts         - Type definitions
  routes.ts         - API route contracts
```

## Environment Variables Required (Vercel)
- `VITE_FIREBASE_API_KEY` - Firebase frontend API key
- `VITE_FIREBASE_AUTH_DOMAIN` - Firebase auth domain
- `VITE_FIREBASE_PROJECT_ID` - Firebase project ID
- `VITE_FIREBASE_STORAGE_BUCKET` - Firebase storage bucket
- `VITE_FIREBASE_MESSAGING_SENDER_ID` - Firebase messaging sender ID
- `VITE_FIREBASE_APP_ID` - Firebase app ID
- `FIREBASE_SERVICE_ACCOUNT_KEY` - Firebase Admin credentials (JSON string)
- `FIREBASE_PROJECT_ID` - Firebase project ID (for Admin SDK)
- `FIREBASE_STORAGE_BUCKET` - Firebase storage bucket name
- `ADMIN_EMAIL` - Admin email (47dapunjab@gmail.com)
- `GMAIL_USER` - Gmail address for sending verification emails
- `GMAIL_APP_PASSWORD` - Gmail app password
- `GEMINI_API_KEY` or `AI_INTEGRATIONS_GEMINI_API_KEY` - Google Gemini API key for translation

## Vercel Deployment
- `vercel.json` configured for serverless functions + SPA
- Build command: `npx vite build`
- Output directory: `dist/public`
- API routes: `/api/*` handled by Vercel serverless functions
- SPA rewrite: all non-API routes redirect to `index.html`
- No proxy to Replit backend (fully self-contained)

## Scripts
- `npm run dev` - Start development server (Replit)
- `npm run build` - Build for production (Replit)
- `npm run build:vercel` - Build frontend for Vercel
- `npm start` - Run production build (Replit)

## Recent Changes
- 2026-02-13: Migrated backend from Replit Express to Vercel Serverless Functions
- Switched data storage from PostgreSQL/Drizzle to Firebase Firestore
- Created complete API route structure under `/api/` directory
- Removed Replit backend proxy from vercel.json
- Added translate endpoint using direct Gemini API calls (no SDK dependency)
