# Frontend Guideline Document for Digital Membership Portal

This document outlines the frontend architecture, design principles, and technologies used in the Digital Membership Portal. It’s written in everyday language to ensure anyone can understand the setup without a deep technical background.

## 1. Frontend Architecture

### 1.1 Overview
- **Framework:** Next.js 15 with the App Router.
- **Language:** TypeScript for type safety and maintainability.
- **UI Library:** shadcn/ui (built on Radix UI) styled with Tailwind CSS v4.
- **Authentication:** Clerk for secure user login, registration, and session management.
- **Data Layer:** Supabase (PostgreSQL) with Row Level Security (RLS).
- **AI Integration:** Vercel AI SDK for an on-site chat assistant.
- **Theme Management:** next-themes for light/dark mode.

### 1.2 How It Supports Our Goals
- **Scalability:** Next.js App Router and server components let us split pages into small, reusable pieces. New features (like courses or products) fit into the existing folder structure without clutter.
- **Maintainability:** TypeScript catches errors early. A clear file structure (`src/app`, `src/components`, `src/lib`) keeps UI, logic, and API code separate.
- **Performance:** Server components fetch data on the server. This reduces JavaScript sent to the browser, leading to faster load times and better SEO.

## 2. Design Principles

1. **Usability:** Interfaces are intuitive. Buttons, cards, and forms follow common patterns so users immediately know how to interact.
2. **Accessibility:** Components from shadcn/ui follow ARIA guidelines. We ensure proper color contrast, focus outlines, and screen-reader labels.
3. **Responsiveness:** Tailwind CSS utility classes handle mobile, tablet, and desktop layouts by default (e.g., `sm:`, `md:`, `lg:` prefixes).
4. **Consistency:** A shared component library and theme variables guarantee uniform look-and-feel.

We apply these principles by:
- Using ready-made accessible components (e.g., `<Button>`, `<Card>`).
- Testing layouts across breakpoints with Tailwind’s responsive utilities.
- Running automated tools (like Lighthouse) to catch accessibility issues.

## 3. Styling and Theming

### 3.1 Styling Approach
- **Utility-First CSS:** Tailwind CSS v4 lets us style elements with small, composable classes (e.g., `px-4 py-2 rounded-lg bg-primary`).
- **Component Library:** shadcn/ui offers pre-built, accessible components with Tailwind styling.
- **No Traditional BEM/SMACSS:** We rely on utility classes and component conventions instead of naming methodologies.

### 3.2 Theming
- **next-themes:** Manages light and dark modes. Users can toggle theme, and the choice persists in local storage.
- **Theme Tokens:** Colors, spacing, and fonts are defined in `tailwind.config.js` under the `theme` section.

### 3.3 Visual Style
- **Overall Style:** Modern flat design with subtle glassmorphism accents on modals and cards (light blur, soft shadows).
- **Font:** Inter (system font stack fallback).

### 3.4 Color Palette
| Role           | Light Mode   | Dark Mode     |
| -------------- | ------------ | ------------- |
| Primary        | #4F46E5      | #818CF8       |
| Secondary      | #3B82F6      | #60A5FA       |
| Accent         | #8B5CF6      | #A78BFA       |
| Background     | #F9FAFB      | #111827       |
| Surface        | #FFFFFF      | #1E293B       |
| Text Primary   | #111827      | #F9FAFB       |
| Text Secondary | #6B7280      | #9CA3AF       |

## 4. Component Structure

- **Location:** `src/components/ui/` for shared UI primitives, `src/app/` for feature pages.
- **Naming:** Components use PascalCase (e.g., `UserCard`, `CourseList`).
- **Reusability:** Each component is focused on a single task (buttons only handle clicks and display labels). Complex UIs compose smaller components.
- **Benefits:** Component-based architecture:
  - Encourages reuse and consistency.
  - Makes testing and debugging easier.
  - Simplifies onboarding new developers.

## 5. State Management

- **Server State:** Data fetched via server components using Supabase client. No global store needed for most data.
- **Client State:** Local UI state (like open/closed modals) handled with React `useState` and `useEffect`.
- **Context API:** Light use for theme toggle (via next-themes) or sharing the Clerk user object.
- **No Redux/Heavy Stores:** Our needs are met with server components and local state, keeping the code lean.

## 6. Routing and Navigation

- **Router:** Next.js App Router (`src/app/` directory). Folders map to URL paths.
- **Dynamic Routes:** Use brackets (e.g., `app/courses/[courseId]/page.tsx`).
- **Protected Routes:** `middleware.ts` intercepts requests, checks Clerk authentication, and can verify enrollments before allowing access.
- **Navigation Components:** Use `<Link>` from `next/link` for client-side transitions.

## 7. Performance Optimization

1. **Server Components First:** Data fetching and heavy logic run on the server, sending minimal JS to clients.
2. **Code Splitting & Lazy Loading:** Dynamic imports for less-frequent modules (e.g., admin dashboards) reduce initial bundle size.
3. **Asset Optimization:** Next.js Image component automatically optimizes images. Static assets go under `public/`.
4. **Caching:** Leverage HTTP caching headers for static assets and SWR (if introduced) or Supabase’s built-in caching for API data.

These strategies ensure fast load times, smooth interactions, and reduced bandwidth usage.

## 8. Testing and Quality Assurance

- **Unit Tests:** Use Vitest or Jest to test business logic in `src/lib/` (e.g., enrollment checks).
- **Integration Tests:** Test component interactions with React Testing Library.
- **End-to-End Tests:** Use Playwright or Cypress to automate critical flows (sign-up, purchase, access course).
- **Linting & Formatting:** ESLint with recommended Next.js and TypeScript plugins. Prettier for consistent code style.
- **Accessibility Checks:** Integrate tools like axe-core in CI to catch regressions.

## 9. Conclusion and Overall Frontend Summary

This frontend setup combines modern tools—Next.js 15, TypeScript, Tailwind CSS, shadcn/ui, Clerk, Supabase, and Vercel AI—to deliver a secure, scalable, and user-friendly digital membership portal. Key highlights:

- **Security-First:** Clerk authentication + Supabase RLS ensure only authorized users access premium content.
- **Performance & SEO:** Server components and code splitting keep load times low and search engine friendly.
- **Developer Experience:** A clear folder structure, TypeScript safety, and utility-first styling speed up feature development.
- **Extensibility:** You can easily add new pages (products, courses), integrate payment webhooks, and build advanced AI features using the Vercel AI SDK.

By following these guidelines, you’ll maintain consistency, performance, and security as your membership platform grows.