# Backend Structure Document

## 1. Backend Architecture

The Koperasi management system is built on the Laravel framework, following the Model-View-Controller (MVC) pattern. This clear separation of responsibilities keeps the code organized and easy to maintain.

- **Framework**: Laravel (PHP 8+) with MVC structure.
- **Routing & Views**: Laravel’s native routing in `web.php` and `api.php`, paired with Inertia.js (React) or Blade templates/Livewire for rendering.
- **Business Logic**: Controllers handle HTTP requests and responses; complex operations (like financial report generation) live in dedicated Service classes.
- **Data Access**: Eloquent ORM provides an expressive way to define models and relationships.

How this supports key goals:

- **Scalability**: Stateless controllers and separate database server let you scale the web tier horizontally behind a load balancer.
- **Maintainability**: MVC and service classes keep code modular. You can update one part (e.g., report logic) without touching others.
- **Performance**: Caching layers and database indexes ensure quick response times for frequent operations (e.g., loading the dashboard).

## 2. Database Management

We use a relational database for reliable, transactional data storage. Laravel’s database layer includes:

- **Database Technologies**:
  - PostgreSQL (preferred) or MySQL.
  - Redis for caching and session storage.
- **Data Modeling**:
  - Tables defined via migrations, version controlled in code.
  - Eloquent models map tables to PHP classes, defining relationships (one-to-many, many-to-many).
- **Data Practices**:
  - ACID transactions ensure consistency when creating linked records (e.g., transactions + cashflow entries).
  - Daily backups and point-in-time restores for disaster recovery.
  - Use of environment variables (`.env`) to secure database credentials.

## 3. Database Schema

Below is a human-readable overview followed by SQL definitions for an SQL database (PostgreSQL).  

### Human-Readable Schema Overview

- **users**: Basic authentication data (email, password, role linkage).
- **member_profiles**: Extended member info (name, address, Koperasi ID).
- **products**: Items available for sale or purchase (name, price, stock).
- **transactions**: Records each sale or purchase (type, payment method, total amount, member reference).
- **transaction_items**: Line items linking products to transactions (quantity, unit price).
- **cashflow_entries**: Ledger capturing every money movement (amount, date, related transaction).
- **roles** & **permissions**: RBAC tables (using spatie/laravel-permission).

### SQL Schema (PostgreSQL)
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE member_profiles (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  full_name VARCHAR(255) NOT NULL,
  address TEXT,
  koperasi_id VARCHAR(50) UNIQUE NOT NULL,
  phone VARCHAR(20),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price NUMERIC(12,2) NOT NULL,
  stock INT DEFAULT 0,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE transactions (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  type VARCHAR(20) NOT NULL,            -- 'sale' or 'purchase'
  payment_method VARCHAR(20) NOT NULL,  -- 'cash' or 'credit'
  total_amount NUMERIC(12,2) NOT NULL,
  transaction_date TIMESTAMP NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE transaction_items (
  id SERIAL PRIMARY KEY,
  transaction_id INT REFERENCES transactions(id) ON DELETE CASCADE,
  product_id INT REFERENCES products(id),
  quantity INT NOT NULL,
  unit_price NUMERIC(12,2) NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE cashflow_entries (
  id SERIAL PRIMARY KEY,
  transaction_id INT REFERENCES transactions(id),
  amount NUMERIC(12,2) NOT NULL,
  entry_type VARCHAR(10) NOT NULL,  -- 'in' or 'out'
  entry_date TIMESTAMP NOT NULL,
  description TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- RBAC tables (spatie/laravel-permission)
CREATE TABLE roles (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  guard_name VARCHAR(50) NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE permissions (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  guard_name VARCHAR(50) NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE model_has_permissions (
  permission_id INT REFERENCES permissions(id) ON DELETE CASCADE,
  model_type VARCHAR(50) NOT NULL,
  model_id INT NOT NULL,
  PRIMARY KEY(permission_id, model_id, model_type)
);

CREATE TABLE model_has_roles (
  role_id INT REFERENCES roles(id) ON DELETE CASCADE,
  model_type VARCHAR(50) NOT NULL,
  model_id INT NOT NULL,
  PRIMARY KEY(role_id, model_id, model_type)
);

CREATE TABLE role_has_permissions (
  role_id INT REFERENCES roles(id) ON DELETE CASCADE,
  permission_id INT REFERENCES permissions(id) ON DELETE CASCADE,
  PRIMARY KEY(role_id, permission_id)
);
```  

## 4. API Design and Endpoints

The system exposes RESTful endpoints to power the frontend. Key routes include:

Authentication (via Laravel Sanctum or Jetstream):
- POST `/api/register` — Create a new member account.
- POST `/api/login` — Authenticate and receive an access token.
- POST `/api/logout` — Revoke the current token.

Dashboard:
- GET `/api/dashboard` — Summary data (totals, alerts).

Transactions:
- GET `/api/transactions` — List all transactions (filter by type).
- POST `/api/transactions` — Create a sale or purchase record.
- GET `/api/transactions/{id}` — Retrieve details of one transaction.

Products & Members:
- GET `/api/products` — List available products.
- GET `/api/members` — List Koperasi members.

Cashflow:
- GET `/api/cashflow` — Ledger entries overview.

Reports:
- GET `/api/reports/cashflow` — Cash Flow Statement.
- GET `/api/reports/profit-loss` — Income Statement.
- GET `/api/reports/balance-sheet` — Balance Sheet.
- GET `/api/reports/shu` — SHU Distribution Report.

All endpoints require authentication and appropriate permissions enforced via middleware or policies. Responses follow JSON API conventions for consistent data structures.

## 5. Hosting Solutions

Local Development:
- **Laravel Sail** provides a Docker-based environment containing PHP, MySQL/PostgreSQL, and Redis.

Production Environment (example on AWS):
- **Compute**: AWS Elastic Beanstalk or Amazon ECS (Docker containers).
- **Database**: Amazon RDS for PostgreSQL (managed, automated backups).
- **File Storage**: Amazon S3 for user-uploaded assets and report exports.
- **Cost & Reliability**:
  - Managed services remove most maintenance overhead.
  - Auto-scaling groups adjust web capacity to traffic spikes.
  - Pay-as-you-go pricing keeps costs under control.

## 6. Infrastructure Components

- **Load Balancer**: AWS ALB (or Nginx) distributes requests across multiple application instances.
- **Caching**: Redis for:
  - Application caching (configuration, query results).
  - Session storage.
- **Queue System**: Laravel Horizon on Redis to process long-running jobs (e.g., report generation).
- **CDN**: Amazon CloudFront or similar to serve static assets (CSS, JS, images) closer to users.
- **SSL/TLS**: Managed certificates (AWS Certificate Manager) for secure HTTPS.

Together, these components ensure fast, consistent performance and high availability.

## 7. Security Measures

- **Authentication & Authorization**:
  - Laravel Sanctum or Jetstream for session/API token management.
  - Role-based access control via spatie/laravel-permission.
- **Data Protection**:
  - Passwords hashed with Bcrypt/Argon2.
  - HTTPS enforced everywhere.
  - Database credentials and API keys kept in `.env` (never in code).
- **Input Validation**:
  - Laravel’s Validator ensures required fields, data types, and ranges.
- **Vulnerability Defenses**:
  - CSRF protection on forms.
  - XSS sanitization in views.
  - SQL injection prevented by Eloquent parameter binding.
- **Audit Trails**:
  - Logs for authentication events, transactions, and errors.

## 8. Monitoring and Maintenance

- **Logging**:
  - Laravel’s Monolog integration with daily rotating files or CloudWatch.
- **Application Monitoring**:
  - Laravel Telescope for debugging in non-production.
  - Third-party APM (New Relic, Datadog) for performance metrics.
- **Error Tracking**: Sentry or Bugsnag for real-time error alerts.
- **Backups & Migrations**:
  - Automated database backups with point-in-time recovery.
  - Versioned migrations ensure consistent schema updates.
- **CI/CD**:
  - GitHub Actions or GitLab CI for running tests and deploying to staging/production.

## 9. Conclusion and Overall Backend Summary

This backend structure combines Laravel’s robust MVC framework, a relational database with Eloquent, and modern infrastructure practices to deliver a scalable, maintainable, and secure Koperasi management system. Key strengths include:

- Clear separation of concerns with controllers, service classes, and views.
- A well-defined database schema and ORM models.
- RESTful APIs secured by token-based auth and RBAC.
- Production-grade hosting with auto-scaling, managed databases, and caching.
- Comprehensive security, monitoring, and maintenance workflows.

Together, these components align seamlessly with the project’s goals—enabling Koperasi members to manage transactions, track cashflow, and generate critical financial reports with confidence and ease.