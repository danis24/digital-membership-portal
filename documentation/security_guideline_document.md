# Security Guidelines for digital-membership-portal

This document provides actionable security best practices tailored to the `digital-membership-portal` Next.js application. It aligns with core security principles—Security by Design, Least Privilege, Defense in Depth—and covers authentication, data protection, API hardening, infrastructure, and dependency management.

---

## 1. Introduction

The `digital-membership-portal` is a Next.js 15 App Router application that uses Clerk for authentication, Supabase (PostgreSQL + RLS) for data, Tailwind CSS + shadcn/ui for UI, and the Vercel AI SDK for an AI assistant. This guide shows how to embed defense-in-depth security controls throughout the codebase.

## 2. Core Security Principles

- **Security by Design:** Treat security as a foundational requirement, not an afterthought.
- **Least Privilege:** Grant only the necessary permissions at every layer (DB, API, client).
- **Defense in Depth:** Layer controls—client, server, database, network.
- **Fail Securely:** On any error, default to the most restrictive behavior.
- **Secure Defaults:** Ensure all new routes, pages, and DB objects default to locked-down settings.

## 3. Authentication & Access Control

### 3.1 Clerk Integration
- Enforce strong multi-factor authentication (MFA) for admin or high-value accounts.
- Use Clerk’s secure session cookies with `HttpOnly`, `Secure`, and `SameSite=Strict`.
- Regularly rotate Clerk API keys and restrict them to only needed origins.

### 3.2 JWT & Session Management
- Validate the `alg` header—disallow `none` algorithm.
- Check token `exp` and `iat` on every protected route.
- Implement short token lifetimes and refresh tokens securely stored in HttpOnly cookies.
- Mitigate session fixation by issuing a new session identifier on login.

### 3.3 Role-Based Access Control (RBAC)
- Define roles (e.g., `user`, `instructor`, `admin`) in Clerk metadata.
- In middleware (`middleware.ts`), verify the user’s role before granting access to `/admin`, `/courses/*`, or API routes.
- Centralize authorization logic in utilities (e.g., `src/lib/auth.ts`) for consistency and auditability.

## 4. Input Handling & Processing

- **Server-Side Validation:** Mirror any client-side checks in your API routes and server components.
- **Parameterized Queries:** Use the Supabase client’s parameterized methods—avoid raw SQL string concatenation.
- **Sanitize Free-form Input:** If you accept descriptions or comments, sanitize HTML or markdown to prevent XSS.
- **Validate Redirects:** If you implement post-login or post-checkout redirects, constrain targets to an allow-list of known routes.
- **File Uploads (if applicable):**
  - Verify MIME type & file signature.
  - Enforce size limits.
  - Store outside the public webroot (e.g., Supabase Storage with RLS).

## 5. Data Protection & Privacy

- **Encryption in Transit:** Enforce HTTPS (TLS 1.2+) for all client ←→ server and server ←→ Supabase communications.
- **Encryption at Rest:** Rely on Supabase’s built-in encryption for database storage.
- **Secrets Management:**
  - Store all credentials (`CLERK_API_KEY`, `NEXT_PUBLIC_SUPABASE_URL`, etc.) in environment variables.
  - Integrate with a secrets manager (AWS Secrets Manager, HashiCorp Vault) for production.
- **Row Level Security (RLS):**
  - Create policies like:
    ```sql
    CREATE POLICY "Users can select their enrollments"
      ON public.enrollments
      FOR SELECT USING (auth.uid() = user_id);
    ```
  - Extend RLS to `courses`, `lessons`, and other protected tables.

## 6. API & Service Security

- **Next.js API Routes:** Place all webhook handlers and business-logic endpoints under `src/app/api/*` and secure with:
  - HMAC signature verification for payment webhooks.
  - Origin and header checks (e.g., `X-Requested-With`, `Content-Type`).
- **Rate Limiting & Throttling:** Use a middleware or external proxy (e.g., Vercel Edge, Cloudflare) to throttle brute-force or DDoS attempts.
- **CORS Policy:** Restrict `Access-Control-Allow-Origin` to trusted front-end domains.
- **API Versioning:** Prefix critical routes (`/api/v1/payments`, `/api/v1/enrollments`) to safely introduce backward-compatible changes.

## 7. Web Application Security Hygiene

- **Security Headers:**
  ```plaintext
  Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.jsdelivr.net; object-src 'none';
  Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: no-referrer-when-downgrade
  ```
- **CSRF Protection:** For state-changing requests, use anti-CSRF tokens. Next.js App Router’s built-in `fetch` with `credentials: 'include'` plus a CSRF token header is recommended.
- **Subresource Integrity (SRI):** Add `integrity` attributes to any external scripts or styles used (e.g., CDN-served shadcn assets).
- **Secure Client Storage:** Avoid storing sensitive tokens in `localStorage` or `sessionStorage`. Prefer HttpOnly cookies.

## 8. Infrastructure & Configuration Management

- **Environment Configuration:** Keep a `.env.example` without secrets. Ensure production `.env` is never committed.
- **Disable Debug in Prod:** In `next.config.js`, set `reactStrictMode: false` and disable any verbose logging in production builds.
- **Transport Layer Security:** Configure your hosting (Vercel, AWS, etc.) to only accept TLS 1.2+ and disable weak ciphers.
- **Server Hardening:** If self-hosting, disable unused ports, run Node.js under a non-root user, and apply OS-level hardening guides (CIS benchmarks).

## 9. Dependency Management

- Use `package-lock.json`/`yarn.lock` to pin transitive dependencies.
- Run automated SCA (Software Composition Analysis) on each PR (e.g., GitHub Dependabot, Snyk).
- Periodically audit and upgrade Tailwind, Next.js, and Clerk libraries—prioritize security patches.
- Remove unused libraries (minimize attack surface).

## 10. Recommended Implementation Steps

1. **Middleware Enhancements:**
   - In `middleware.ts`, after Clerk auth, call a centralized `authorize()` function that enforces RBAC and enrollment checks.
2. **RLS Policy Audit:**
   - Review every Supabase table and define a minimal policy that ties `auth.uid()` to appropriate rows.
3. **Webhook Security:**
   - Implement signature verification for Stripe/Lemon Squeezy webhooks in a new route `src/app/api/webhooks/[provider]/route.ts`.
4. **Automated Testing:**
   - Unit-test `src/lib/enrollment.ts`, `src/lib/auth.ts` with Jest/Vitest.
   - E2E test critical flows (login, purchase, access course) with Cypress or Playwright.
5. **CI/CD Security Gates:**
   - Integrate linting (`eslint-plugin-security`), type checks, and SCA into your pipeline before merge.

---

By embedding these controls, the `digital-membership-portal` will maintain a robust security posture—protecting user data, premium content, and your platform’s integrity.