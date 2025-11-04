# Frontend Guideline Document

This document outlines the frontend setup for the Koperasi Cashflow Management System. It covers our overall architecture, guiding design principles, styling and theming approach, component structure, state management, routing, performance optimizations, testing strategies, and a final summary.

---

## 1. Frontend Architecture

**Frameworks & Libraries**

- **Laravel + Inertia.js + React**  
  We use Laravel as our backend framework. Inertia.js acts as a bridge to build a single-page app using familiar React components. Routing and controllers stay in Laravel, while pages render via React.
- **Tailwind CSS & Shadcn/ui**  
  Tailwind provides utility-first styling, and Shadcn/ui offers a library of prebuilt React components (forms, tables, modals) that follow modern design patterns.
- **Vite**  
  Our build tool of choice, replacing Laravel Mix, for fast module bundling, hot module replacement (HMR), and asset optimizations in development and production.
- **Laravel Sail (Docker)**  
  A Docker-based local dev environment ensuring consistency across machines.

**Scalability, Maintainability & Performance**

- **Component-Based Structure** lets us build self-contained, reusable pieces (buttons, cards, forms). Splitting features into small components speeds up development, makes testing easier, and simplifies ongoing maintenance.
- **Inertia + React** decouples the frontend from backend routing while sharing Laravel’s controllers. This keeps server-side logic organized and your React app lean.
- **Vite & Tailwind** keep bundle sizes small and builds fast. Tree-shaking and purge rules remove unused CSS, improving load times.

---

## 2. Design Principles

1. **Usability**  
   - Keep interfaces simple and intuitive. Each screen guides the user to complete one primary task (e.g., recording a sale or viewing a report).
   - Provide clear form labels, inline validation messages, and consistent button placements.
2. **Accessibility**  
   - Use semantic HTML elements ( `<button>`, `<nav>`, `<header>` ).
   - Ensure color contrast meets WCAG AA standards (at least 4.5:1 for text).
   - Add `aria-` attributes where needed (e.g., `aria-invalid` on errors, `role="dialog"` on modals).
3. **Responsiveness**  
   - The layout adjusts from mobile to desktop using Tailwind’s responsive utilities (`sm:`, `md:`, `lg:`).
   - Navigation collapses into a hamburger menu on small screens.
4. **Consistency**  
   - Reuse Shadcn/ui components to keep look and feel uniform.
   - Follow a common spacing scale (e.g., 4px, 8px, 16px) across margins, paddings, and font sizes.

---

## 3. Styling and Theming

**Approach & Methodology**

- We use **Tailwind CSS** (utility-first) without additional CSS frameworks. This keeps class names explicit and eliminates unused rules at build time.
- Component-level styling is kept in React files via Tailwind classes or Shadcn/ui component props.

**Theming**

- Light/dark mode is built in. A React context (`ThemeContext`) toggles a `dark` class on `<html>`.
- Colors and theme tokens live in `tailwind.config.js` under `theme.extend.colors` for easy adjustments.

**Visual Style**

- Modern, flat design with subtle glassmorphism for cards and modals (semi-transparent backgrounds, light shadows).
- Minimalistic icons (using Heroicons).

**Color Palette**

| Name           | Hex Code  | Usage                             |
| -------------- | --------- | --------------------------------- |
| Primary Blue   | #2563EB   | Buttons, links, active states     |
| Secondary Teal | #14B8A6   | Highlights, badges                |
| Success Green  | #10B981   | Success messages, status indicators |
| Warning Orange | #F59E0B   | Warnings, alerts                  |
| Error Red      | #EF4444   | Error messages, critical buttons  |
| Neutral Gray   | #F3F4F6   | Backgrounds                       |
| Dark Gray      | #1F2937   | Text on light, dark backgrounds   |

**Font**

- **Primary:** Inter (sans-serif)  
- **Secondary:** Poppins (for headings only)

Fonts are imported via Google Fonts in the main layout file.

---

## 4. Component Structure

**Organization**

```
resources/js/
├─ Components/        # Reusable UI pieces (Button.jsx, DataTable.jsx)
├─ Pages/             # Inertia pages (Dashboard.jsx, Sales.jsx)
├─ Layouts/           # AppLayout.jsx, AuthLayout.jsx
├─ Context/           # ThemeContext, AuthContext
└─ App.jsx            # Inertia app setup
```

**Reusability & Consistency**

- Each component lives in its own folder if it includes styles or subcomponents:  
  `Components/Modal/Modal.jsx` + `Components/Modal/modal.css` (if needed).
- Naming convention: PascalCase for components, camelCase for hooks.

**Benefits of Component-Based Architecture**

- **Isolation:** Bugs stay within a component and don’t ripple across the app.
- **Testability:** You can write unit tests for each component in isolation.
- **Scalability:** New features often mean new small components, not monolithic pages.

---

## 5. State Management

**Server State**

- We use **Inertia.js** to fetch data. Props sent from Laravel controllers become React props in pages. This keeps data fetching straightforward and tied to server routes.

**Client State**

- **Theme Toggle:** Managed via React Context (`ThemeContext`).
- **Temporary UI State:** Local component state with `useState` or `useReducer` (e.g., modal open/close, form inputs).

**When to Introduce Advanced Tools**

- If caching or background refetch is needed, consider **React Query**.
- For complex global state beyond theme (e.g., multi-step wizards), you can add **Zustand** or **Jotai**.

---

## 6. Routing and Navigation

- **Laravel Routes** in `routes/web.php` define pages (dashboard, sales, purchases, reports). Protected routes use the `auth` middleware.
- **Inertia Links**  
  Use `<Link href="/sales/new">Create Sale</Link>` from `@inertiajs/inertia-react`. Inertia intercepts clicks, fetches the next page JSON, and swaps components without a full reload.
- **Nested Layouts**  
  Pages mount inside `AppLayout.jsx`, which includes the sidebar, header, and theme toggle. Login and registration pages use `AuthLayout.jsx`.

---

## 7. Performance Optimization

1. **Code Splitting & Lazy Loading**  
   - React’s `lazy()` and `Suspense` to load heavy components (e.g., Reports charts) on demand.
2. **Purge Unused CSS**  
   - Tailwind’s purge config removes unused classes automatically in production.
3. **Asset Optimization**  
   - Compress images and use modern formats (WebP).
   - Cache static assets via long-lived headers.
4. **Minification & Tree-Shaking**  
   - Vite handles JS/CSS minification and removes dead code.
5. **Server-Side Rendering (SSR)**  
   - Inertia delivers server-rendered HTML for initial load, improving first-paint performance.

---

## 8. Testing and Quality Assurance

**Unit & Integration Tests**

- **Jest** + **React Testing Library**  
  Test individual components for logic, markup, and interactions. Example: form validation, button clicks.

**End-to-End Tests**

- **Cypress**  
  Automate critical user flows: login, create a sale, view report, toggle theme.

**Linting & Formatting**

- **ESLint** (with Airbnb or custom rules) for code consistency.
- **Prettier** for automatic code formatting.

**Continuous Integration**

- Use GitHub Actions to run lint, tests, and build on each pull request.

---

## 9. Conclusion and Overall Frontend Summary

This guideline ensures our frontend is:

- **Modular & Maintainable:** Clear separation between UI, logic, and data.
- **User-Friendly:** Simple flows, accessible interfaces, and responsive design.
- **Performant:** Fast load times, optimized assets, and server-rendered pages.
- **Consistent & Scalable:** Unified styling with Tailwind, reusable Shadcn/ui components, and a component-driven structure.

By following these principles, we build a robust Koperasi management frontend that meets user needs, supports future growth, and keeps development enjoyable.

---

Thank you for reviewing these frontend guidelines. Let’s use this blueprint to deliver a reliable, user-focused application that helps your cooperative run smoothly and transparently.