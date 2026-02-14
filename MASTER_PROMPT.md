# MASTER PROMPT: 47DaPunjab - Punjab Heritage & Genealogy Platform

## How to Use This Prompt

Copy the entire "Master Prompt" section below and paste it into any advanced AI assistant (Claude, GPT-4, Gemini, etc.) as a single prompt. The AI should be able to recreate the full application from scratch without follow-up questions. If deploying on Replit, use the Replit integrations for auth, object storage, email (Resend), and Gemini AI rather than configuring these manually.

---

## MASTER PROMPT

Build a full-stack heritage/genealogy web application called **47DaPunjab** that helps families displaced during the 1947 India-Pakistan partition reconnect with their ancestral roots. The platform allows users to submit family migration profiles, browse a directory of documented stories, book heritage tours, purchase heritage products through an e-commerce shop, and communicate via AI-powered translation.

---

### 1. PROJECT PURPOSE & CORE IDEA

47DaPunjab is a digital heritage platform for the Punjabi diaspora. It serves three primary functions:

1. **Profile Directory**: A searchable archive of families who migrated during the 1947 partition. Each profile documents a person's name, ancestral village, district, year of departure, current location, personal story, and photo.
2. **Heritage Tours**: Information pages about guided tours to ancestral villages, historical Lahore sites, and modern Pakistani cities.
3. **Heritage Shop**: An e-commerce section where the admin can list heritage products (books, artifacts, crafts) and registered users can place orders.

Secondary features include:
- Multi-language support (English, Punjabi/Gurmukhi, Urdu, Hindi) with client-side translations and server-side AI translation
- Role-based access control (admin, contributor, member)
- Subscription requests for users wanting contributor or seller access
- Profile comments for community discussion
- Contact/inquiry forms
- Email verification and password reset flows

---

### 2. TECH STACK

**Frontend:**
- React 18 (no explicit React imports needed; Vite handles JSX transform)
- Vite 7 as build tool and dev server
- TypeScript 5.6
- Tailwind CSS 3 with tailwindcss-animate and @tailwindcss/typography plugins
- Shadcn/UI component library (Radix UI primitives)
- wouter for client-side routing
- @tanstack/react-query v5 for data fetching and cache management
- react-hook-form with @hookform/resolvers/zod for form handling
- framer-motion for animations
- lucide-react for icons, react-icons/si for brand logos
- Uppy v5 with @uppy/aws-s3 for file uploads via presigned URLs
- date-fns for date formatting

**Backend:**
- Node.js 20 with Express 4
- TypeScript compiled via tsx (development) and esbuild (production)
- Drizzle ORM with drizzle-zod for schema validation
- PostgreSQL (Neon-backed on Replit)
- express-session with connect-pg-simple for session storage
- Passport.js with OpenID Connect strategy (Replit OIDC provider)
- bcryptjs for password hashing (local email/password auth)
- Resend SDK for transactional emails (verification, password reset)
- Google Generative AI (Gemini 2.5 Flash) for text translation
- Google Cloud Storage client for Replit Object Storage
- nodemailer as fallback email transport (Gmail SMTP)
- openid-client v6 for OIDC authentication

**Shared:**
- Zod for runtime validation across frontend and backend
- Drizzle schemas shared between frontend types and backend ORM
- Shared API contract definitions in shared/routes.ts

**Build & Deploy:**
- Development: `tsx server/index.ts` (hot-reloading via Vite middleware)
- Production build: Custom script using esbuild (server) + Vite (client), outputs to `dist/`
- Production run: `node dist/index.cjs`
- Deployment target: Autoscale (Replit)

---

### 3. FOLDER STRUCTURE

```
/
├── client/
│   ├── index.html                    # SPA entry with comprehensive SEO meta tags
│   ├── public/
│   │   ├── favicon.png
│   │   ├── og-cover.png              # Open Graph image (1200x630)
│   │   ├── manifest.json             # PWA manifest
│   │   ├── robots.txt
│   │   └── sitemap.xml               # Static sitemap
│   └── src/
│       ├── main.tsx                  # React entry point
│       ├── App.tsx                   # Root component with routes
│       ├── index.css                 # Global styles, CSS variables, Tailwind
│       ├── components/
│       │   ├── Navigation.tsx        # Sticky top navbar with mobile hamburger
│       │   ├── Footer.tsx            # 3-column footer
│       │   ├── ProfileCard.tsx       # Reusable profile card component
│       │   ├── OrderDialog.tsx       # Order placement dialog for shop
│       │   ├── LanguageSelector.tsx  # Language dropdown (4 languages)
│       │   ├── ObjectUploader.tsx    # Uppy-based file upload component
│       │   └── ui/                   # ~40+ Shadcn UI components
│       ├── contexts/
│       │   └── LanguageContext.tsx    # Language provider with localStorage
│       ├── hooks/
│       │   ├── use-auth.ts           # Auth state hook (queries /api/auth/user + /api/auth/me)
│       │   ├── use-profiles.ts       # Profile CRUD hooks
│       │   ├── use-inquiries.ts      # Inquiry submission hook
│       │   ├── use-tour-inquiries.ts # Tour inquiry submission hook
│       │   ├── use-seo.ts            # Dynamic SEO meta tag updater
│       │   ├── use-upload.ts         # Presigned URL upload hook
│       │   ├── use-supabase-upload.ts # Legacy-named upload hook (actually uses Replit Object Storage)
│       │   ├── use-signed-url.ts     # URL resolver for object storage paths
│       │   ├── use-toast.ts          # Toast notification hook
│       │   └── use-mobile.tsx        # Mobile breakpoint detection
│       ├── lib/
│       │   ├── queryClient.ts        # TanStack Query client with global fetcher
│       │   ├── translations.ts       # ~2100-line translation dictionary (en/pa/ur/hi)
│       │   ├── utils.ts              # cn() utility for class merging
│       │   ├── auth-utils.ts         # Auth helper utilities
│       │   └── supabase.ts           # Legacy Supabase client (unused, kept for reference)
│       └── pages/
│           ├── Home.tsx              # Landing page with hero, search, featured profiles
│           ├── Directory.tsx         # Searchable/filterable profile directory
│           ├── ProfileDetail.tsx     # Individual profile page with comments
│           ├── SubmitProfile.tsx     # Profile submission form (requires permission)
│           ├── MyProfiles.tsx        # User's own profiles management
│           ├── HeritageTours.tsx     # Heritage tours overview page
│           ├── PunjabVillages.tsx    # Punjab villages tour sub-page
│           ├── LahoreHistory.tsx     # Historical Lahore tour sub-page
│           ├── ModernCities.tsx      # Modern cities tour sub-page
│           ├── Shop.tsx              # Product catalog grid
│           ├── ProductDetail.tsx     # Single product page with order dialog
│           ├── Contact.tsx           # Contact/inquiry form
│           ├── Login.tsx             # Email/password login + Replit OIDC login
│           ├── Signup.tsx            # Email/password registration
│           ├── VerifyEmail.tsx       # Email verification page
│           ├── ForgotPassword.tsx    # Password reset request page
│           ├── ResetPassword.tsx     # Password reset execution page
│           ├── SubscriptionRequest.tsx # Contributor/seller subscription form
│           ├── AdminProducts.tsx     # Admin: product CRUD
│           ├── AdminOrders.tsx       # Admin: order management
│           ├── AdminUsers.tsx        # Admin: user role management
│           └── not-found.tsx         # 404 page
├── server/
│   ├── index.ts                     # Express app setup, middleware, server start
│   ├── routes.ts                    # All API route handlers (~970 lines)
│   ├── db.ts                        # PostgreSQL pool + Drizzle instance
│   ├── storage.ts                   # IStorage interface definition
│   ├── storage.database.ts          # DatabaseStorage class (Drizzle implementation)
│   ├── static.ts                    # Production static file serving
│   ├── vite.ts                      # Development Vite middleware (DO NOT MODIFY)
│   ├── services/
│   │   ├── email.ts                 # Multi-provider email service (Resend > Gmail fallback)
│   │   └── auth.ts                  # Auth service utilities
│   ├── middleware/
│   │   ├── jwtAuth.ts               # JWT auth middleware (legacy)
│   │   └── supabaseAuth.ts          # Supabase auth middleware (legacy)
│   ├── lib/
│   │   ├── jwt.ts                   # JWT utilities (legacy)
│   │   └── supabase.ts              # Supabase client (legacy)
│   └── replit_integrations/
│       ├── auth/
│       │   ├── index.ts             # Auth exports
│       │   ├── replitAuth.ts        # Replit OIDC setup, session config, passport strategy
│       │   ├── routes.ts            # /api/auth/user endpoint
│       │   └── storage.ts           # User upsert operations for auth
│       ├── object_storage/
│       │   ├── index.ts             # Object storage exports
│       │   ├── objectStorage.ts     # ObjectStorageService class (presigned URLs, download)
│       │   ├── objectAcl.ts         # ACL policy management for objects
│       │   └── routes.ts            # /api/uploads/request-url and /objects/* endpoints
│       ├── translate/
│       │   └── index.ts             # /api/translate endpoint using Gemini AI
│       ├── chat/
│       │   ├── index.ts             # Chat exports
│       │   ├── routes.ts            # AI chat conversation routes (Gemini SSE streaming)
│       │   └── storage.ts           # Chat conversation/message storage
│       ├── image/
│       │   ├── index.ts
│       │   ├── routes.ts
│       │   └── client.ts
│       └── batch/
│           ├── index.ts
│           └── utils.ts
├── shared/
│   ├── schema.ts                    # All Drizzle table definitions + Zod schemas + types
│   ├── routes.ts                    # API contract definitions with Zod validation
│   └── models/
│       ├── auth.ts                  # Users, sessions, email tokens, password tokens tables
│       └── chat.ts                  # Conversations and messages tables
├── script/
│   └── build.ts                     # Production build script (esbuild + Vite)
├── attached_assets/                 # User-uploaded assets (hero images, etc.)
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
├── drizzle.config.ts
├── vite.config.ts                   # DO NOT MODIFY
└── replit.md                        # Project documentation
```

---

### 4. DATABASE SCHEMA

PostgreSQL with Drizzle ORM. All tables use `serial` integer primary keys except `users`, `email_verification_tokens`, and `password_reset_tokens` which use `varchar` with `gen_random_uuid()`.

#### Table: `users`
- `id` varchar PK (UUID default)
- `email` varchar UNIQUE
- `username` varchar UNIQUE
- `password_hash` varchar (nullable, for email/password auth)
- `first_name` varchar
- `last_name` varchar
- `profile_image_url` varchar
- `email_verified` boolean (default false)
- `google_id` varchar UNIQUE (for future Google OAuth)
- `created_at` timestamp
- `updated_at` timestamp

#### Table: `sessions`
- `sid` varchar PK
- `sess` jsonb
- `expire` timestamp (indexed)

#### Table: `email_verification_tokens`
- `id` varchar PK (UUID)
- `user_id` varchar NOT NULL
- `token` varchar UNIQUE NOT NULL
- `expires_at` timestamp NOT NULL
- `created_at` timestamp

#### Table: `password_reset_tokens`
- `id` varchar PK (UUID)
- `user_id` varchar NOT NULL
- `token` varchar UNIQUE NOT NULL
- `expires_at` timestamp NOT NULL
- `used` boolean (default false)
- `created_at` timestamp

#### Table: `user_roles`
- `id` serial PK
- `user_id` varchar UNIQUE NOT NULL
- `role` varchar (default "member") -- admin | contributor | member
- `can_submit_profiles` boolean (default false)
- `can_manage_products` boolean (default false)
- `created_at` timestamp
- `updated_at` timestamp

#### Table: `profiles`
- `id` serial PK
- `user_id` varchar (nullable, links to users)
- `full_name` text NOT NULL
- `village_name` text NOT NULL
- `district` text NOT NULL
- `year_left` integer (nullable)
- `current_location` text
- `story` text NOT NULL
- `photo_url` text
- `email` text
- `phone` text
- `created_at` timestamp

#### Table: `profile_comments`
- `id` serial PK
- `profile_id` integer NOT NULL
- `user_id` varchar (nullable)
- `author_name` text NOT NULL
- `content` text NOT NULL
- `created_at` timestamp

#### Table: `inquiries`
- `id` serial PK
- `name` text NOT NULL
- `email` text NOT NULL
- `phone` text
- `message` text NOT NULL
- `profile_id` integer (optional link to a profile)
- `created_at` timestamp

#### Table: `tour_inquiries`
- `id` serial PK
- `name` text NOT NULL
- `email` text NOT NULL
- `phone` text NOT NULL
- `travel_dates` text
- `group_size` integer
- `interest_areas` text NOT NULL
- `message` text
- `created_at` timestamp

#### Table: `products`
- `id` serial PK
- `admin_id` varchar NOT NULL (user who created it)
- `title` text NOT NULL
- `description` text NOT NULL
- `price` integer NOT NULL (in cents)
- `currency` varchar (default "PKR")
- `category` text
- `image_url` text
- `status` varchar (default "draft") -- draft | published | archived
- `inventory_count` integer (default 0)
- `created_at` timestamp
- `updated_at` timestamp

#### Table: `orders`
- `id` serial PK
- `user_id` varchar NOT NULL
- `status` varchar (default "pending") -- pending | confirmed | processing | shipped | delivered | cancelled
- `total_amount` integer NOT NULL (in cents)
- `currency` varchar (default "PKR")
- `customer_name` text NOT NULL
- `customer_email` text NOT NULL
- `customer_phone` text
- `customer_phone_2` text
- `country` text
- `province` text
- `city` text
- `street_address` text
- `shipping_address` text (legacy combined address)
- `notes` text
- `created_at` timestamp
- `updated_at` timestamp

#### Table: `order_items`
- `id` serial PK
- `order_id` integer NOT NULL
- `product_id` integer NOT NULL
- `quantity` integer (default 1)
- `unit_price` integer NOT NULL (price at time of order)
- `product_title` text NOT NULL (snapshot)
- `created_at` timestamp

#### Table: `subscription_requests`
- `id` serial PK
- `user_id` varchar NOT NULL
- `full_name` text NOT NULL
- `email` text NOT NULL
- `phone` text NOT NULL
- `country` text NOT NULL
- `city` text NOT NULL
- `reason` text NOT NULL
- `plan` varchar (default "contributor") -- contributor | seller
- `status` varchar (default "pending") -- pending | approved | rejected
- `created_at` timestamp
- `updated_at` timestamp

#### Table: `conversations` (AI Chat)
- `id` serial PK
- `title` text NOT NULL
- `created_at` timestamp

#### Table: `messages` (AI Chat)
- `id` serial PK
- `conversation_id` integer NOT NULL (FK to conversations, cascade delete)
- `role` text NOT NULL (user | model | assistant)
- `content` text NOT NULL
- `created_at` timestamp

---

### 5. AUTHENTICATION & AUTHORIZATION

The app supports TWO authentication methods simultaneously:

**Method 1: Replit OIDC (OpenID Connect)**
- Uses Replit as the identity provider (issuer: https://replit.com/oidc)
- REPL_ID is used as the client ID
- Passport.js strategy dynamically registers per-hostname
- Flow: GET /api/login -> OIDC redirect -> GET /api/callback -> session created -> redirect to /
- GET /api/logout -> end session + OIDC end_session_url redirect
- Token refresh handled automatically via refresh_token grants

**Method 2: Email/Password (Local Auth)**
- POST /api/auth/register: Create account with bcrypt-hashed password, send verification email
- POST /api/auth/login: Validate credentials, create session
- POST /api/auth/local-logout: Destroy session
- GET /api/auth/verify-email?token=xxx: Verify email address
- POST /api/auth/forgot-password: Send reset email
- POST /api/auth/reset-password: Set new password with valid token

**Session Management:**
- express-session with connect-pg-simple (sessions stored in PostgreSQL)
- 7-day session TTL
- Cookie: httpOnly, secure in production, sameSite=lax
- SESSION_SECRET environment variable required

**Authorization Roles:**
- `admin`: Full access. Auto-assigned to the email matching ADMIN_EMAIL env var (default: 47dapunjab@gmail.com). Can manage products, orders, users, and submit profiles.
- `contributor`: Can submit profiles (granted when subscription request is approved)
- `seller`: Can submit profiles AND manage products (granted when seller subscription request is approved)
- `member`: Default role. Read-only access to public content. Can post comments and place orders.

**Auth Endpoints Summary:**
- GET /api/auth/user -- Returns authenticated user info (from Replit Auth storage)
- GET /api/auth/me -- Returns user info with role/permissions (from user_roles table)
- GET /api/auth/check-username/:username -- Check username availability

---

### 6. API ROUTES & DATA FLOW

All API routes are prefixed with `/api/`.

**Public Routes (no auth required):**
- GET /api/profiles -- List all profiles (optional ?search= and ?district= query params)
- GET /api/profiles/:id -- Get single profile
- GET /api/profiles/:profileId/comments -- List comments for a profile
- POST /api/profiles/:profileId/comments -- Create comment (userId attached if logged in)
- POST /api/inquiries -- Submit contact inquiry
- POST /api/tours -- Submit heritage tour inquiry
- GET /api/products -- List published products (default status=published)
- GET /api/products/:id -- Get single product
- GET /objects/* -- Serve uploaded files from object storage
- POST /api/translate -- AI-powered text translation via Gemini

**Authenticated Routes (require login):**
- GET /api/my-profiles -- Get current user's profiles
- POST /api/profiles -- Create profile (requires canSubmitProfiles permission)
- PUT /api/profiles/:id -- Update own profile
- DELETE /api/profiles/:id -- Delete own profile (also deletes photo from object storage)
- PUT /api/comments/:id -- Update own comment
- DELETE /api/comments/:id -- Delete own comment
- GET /api/my-orders -- Get current user's orders
- GET /api/orders/:id -- Get order (own or admin)
- POST /api/orders -- Place order (calculates total from product prices)
- POST /api/subscription-requests -- Request contributor/seller access
- POST /api/auth/resend-verification -- Resend email verification

**Admin Routes (require admin role):**
- GET /api/admin/users -- List all user roles
- POST /api/admin/users/:userId/role -- Set user role and permissions
- GET /api/admin/products -- List all products including drafts
- POST /api/admin/products -- Create product
- PUT /api/admin/products/:id -- Update product
- DELETE /api/admin/products/:id -- Delete product
- GET /api/admin/orders -- List all orders
- PUT /api/admin/orders/:id/status -- Update order status
- GET /api/admin/subscription-requests -- List subscription requests
- PUT /api/admin/subscription-requests/:id -- Approve/reject subscription (auto-grants permissions)

**File Upload Flow:**
1. Client sends JSON metadata (name, size, contentType) to POST /api/uploads/request-url
2. Server generates a presigned PUT URL via Replit Object Storage sidecar
3. Server returns { uploadURL, objectPath }
4. Client uploads file directly to the presigned URL via PUT
5. Client stores the objectPath (e.g., /objects/uploads/uuid) in the profile's photoUrl field
6. Files are served via GET /objects/* which reads from object storage

---

### 7. FRONTEND ROUTING & NAVIGATION

Client-side routing via wouter. All routes wrapped in a Layout component that includes Navigation (sticky header) and Footer.

**Route Map:**
```
/                      -> Home (landing page with hero, search, featured profiles)
/directory             -> Directory (searchable profile grid with district filter)
/profile/:id           -> ProfileDetail (full story, photo, comments section)
/submit                -> SubmitProfile (requires auth + canSubmitProfiles)
/subscription-request  -> SubscriptionRequest (form to request contributor access)
/tours                 -> HeritageTours (tour packages overview)
/tours/villages        -> PunjabVillages (village tour details)
/tours/lahore-history  -> LahoreHistory (Lahore heritage tour)
/tours/modern-cities   -> ModernCities (modern cities tour)
/shop                  -> Shop (product catalog grid)
/shop/:id              -> ProductDetail (product page with order button)
/contact               -> Contact (inquiry form)
/my-profiles           -> MyProfiles (manage own profiles, requires auth)
/login                 -> Login (email/password + Replit OIDC button)
/signup                -> Signup (email/password registration)
/verify-email          -> VerifyEmail (token verification page)
/forgot-password       -> ForgotPassword (request reset link)
/reset-password        -> ResetPassword (set new password with token)
/admin/products        -> AdminProducts (admin product management)
/admin/orders          -> AdminOrders (admin order management)
/admin/users           -> AdminUsers (admin user role management)
*                      -> NotFound (404 page)
```

**Navigation Structure:**
- Desktop: Horizontal nav links (Home, Directory, Heritage Tours, Shop, Contact) + auth controls
- Mobile: Hamburger menu with animated slide-down panel
- Authenticated: Shows avatar dropdown with "My Profiles", admin links (if admin), logout
- Admin users see: Manage Products, Manage Orders, Manage Users in dropdown
- Contributors see: "Submit Profile" button in nav
- Language selector (globe icon) always visible

---

### 8. STATE MANAGEMENT

- **Server State**: TanStack React Query v5 with global fetcher configured in queryClient.ts
  - Default queryFn makes fetch calls using the queryKey as the URL
  - Credentials: "include" on all requests for session cookies
  - staleTime: Infinity (data doesn't auto-refresh; manually invalidate after mutations)
  - retry: false
  - Mutations use apiRequest() helper which throws on non-200 responses
  - Cache invalidation done via queryClient.invalidateQueries({ queryKey: [...] })

- **Auth State**: Custom useAuth() hook that queries /api/auth/user then /api/auth/me
  - Returns: user, isLoading, authReady, isAuthenticated, logout, refetch
  - 5-minute staleTime for auth data
  - Logout clears all query cache

- **Language State**: React Context (LanguageContext) with localStorage persistence
  - Key: "47dapunjab-language"
  - Supported: en, pa (Punjabi/Gurmukhi), ur (Urdu), hi (Hindi)
  - Sets document.lang and document.dir (RTL for Urdu)
  - Translation function t(key) looks up from ~2100-entry dictionary

- **Form State**: react-hook-form with zodResolver for validation

---

### 9. MULTI-LANGUAGE SYSTEM

**Client-Side (Static UI):**
- ~2100 translation keys across 4 languages in client/src/lib/translations.ts
- Covers: nav, home page, directory, profile, tours, shop, contact, auth, forms, admin
- LanguageContext provides t(key) function
- All UI text uses t("key.path") pattern
- Language persisted in localStorage

**Server-Side (Dynamic Content):**
- POST /api/translate endpoint using Google Gemini 2.5 Flash
- Translates user-generated content (stories, comments) on demand
- Preserves meaning, tone, and cultural references

---

### 10. EMAIL SERVICE

Multi-provider email with automatic fallback chain:

1. **Resend Connector** (Primary): Uses Replit's connector integration to fetch API key dynamically
2. **Resend Direct** (Fallback): Uses RESEND_API_KEY environment variable
3. **Gmail SMTP** (Last resort): Uses GMAIL_USER and GMAIL_APP_PASSWORD

Email templates use inline HTML/CSS styling. Two email types:
- Verification email: Sent on registration, 24-hour token expiry
- Password reset email: Sent on forgot-password, 1-hour token expiry

From address: "47DaPunjab <onboarding@resend.dev>" (Resend) or Gmail user address.

---

### 11. FILE STORAGE

Uses Replit Object Storage (Google Cloud Storage backend accessed via sidecar at 127.0.0.1:1106).

**Upload flow:**
1. Backend generates presigned PUT URL with 15-minute TTL
2. Files stored at: /{bucket}/uploads/{uuid}
3. Served at: /objects/uploads/{uuid}
4. Photo URLs stored in profiles.photo_url as relative paths (/objects/...)

**Environment variables for storage:**
- DEFAULT_OBJECT_STORAGE_BUCKET_ID: Bucket identifier
- PRIVATE_OBJECT_DIR: Base directory path for private objects
- PUBLIC_OBJECT_SEARCH_PATHS: Comma-separated paths for public object search

**Photo deletion:** When a profile is deleted, its photo is also deleted from object storage if the photoUrl starts with /objects/.

---

### 12. ENVIRONMENT VARIABLES

**Required:**
- DATABASE_URL: PostgreSQL connection string
- SESSION_SECRET: Session encryption secret
- REPL_ID: Replit application ID (used as OIDC client ID)
- ADMIN_EMAIL: Email address that auto-receives admin role (default: 47dapunjab@gmail.com)

**Object Storage (auto-configured by Replit):**
- DEFAULT_OBJECT_STORAGE_BUCKET_ID
- PRIVATE_OBJECT_DIR
- PUBLIC_OBJECT_SEARCH_PATHS

**AI Integration (auto-configured by Replit):**
- AI_INTEGRATIONS_GEMINI_API_KEY
- AI_INTEGRATIONS_GEMINI_BASE_URL

**Email (via Replit Resend connector or manual):**
- RESEND_API_KEY (optional, fallback)
- GMAIL_USER (optional, last-resort fallback)
- GMAIL_APP_PASSWORD (optional, last-resort fallback)

**Other:**
- APP_URL: Production URL (e.g., https://www.47dapunjab.com)
- REPLIT_DOMAINS: Replit domain list
- REPLIT_DEV_DOMAIN: Development domain
- VITE_SUPABASE_URL: Legacy, not actively used
- SUPABASE_URL: Legacy, not actively used

---

### 13. STYLING & THEMING

**Design Language:**
- Warm, heritage-inspired color palette (earth tones, warm browns, cream backgrounds)
- Primary font: Lato (sans-serif body text)
- Serif font: Playfair Display (headings, hero text)
- Dark mode support via Tailwind class strategy (darkMode: ["class"])
- CSS variables defined in index.css using HSL format (space-separated: H S% L%)
- Shadcn semantic color tokens: background, foreground, card, primary, secondary, muted, accent, destructive

**Key Design Patterns:**
- Hero sections use a large background image with dark gradient wash overlay and white text
- Profile cards use 4:3 aspect ratio images with hover zoom effect
- Sticky navigation with backdrop blur
- Responsive grid layouts (1-col mobile, 2-3 col tablet, 3-4 col desktop)
- Framer Motion for page entry animations (fade-up pattern)
- All interactive elements have data-testid attributes

**Theme Colors (approximate):**
- Primary: Warm brown/copper (#D2691E range)
- Secondary: Dark brown (#5D4037 range)
- Background: Cream/off-white (#FDF5E6 range)
- Accent: Warm gold

---

### 14. SEO IMPLEMENTATION

**Static SEO (index.html):**
- Comprehensive meta tags (title, description, keywords, robots, theme-color)
- Open Graph tags with 1200x630 og-cover.png image
- Twitter Card (summary_large_image)
- Structured data: Organization schema + WebSite schema with SearchAction
- Canonical URL: https://47dapunjab.com/
- PWA manifest with app name and icons
- Google Fonts preconnect

**Dynamic SEO (useSEO hook):**
- Each page updates document.title, meta description, keywords, canonical, OG tags, Twitter tags
- Base URL hardcoded to https://47dapunjab.com
- Pattern: "Page Title | 47DaPunjab"

**Crawling:**
- robots.txt: Allow all, Disallow /api/, Sitemap reference
- sitemap.xml: Static with 8 main pages (does NOT include dynamic profile pages)

---

### 15. PRODUCTION BUILD & DEPLOYMENT

**Build Process (script/build.ts):**
1. Delete dist/ directory
2. Run Vite build -> outputs client to dist/public/
3. Run esbuild -> bundles server to dist/index.cjs (CJS format, minified)
4. Server dependencies are selectively bundled via allowlist (express, drizzle, pg, etc.)
5. Non-allowlisted deps are kept external

**Production Server (server/static.ts):**
- Serves dist/public/ as static files via express.static()
- Catch-all route serves index.html for SPA client-side routing

**Deployment Config:**
- Target: autoscale
- Build: ["npm", "run", "build"]
- Run: ["node", "./dist/index.cjs"]
- Server binds to 0.0.0.0:5000 with reusePort: true

---

### 16. SEED DATA

On first startup, if the profiles table is empty, three sample profiles are inserted:
1. Sardar Gurbakhsh Singh - Lyallpur/Faisalabad, 1947, Jalandhar
2. Bibi Harnam Kaur - Rawalpindi, 1947, Ludhiana
3. Sardar Kartar Singh Sarabha (Descendant) - Sarabha/Ludhiana, 1915, USA

Each uses an Unsplash placeholder photo URL.

---

### 17. ERROR HANDLING

**Backend:**
- Global Express error handler catches unhandled errors, returns { message } JSON
- Zod validation errors return 400 with first error message and field path
- Auth failures return 401 { message: "Unauthorized" }
- Permission failures return 403 with descriptive message
- Not found returns 404 { message: "...not found" }
- Database errors caught and logged with console.error

**Frontend:**
- TanStack Query retry disabled (retry: false)
- 401 responses can return null (for auth queries) or throw (default)
- Toast notifications for user-facing success/error messages
- Form validation errors displayed inline via react-hook-form

---

### 18. SECURITY CONSIDERATIONS

- Passwords hashed with bcryptjs (10 rounds)
- Session cookies: httpOnly, secure (production), sameSite lax
- OIDC tokens stored in session (not localStorage)
- Token refresh handled server-side
- Password hash excluded from /api/auth/user responses
- Admin role verified on every admin endpoint request (not cached)
- Profile ownership checked before update/delete operations
- File uploads use presigned URLs (server never handles file bytes)
- No CORS configured (same-origin by design)
- trust proxy set for correct protocol detection behind reverse proxy

---

### 19. KEY BUSINESS RULES

1. Only users with `canSubmitProfiles=true` (contributors/admins) can create heritage profiles
2. Regular members must submit a subscription request and wait for admin approval to become contributors
3. The "seller" plan grants both profile submission AND product management permissions
4. Admins are auto-detected by matching the ADMIN_EMAIL environment variable
5. When a user logs in via Replit OIDC and their email matches an existing local account, the user record is merged (ID migration)
6. Order total is calculated server-side from current product prices at order time
7. Product prices are stored in cents (integer) to avoid floating-point issues
8. Comments can be posted by unauthenticated users (with just authorName) or authenticated users (userId attached)
9. Only comment owners can edit/delete their comments
10. Profile deletion also cleans up the associated photo from object storage

---

### 20. KNOWN LEGACY CODE

The codebase contains some legacy artifacts from a previous Supabase-based architecture:
- `client/src/lib/supabase.ts` - Supabase client (unused)
- `server/lib/supabase.ts` - Server Supabase client (unused)
- `server/middleware/supabaseAuth.ts` - Supabase auth middleware (unused)
- `server/middleware/jwtAuth.ts` - JWT auth middleware (unused)
- `server/lib/jwt.ts` - JWT utilities (unused)
- `server/storage.supabase.ts` - Supabase storage implementation (unused)
- `use-supabase-upload.ts` hook - Named "supabase" but actually uses Replit Object Storage
- `VITE_SUPABASE_URL` and `SUPABASE_URL` env vars - Set but not actively used

These files can be safely removed but are kept for reference during migration.

---

### END OF MASTER PROMPT
