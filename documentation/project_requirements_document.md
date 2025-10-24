# Project Requirements Document (PRD)

## 1. Project Overview

This project is a digital membership platform that lets users buy, access, and interact with online courses or tutorials. Built on a modern Next.js front end, it handles user authentication, secure data storage, and delivery of paid content. Members can purchase courses, log in to a personalized dashboard, and access lessons they’ve unlocked. An integrated AI chat assistant offers on-demand support and guidance.

We’re building this to give content creators a turn-key solution for selling digital products and learners a smooth, secure experience. Success means users can sign up, purchase courses, and immediately access only the content they own. We’ll measure it by stable user onboarding, zero unauthorized content leaks, sub-2s page loads, and positive feedback on the AI assistant.

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1)**
- User sign-up, login, and session management via Clerk
- Responsive UI built with Tailwind CSS and shadcn/ui components
- Supabase PostgreSQL database with tables for users, products, courses, lessons, and enrollments
- Middleware to protect course routes based on enrollment
- Public product listing page (`/products`)
- Protected course detail pages (`/courses/[courseId]`)
- AI chat assistant using Vercel AI SDK
- Basic payment flow skeleton with Stripe (checkout page + webhook handler)
- Dark/light theme toggle via `next-themes`

**Out-of-Scope (Version 1)**
- Advanced course progress tracking or quizzes
- Gamification (badges, leaderboards)
- Certification or downloadable materials
- Multi-language or localization support
- Mobile-native apps (iOS/Android)
- Detailed analytics dashboards for admins

## 3. User Flow

A brand-new visitor arrives at the home page and browses the public product catalog on `/products`. They sign up or log in via Clerk’s secure form. After login, they land on their dashboard where they see courses they’ve already purchased (initially empty). From here, they can click “Buy Now,” complete checkout with Stripe, and have the platform grant them access automatically via a webhook that writes to the `enrollments` table.

Returning users log in, and middleware immediately verifies their session and enrollment before rendering protected pages. They click “My Courses,” pick a course, and view its lesson list. Inside a lesson, they use the embedded AI chat to ask context-specific questions. The chat assistant fetches previous conversation context and responds in real time, enhancing the learning experience.

## 4. Core Features

- **Authentication & Session Management**: Clerk-powered sign-up, login, and secure JWT-based sessions.
- **Responsive UI Components**: Cards, buttons, forms, modals, and layout primitives from shadcn/ui and Tailwind CSS.
- **Product Catalog**: Public page listing all digital offerings with descriptions and prices.
- **Payment Integration**: Stripe checkout flow and webhook endpoint to record successful purchases.
- **Enrollments & Access Control**: Supabase DB tables and Row Level Security (RLS) policies to ensure users see only their own data.
- **Protected Routes**: Next.js middleware checks authentication and enrollment before granting page access.
- **Course & Lesson Pages**: Server-side data fetching of course structure and content.
- **AI Chat Assistant**: Vercel AI SDK integration for contextual, on-page support.
- **Theme Management**: Dark and light mode toggle via `next-themes`.

## 5. Tech Stack & Tools

- **Frontend Framework**: Next.js 15 (App Router) with React Server Components
- **Language**: TypeScript
- **UI & Styling**: Tailwind CSS v4 + shadcn/ui component library
- **Authentication**: Clerk (OAuth + email/password)
- **Database & Backend**: Supabase (PostgreSQL + Row Level Security)
- **AI Integration**: Vercel AI SDK (supports OpenAI & Anthropic models)
- **Payment Provider**: Stripe (Checkout + Webhooks)
- **Theme Management**: next-themes
- **Deployment**: Vercel (recommended)
- **Development Tools**: VS Code (with TypeScript, Tailwind, ESLint plugins)

## 6. Non-Functional Requirements

- **Performance**: 
  - Initial page load under 2 seconds on 3G simulated connection
  - API responses under 300 ms (cache common queries)
- **Security**: 
  - JWT for sessions; HTTPS enforced
  - Database-level RLS policies in Supabase
  - CSRF protection on payment webhooks
- **Privacy & Compliance**: 
  - GDPR-ready (users can delete their data)
  - Secure storage of API keys in environment variables
- **Usability**: 
  - Mobile-responsive design
  - WCAG 2.1 AA accessibility for primary flows

## 7. Constraints & Assumptions

- Supabase must support PostgreSQL and RLS.
- Clerk service must be available for auth; fallback plan not required in v1.
- Stripe SDK and webhooks are reliable; testing webhook retries will be manual.
- Vercel AI SDK has access to chosen LLM and sufficient rate limits.
- App will be deployed on Vercel (serverless functions for APIs).
- Environment variables will be managed securely (not checked into Git).

## 8. Known Issues & Potential Pitfalls

- **Webhook Reliability**: Stripe webhooks can retry with delays—ensure idempotent handlers in `/api/webhooks/stripe` to avoid duplicate enrollments.
- **RLS Policy Complexity**: Misconfigured policies can lock out valid users. Mitigation: write policy tests and use Supabase’s policy simulator.
- **LLM Rate Limits**: AI chat usage spikes could hit monthly quotas. Mitigation: implement request throttling and degrade gracefully to a fallback message.
- **Middleware Redirect Loops**: If auth checks and redirects aren’t aligned, users might get stuck. Mitigation: carefully test all login and redirect scenarios locally.
- **Environment Configuration**: Missing or incorrect .env keys cause obscure build errors. Mitigation: include a `.env.example` and check at startup.

---

This PRD outlines a clear scope, user experience, core capabilities, and technical foundations so an AI model can generate downstream technical documents without ambiguity.