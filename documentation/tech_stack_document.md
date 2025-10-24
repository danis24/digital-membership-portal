# Tech Stack Document for digital-membership-portal

This document explains, in everyday language, the technology choices behind the **digital-membership-portal**. You don’t need a technical background to understand how each part works and why it was chosen.

## 1. Frontend Technologies

These are the tools that build what users see and interact with in their browser:

- **Next.js 15 (App Router)**  
  A React-based framework that lets us create pages and API endpoints in one place. Its “App Router” structure and **Server Components** help us fetch data securely on the server before sending pages to users, keeping private logic out of the browser.

- **TypeScript**  
  A superset of JavaScript that adds type checking. It catches errors early and makes the code easier to understand and maintain as features (like courses or products) grow more complex.

- **Tailwind CSS v4**  
  A “utility-first” styling tool. Instead of writing custom CSS for each element, you apply small, reusable classes directly in your HTML/JSX. This speeds up design and ensures a consistent look across your site.

- **shadcn/ui Components**  
  A library of pre-built, accessible UI components (buttons, cards, inputs, etc.) styled with Tailwind. You can drop these into pages and customize them, so your product listings and dashboard look polished right away.

- **next-themes**  
  A lightweight way to offer dark mode and light mode. Users can switch their preferred theme, and the choice is remembered across sessions.

- **Vercel AI SDK**  
  Integrates an AI chat feature directly into your site. You can connect to models like OpenAI or Anthropic to provide on-platform support—perfect for Q&A, tutoring help, or guided walkthroughs.

## 2. Backend Technologies

These components run on the server or in the cloud, handling data storage, authentication, and business logic:

- **Clerk (Authentication & User Management)**  
  Manages user sign-up, login, password resets, and session handling. Once a user is signed in, Clerk provides a unique `userId` that we use to tie them to their purchased content.

- **Supabase (PostgreSQL Database & BaaS)**  
  A Backend-as-a-Service built on PostgreSQL. You’ll store users, products, courses, lessons, and enrollments here. Supabase also offers real-time updates, file storage, and built-in Row Level Security (RLS).

- **Supabase Client Library**  
  A small JavaScript library (`@supabase/supabase-js`) used in your Next.js code to read and write data in Supabase. It automatically attaches the user’s authentication token for secure requests.

- **Next.js API Routes**  
  Endpoints you create inside `src/app/api/...` to handle custom actions—like processing payment webhooks, tracking course progress, or serving AI responses.

## 3. Infrastructure and Deployment

How and where the app is hosted, plus the tools that help you ship updates safely:

- **Vercel**  
  A cloud platform tailored for Next.js. It handles hosting, auto-scaling, and global content delivery so your pages load quickly no matter where users are.

- **Git & GitHub**  
  Version control for collaborating on code. Every change is tracked, and pull requests let you review updates before they go live.

- **CI/CD (Continuous Integration & Deployment)**  
  Built-in with Vercel. Every time you push code to GitHub, Vercel runs a quick build and automatically publishes the new version if all checks pass.

- **Environment Variables (`.env`)**  
  Securely store API keys and secrets (Clerk keys, Supabase URL, payment gateway secrets, AI service keys). These are never checked into source control.

## 4. Third-Party Integrations

Additional services that plug into the portal to provide extra capabilities:

- **Clerk**  (authentication, user profiles)  
- **Supabase**  (database, real-time, RLS)  
- **Vercel AI SDK**  (chat assistant)  
- **Payment Provider (Stripe or Lemon Squeezy)**  
  Handles checkout pages, recurring subscriptions, and one-time purchases. You’ll set up a webhook (e.g., `/api/webhooks/stripe`) that listens for successful payments and then adds an enrollment record in Supabase.

## 5. Security and Performance Considerations

Measures in place to keep data safe and pages fast:

- **Authentication & Authorization**  
  • Clerk issues secure JSON Web Tokens (JWTs) for users.  
  • Next.js middleware checks these tokens before letting users access protected pages.  
  • Supabase Row Level Security (RLS) ensures that users only see database rows they own (e.g., their own course enrollments).

- **Server Components**  
  Fetching data on the server reduces the JavaScript bundle sent to the client, speeding up page loads and hiding sensitive logic from the browser.

- **Edge-Optimized Hosting**  
  Vercel serves pages from locations close to your users, cutting down latency.

- **TypeScript Safety**  
  Catches errors at compile time, reducing runtime bugs.

## 6. Conclusion and Overall Tech Stack Summary

This digital-membership-portal is built as a modern, secure, and highly extensible foundation for selling digital products—whether that’s an online course, tutorials, or memberships:

- Frontend: Next.js 15, TypeScript, Tailwind CSS, shadcn/ui, next-themes, Vercel AI SDK  
- Backend: Clerk for auth, Supabase (PostgreSQL + RLS), Next.js API routes  
- Infrastructure: Vercel hosting & CI/CD, GitHub version control, environment variables for secrets  
- Integrations: AI chat via Vercel SDK, payments via Stripe or Lemon Squeezy

Each technology was chosen to ensure your platform is:

- **User-Friendly:** Fast, responsive UI with ready-made components and theming.  
- **Secure:** Strong authentication, database-level access control, and protected server logic.  
- **Scalable:** Jamstack architecture, auto-scaling hosting, and modular code organization.  
- **Extensible:** Clear folders for UI components, API routes, and business logic—making it easy to add features like product catalogs, course progress tracking, and analytics.

With this tech stack, you have all the building blocks you need to launch and grow a professional digital membership site.