# Backend Structure Document

## Backend Architecture

We use a modern, server-centric architecture built on Next.js and Supabase, focusing on security, performance, and ease of maintenance.

- Design Patterns and Frameworks:
  - **Next.js (App Router)**: Server Components handle data fetching and rendering on the server, reducing client payload and hiding sensitive logic.
  - **Middleware**: A custom `middleware.ts` file checks user authentication and course enrollments before serving pages.
  - **Modular Services**: Core business logic lives in `src/lib/` with separate files for products, enrollments, and webhooks.

How it supports project goals:
- **Scalability**: Server Components and edge network hosting let us add capacity seamlessly as user count grows.
- **Maintainability**: Clear folder structure (`app`, `components`, `lib`, `migrations`) and TypeScript typing keep code organized and safe.
- **Performance**: Data is fetched server-side, minimizing JavaScript shipped to the browser and leveraging edge caching.

## Database Management

We rely on Supabase (a hosted PostgreSQL service) to store and secure all application data.

- Database Type: Relational (PostgreSQL)
- Data Storage and Access:
  - Tables hold users, products, courses, lessons, and enrollment records.
  - Row Level Security (RLS) policies ensure users can only see their own enrollments and content.
  - A single Supabase client (`supabase.ts`) handles all queries with environment-based credentials.

Data Management Practices:
- **Migrations**: SQL files in `supabase/migrations/` define and evolve the schema.
- **Environment Variables**: Credentials for Supabase, Clerk, and payment providers are kept in a `.env` file.
- **Backups and Recovery**: Supabase provides automated daily backups and point-in-time recovery.

## Database Schema

Human-readable overview of main tables (SQL implementation below):

- **products**: Digital items that users can purchase (courses, tutorials).
- **enrollments**: Links a `user_id` to a `product_id` when they buy access.
- **courses**: High-level grouping of modules and lessons.
- **modules**: Sections in a course, grouping related lessons.
- **lessons**: Individual content units (videos, text).

SQL Schema (PostgreSQL)

```sql
-- products table
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  price_id TEXT NOT NULL, -- links to Stripe or payment provider
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- enrollments table
CREATE TABLE enrollments (
  id SERIAL PRIMARY KEY,
  user_id UUID NOT NULL,                -- Clerk user ID
  product_id INT NOT NULL REFERENCES products(id),
  enrolled_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  UNIQUE (user_id, product_id)
);

-- courses table
CREATE TABLE courses (
  id SERIAL PRIMARY KEY,
  product_id INT NOT NULL REFERENCES products(id),
  title TEXT NOT NULL,
  description TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- modules table
CREATE TABLE modules (
  id SERIAL PRIMARY KEY,
  course_id INT NOT NULL REFERENCES courses(id),
  title TEXT NOT NULL,
  position INT NOT NULL, -- ordering within course
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- lessons table
CREATE TABLE lessons (
  id SERIAL PRIMARY KEY,
  module_id INT NOT NULL REFERENCES modules(id),
  title TEXT NOT NULL,
  content TEXT NOT NULL, -- could be markdown or HTML
  position INT NOT NULL, -- ordering within module
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

## API Design and Endpoints

We follow a RESTful style with Next.js API routes. Key endpoints:

- **/api/chat** (POST)
  - Purpose: Handle AI chat messages via Vercel AI SDK.
  - Flow: Receives user message, calls AI model, returns response.

- **/api/webhooks/stripe** (POST)
  - Purpose: Process payment notifications.
  - Flow: Verifies Stripe signature, adds a row to `enrollments` on success.

- **/api/products** (GET)
  - Purpose: List available products.
  - Flow: Queries `products` table, returns JSON array.

- **/api/enrollments** (GET)
  - Purpose: Check current user’s enrollments.
  - Flow: Reads Clerk `user_id` from JWT, queries `enrollments` table.

Frontend uses these endpoints via `fetch` in Server Components, ensuring data arrives pre-rendered when possible.

## Hosting Solutions

- **Vercel**
  - Hosts Next.js frontend and API routes on a global edge network.
  - Instant scaling: Each request is routed to the nearest region.
  - Built-in CDN speeds up static asset delivery.

- **Supabase**
  - Managed PostgreSQL database with built-in authentication and RLS.
  - Automatic scaling and backups reduce operational overhead.

Cost-effectiveness:
- Pay-as-you-go model on Vercel and Supabase ensures you only pay for actual usage.
- Free tiers available during development, with straightforward upgrade paths.

## Infrastructure Components

- **Load Balancer & Edge Network**
  - Vercel’s global network automatically balances traffic and routes it to the nearest server.

- **Caching**
  - Next.js Server Components use built-in caching for database calls when data is fresh.
  - Static assets (CSS, JS) served via Vercel’s CDN.

- **Content Delivery Network (CDN)**
  - Vercel CDN accelerates page load and API responses worldwide.

- **Webhook Processing**
  - API route for Stripe webhooks runs in a serverless function, scaling on demand.

These pieces work together to provide fast, reliable responses to users everywhere.

## Security Measures

- **Authentication**: Clerk handles signup, login, and secure JWT issuance.
- **Authorization**:
  - `middleware.ts` enforces route protection based on JWT and enrollment checks.
  - Supabase RLS policies block unauthorized data access at the database level.
- **Data Encryption**:
  - All in-transit data is encrypted via HTTPS/TLS.
  - Supabase encrypts data at rest in the database.
- **Environment Isolation**:
  - Dev, staging, and production environments each have separate Vercel & Supabase projects.
- **Webhook Security**:
  - Stripe signature verification prevents fake requests.

These layers ensure user data and premium content remain secure.

## Monitoring and Maintenance

- **Performance Monitoring**:
  - Vercel Analytics tracks page load times and error rates.
  - Supabase Health Dashboard monitors database performance and uptime.

- **Logging and Error Tracking**:
  - Next.js logs are available via Vercel.
  - For critical flows (payments, enrollments), errors are captured and sent to an error tracking service (e.g., Sentry).

- **Maintenance Strategy**:
  - Regular dependency updates via automated tools (Dependabot).
  - Scheduled database maintenance windows handled by Supabase with notifications.
  - Periodic review of RLS policies and security settings.

## Conclusion and Overall Backend Summary

Our backend is built for a digital membership platform with security, performance, and scalability in mind. Key highlights:

- **Next.js + Supabase**: A tight integration of server-side rendering, database, and auth.
- **Clerk & RLS**: Dual-layer protection ensures content is accessible only to entitled users.
- **Serverless Hosting**: Vercel and Supabase handle scaling, backups, and global delivery with minimal ops work.
- **Clear Structure**: Modular code and migrations make it easy to extend for new products, payment methods, or content types.

This setup aligns perfectly with your goals of delivering a secure, scalable, and user-friendly digital learning or tutorial platform. The building blocks are in place; now you can focus on creating great content and seamless user experiences.