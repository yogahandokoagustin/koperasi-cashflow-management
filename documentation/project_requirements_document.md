# Project Requirements Document (PRD)

## 1. Project Overview
This project is a web-based cooperative (Koperasi) management system built on Laravel. It provides a secure, member-only environment where registered cooperative members and administrators can record and manage all financial activities—sales, purchases, cash and credit transactions—while automatically logging every event in a centralized cashflow ledger. Beyond basic transaction handling, the system generates key financial statements (Cash Flow, Income Statement, Balance Sheet, and SHU Distribution) on demand, helping cooperative leaders stay on top of their finances.

We are building this system to replace manual spreadsheets and fragmented tools with a single, reliable platform tailored for cooperatives. Our goals are clear: protect data with strong authentication and role-based access control, streamline daily transaction work for members and cashiers, and deliver accurate, real-time financial reporting. Success will be measured by system stability, data accuracy, ease of use for non-technical staff, and timely generation of financial reports.

---

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1.0)**
- **User Authentication & Authorization**: Member registration, login, password reset, role-based access (Admin, Cashier, Member).
- **Transaction Modules**: CRUD interfaces for Sales and Purchases with cash/credit options.
- **Cashflow Ledger**: Automated logging of every financial event with timestamp, member ID, amount, payment method.
- **Financial Reporting**: On-demand generation of:
  - Laporan Arus Kas (Cash Flow Statement)
  - Laporan Laba Rugi (Income Statement)
  - Neraca (Balance Sheet)
  - Laporan Pembagian Sisa Hasil Usaha (SHU Distribution)
- **Role-Based Access Control**: Admin can manage users, roles, and permissions; cashiers can create transactions; members can view their own transactions and reports.
- **Responsive UI**: Built with Tailwind CSS, Shadcn/ui components, delivered via Inertia.js.
- **Database & APIs**: Eloquent ORM models, migrations, RESTful API endpoints for frontend interactions.
- **Local Development Environment**: Dockerized setup with Laravel Sail.
- **Basic Logging & Error Handling**: Laravel logging for transactions and system errors; user-friendly validation messages.

**Out-of-Scope (Planned for Later Phases)**
- Mobile app (iOS/Android).
- Third-party payment gateway integration.
- Offline mode or local sync.
- Multi-currency and exchange rate management.
- Advanced notification system (email/SMS).
- Data import/export (CSV, Excel) and PDF generation.
- Audit trail downgrade or rollback features.
- Multi-branch or multi-tenant support.

---

## 3. User Flow
When a user visits the site, they land on a login page. New members can register, providing basic details and waiting for Admin approval. Once credentials are validated, they enter the dashboard—a consistent layout with a left-hand navigation sidebar and a main content area. The sidebar lists modules: Dashboard (summary), Sales, Purchases, Cashflow, Reports, and (for Admins) User Management.

From the dashboard, a member or cashier selects “New Sale” or “New Purchase,” which opens a form built with Shadcn/ui components. They pick a member account, add products or services line by line, choose payment type (cash/credit), and submit. Behind the scenes, the system validates input, creates transaction records, updates the cashflow ledger, and returns success or error feedback. Administrators can click “User Management,” adjust roles/permissions, or reset passwords. Anyone can view or filter transaction lists and click “Reports” to generate financial statements by date range.

---

## 4. Core Features
- **Authentication & Authorization**
  - Member registration, login, email-based password reset.
  - Role-Based Access Control (Admin, Cashier, Member) via spatie/laravel-permission.
- **Sales & Purchase Management**
  - Create, read, update, delete transactions.
  - Support for cash and credit payment methods.
  - Line items with quantity, price, and automatically calculated totals.
- **Cashflow Ledger**
  - Auto-generated entries for every transaction.
  - Fields: timestamp, user ID, transaction ID, amount, type (in/out), payment method.
  - Searchable and paginated listing.
- **Financial Reporting**
  - Cash Flow Statement (cash inflows/outflows).
  - Income Statement (revenue, cost of sales, net income).
  - Balance Sheet (assets, liabilities, equity).
  - SHU Distribution Report (profit sharing calculations).
- **User Management**
  - Admin interface for creating/editing users and assigning roles.
  - Secure password handling and reset functionality.
- **Frontend UI**
  - Responsive design using Tailwind CSS and Shadcn/ui.
  - Theming support (light/dark mode).
  - Interactive data tables with sorting and filtering.
- **APIs & Controllers**
  - RESTful endpoints for each module.
  - Controllers with input validation and error handling.
- **Logging & Audit**
  - Laravel logging for critical events.
  - Validation errors surfaced clearly to the user.

---

## 5. Tech Stack & Tools
- **Backend**: Laravel 10+, PHP 8+
- **Frontend**: Inertia.js + React (or Vue) + Shadcn/ui components + Tailwind CSS
- **Database**: PostgreSQL or MySQL (configurable via .env)
- **ORM**: Eloquent (Laravel’s built-in ORM)
- **Auth**: Laravel Breeze or Jetstream with sanctum for session management
- **RBAC**: spatie/laravel-permission package
- **Dev Environment**: Docker with Laravel Sail
- **Asset Bundler**: Vite
- **Testing**: PHPUnit or Pest for unit and feature tests
- **Logging**: Monolog (Laravel’s default logger)
- **Version Control**: Git

---

## 6. Non-Functional Requirements
- **Performance**: Page load times under 2 seconds; report generation under 3 seconds for up to 10,000 records.
- **Security**:
  - CSRF and XSS protection (Laravel built-in middleware).
  - Input validation and sanitization on every request.
  - HTTPS enforcement in production.
  - Role-based access checks for all sensitive routes.
- **Scalability**: Designed to handle up to 5,000 members and 100 transactions per hour without major refactoring.
- **Usability**: Responsive design supporting desktop, tablet, and mobile browsers; WCAG AA accessibility guidelines.
- **Maintainability**: PSR-12 coding standards, docblocks on public classes/methods, 80%+ code coverage via tests.

---

## 7. Constraints & Assumptions
- **Laravel Ecosystem**: Team is familiar with Laravel and Inertia.js.
- **Infrastructure**: Must run on Docker with Sail locally; production target is a Linux server with PHP-FPM.
- **Database Choice**: Default to PostgreSQL but able to switch to MySQL via config.
- **No Legacy Integration**: No existing system to integrate with—data migration will be manual if needed.
- **Feature Flags**: None in version 1.0; toggles for credit-sales or advanced reports planned for later.

---

## 8. Known Issues & Potential Pitfalls
- **Large Report Queries**: Generating financial statements on large data sets can cause slow queries or timeouts. Mitigation: use database indexes, eager loading, chunked queries, or simple caching layers.
- **RBAC Complexity**: Over-permission can become confusing. Mitigation: adopt `spatie/laravel-permission` conventions, seed default roles/permissions, document every ability.
- **N+1 Queries**: Risk in data tables and reports. Mitigation: always use Eloquent `with()` to eager-load relations.
- **Asset Caching**: Vite/HMR can produce stale front-end assets. Mitigation: clear Vite cache and run full build in CI/CD.
- **Validation Boundary Cases**: Financial data needs strict numeric validation (e.g., no negative amounts). Mitigation: implement custom validation rules and extensive unit tests.

---

**This PRD is the single source of truth for the AI and development team.** It defines what to build, what to leave for later, how users will interact, and the technical guardrails for a successful Laravel-based Koperasi management system.