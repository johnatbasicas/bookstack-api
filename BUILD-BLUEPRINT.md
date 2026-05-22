# BUILD-BLUEPRINT — bookstack-api

**Last updated:** 2026-04-29
**Repo:** BookStackApp/BookStack (upstream) + ALAI local instance
**Local path:** `/Users/makinja/projects/bookstack-api`
**Production URL:** https://docs.basicconsulting.no
**Status:** Active — ALAI knowledge base

---

## 1. System Purpose

BookStack is ALAI's central knowledge management platform, serving as the institutional memory and documentation hub for all 13 company entities and 20+ active projects. It stores:

- Project runbooks and operational procedures
- Architecture decision records (ADRs)
- Client contract summaries and communication logs
- Agent skill documentation and training materials
- System configurations and deployment guides

This instance runs a self-hosted BookStack installation (Laravel-based open-source wiki) deployed on an Azure VM. Local development uses Docker Compose for isolated testing.

---

## 2. Architecture Diagram

```mermaid
graph LR
    A[Browser] -->|HTTPS| B[Azure VM<br/>docs.basicconsulting.no]
    B -->|Laravel App| C[BookStack PHP]
    C -->|Read/Write| D[MySQL 8.4]
    C -->|File Storage| E[Filesystem<br/>/storage/uploads]
    
    F[Local Dev] -->|localhost:8080| G[Docker Compose]
    G -->|app container| H[BookStack PHP]
    G -->|db container| I[MySQL 8.4]
    G -->|mailhog| J[Email Testing]
    
    K[API Client] -->|POST /api/pages| B
    K -->|Authorization: Token XXX| B
    
    style B fill:#4A90E2,color:#fff
    style G fill:#7ED321,color:#fff
```

**Data flow:**
1. User creates/edits page via web UI → Laravel controller → MySQL write → filesystem upload (images/attachments)
2. API automation (e.g., Skillforge agent) → POST to `/api/pages` with token → MySQL insert → return page ID
3. Search queries → Laravel → MySQL fulltext index → results ranked by relevance

---

## 3. Tech Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| **Language** | PHP | 8.2+ | Minimum version per composer.json |
| **Framework** | Laravel | 12.26.4+ | Framework for MVC, routing, ORM |
| **Database** | MySQL | 8.4 | Production + dev. NO PostgreSQL support. |
| **Runtime (local)** | Docker Compose | - | Dev environment only. 3 containers: app, db, mailhog. |
| **Runtime (prod)** | Azure VM | - | ALAI does NOT manage this VM directly. Hosted by Azure IaaS. |
| **Frontend** | Blade templates | - | Laravel templating. Assets in `resources/`, compiled to `public/dist`. |
| **Build tools** | Sass, esbuild | - | CSS via Sass. JS via esbuild (see package.json scripts). |
| **Editor** | TinyMCE + Lexical | - | WYSIWYG page editing. TinyMCE legacy, Lexical modern. |
| **Auth** | Laravel auth + SAML | - | Local users, LDAP, SAML SSO, OAuth (Google, Azure, etc.). |
| **API** | BookStack REST API | - | `/api/` routes. Token-based. Docs: https://demo.bookstackapp.com/api/docs |

---

## 4. Build Commands

### Local Development Setup (Docker)

```bash
cd /Users/makinja/projects/bookstack-api

# Start all containers (MySQL + BookStack + MailHog)
docker-compose up -d

# Wait for MySQL to initialize (~10 seconds first run)
sleep 10

# Install PHP dependencies (Composer)
docker-compose exec app composer install

# Install JS dependencies (npm)
docker-compose exec node npm install

# Run Laravel migrations
docker-compose exec app php artisan migrate --force

# Build frontend assets (CSS + JS)
docker-compose exec node npm run build

# Access at http://localhost:8080
# Default admin: admin@admin.com / password (change on first login)
```

### Watch Mode (Live Reload)

```bash
# Terminal 1: CSS watch
docker-compose exec node npm run build:css:watch

# Terminal 2: JS watch
docker-compose exec node npm run build:js:watch
```

### Production Build (Azure VM)

**Note:** ALAI does NOT directly manage production builds. Azure VM is maintained externally. If SSH access is available:

```bash
ssh bookstack@docs.basicconsulting.no

cd /var/www/bookstack

# Pull latest code
git pull origin release  # BookStack uses 'release' branch for stable

# Install dependencies
composer install --no-dev --optimize-autoloader

# Build assets
npm run production

# Clear cache
php artisan cache:clear
php artisan config:cache
php artisan route:cache

# Run migrations (if schema changed)
php artisan migrate --force

# Restart PHP-FPM (if needed)
sudo systemctl restart php8.2-fpm
```

---

## 5. Deploy Mechanism

### Local Dev
- **Trigger:** `docker-compose up` from local machine
- **Scope:** Localhost only, port 8080
- **Data persistence:** MySQL volume `db:/var/lib/mysql`

### Production (Azure VM)
- **Platform:** Azure Virtual Machine (IaaS)
- **Deploy method:** TBD — INVESTIGATION NEEDED
  - Likely manual SSH + git pull + composer install
  - NO CI/CD pipeline observed in repo (no `.github/workflows/`, no Azure DevOps config)
  - NO Vercel/Cloudflare Pages (not a static site)
- **DNS:** docs.basicconsulting.no → Azure VM public IP
- **HTTPS:** TBD — assume Azure-managed cert or Let's Encrypt
- **Rollback:** TBD — likely git checkout to previous commit + rebuild

**INVESTIGATION NEEDED (mark for Proveo):**
- [ ] Confirm Azure VM SSH access credentials (Vaultwarden item?)
- [ ] Document current deploy script/procedure (manual or automated?)
- [ ] Verify HTTPS cert renewal mechanism
- [ ] Identify backup procedure for MySQL database

---

## 6. Dependencies

### External Services
| Service | Purpose | Credentials |
|---------|---------|-------------|
| Azure VM | Production hosting | TBD — Vaultwarden lookup required |
| MySQL 8.4 | Database | Local: `bookstack-test/bookstack-test`. Prod: TBD. |
| SMTP (optional) | Email notifications | Configured via `.env`. Local uses MailHog. |
| OAuth providers (optional) | SSO login | Google, Azure, Discord, GitLab, Okta (see composer.json socialiteproviders) |

### Secrets (Environment Variables)
Configured via `.env` file (NOT committed to git). Template: `.env.example.complete`.

**Key vars:**
- `APP_URL` — Base URL (http://localhost:8080 or https://docs.basicconsulting.no)
- `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` — MySQL connection
- `MAIL_DRIVER`, `MAIL_HOST`, `MAIL_PORT` — Email (smtp, sendmail, or log)
- `APP_KEY` — Laravel encryption key (generate: `php artisan key:generate`)

**API tokens:**
Managed in BookStack UI: Settings → Access Settings → API Tokens.
Store tokens in Vaultwarden: `~/.bw-session` → `bw get item "bookstack-api-token"`

---

## 7. Data Model Summary

BookStack's MySQL schema (simplified):

```mermaid
erDiagram
    USERS ||--o{ PAGES : creates
    USERS ||--o{ SHELVES : owns
    SHELVES ||--o{ BOOKS : contains
    BOOKS ||--o{ CHAPTERS : contains
    CHAPTERS ||--o{ PAGES : contains
    PAGES ||--o{ PAGE_REVISIONS : tracks
    PAGES ||--o{ ATTACHMENTS : has
    PAGES ||--o{ COMMENTS : receives
    
    USERS {
        int id PK
        string email
        string name
        timestamp created_at
    }
    
    SHELVES {
        int id PK
        string name
        string slug
    }
    
    BOOKS {
        int id PK
        string name
        string slug
    }
    
    CHAPTERS {
        int id PK
        int book_id FK
        string name
    }
    
    PAGES {
        int id PK
        int book_id FK
        int chapter_id FK
        string name
        text html
        text markdown
        timestamp updated_at
    }
```

**Hierarchy:** Shelves → Books → Chapters → Pages (4 levels).
- **Shelves:** Top-level grouping (e.g., "ALAI Projects", "Client Docs").
- **Books:** Mid-level (e.g., "Drop Documentation", "Bilko Runbooks").
- **Chapters:** Optional subsections within a book.
- **Pages:** Individual documents (Markdown or HTML). Most granular unit.

**Search:** Fulltext index on `pages.name`, `pages.html`, `pages.markdown`. Weighted by page rank.

---

## 8. Integration Points

### Inbound (What Calls BookStack)
| Caller | Method | Purpose |
|--------|--------|---------|
| Skillforge agent | POST `/api/pages` | Create runbooks/docs programmatically |
| John orchestrator | GET `/api/search` | Query knowledge base for context |
| Web browsers | HTTPS UI | Human-driven doc editing |

### Outbound (What BookStack Calls)
| Target | Method | Purpose |
|--------|--------|---------|
| OAuth providers | OAuth 2.0 flow | SSO authentication |
| SMTP server | SMTP | Email notifications (page updates, comments) |
| Filesystem | Local FS | Store uploaded images/attachments in `/storage/uploads` |

### API Routes (Selected)
```
GET  /api/docs                 # OpenAPI spec
GET  /api/shelves              # List shelves
POST /api/pages                # Create page
PUT  /api/pages/{id}           # Update page
GET  /api/search?query=X       # Search all content
```

**Auth:** All API requests require header:
```
Authorization: Token xxxx:yyyy
```
Token format: `{token_id}:{token_secret}` (generated in BookStack UI).

---

## 9. Known Gotchas

### 1. Docker Entrypoint Race Condition
**Symptom:** `app` container crashes on first `docker-compose up` with "Connection refused" to MySQL.
**Cause:** App starts before MySQL finishes initialization.
**Fix:** Add `sleep 10` after `docker-compose up -d`, or use `docker-compose up --wait` (Docker Compose v2.10+).

### 2. Asset Build Path Confusion
**Symptom:** CSS/JS changes not reflected in browser after editing `resources/sass/*.scss` or `resources/js/*.js`.
**Cause:** Edited files in `public/dist/` directly instead of source files.
**Fix:** NEVER edit `public/dist/*` files. Always edit `resources/` and rebuild via `npm run build` or watch mode.

### 3. `.env` Missing on Fresh Clone
**Symptom:** Laravel crashes with "Please provide a valid app key" or database connection errors.
**Cause:** `.env` is gitignored, not present after clone.
**Fix:**
```bash
cp .env.example .env
php artisan key:generate
# Edit .env to set DB_HOST, DB_DATABASE, etc.
```

### 4. MySQL Version Incompatibility
**Symptom:** `docker-compose up` works, but Laravel migrations fail with authentication plugin errors.
**Cause:** MySQL 8.0+ uses `caching_sha2_password` by default; older Laravel expects `mysql_native_password`.
**Fix:** Already addressed in `docker-compose.yml` → MySQL 8.4 image is compatible. If issues persist, check `.env` `DB_CONNECTION=mysql` (not `pgsql`).

### 5. Production VM Access Unknown
**Symptom:** Cannot verify production deployment, rollback, or database backup procedures.
**Cause:** Azure VM credentials not documented in codebase. SSH access unclear.
**Fix:** **ESCALATE TO CEO (alem@alai.no)** for Azure VM access details. Add credentials to Vaultwarden under item `bookstack-azure-vm`.

### 6. No CI/CD Pipeline
**Symptom:** Pushing to `main` branch does not auto-deploy to production.
**Cause:** No GitHub Actions, no Azure DevOps pipelines configured.
**Fix:** Manual deploy via SSH (see Section 4). Future task: create CI/CD pipeline (MC task post-2026-05-04).

### 7. API Token Rotation Not Automated
**Symptom:** API token compromise = manual rotation via UI.
**Cause:** BookStack does not support token expiration or auto-rotation.
**Fix:** Treat API tokens as long-lived secrets. Store in Vaultwarden. Rotate manually every 90 days (add to ops calendar).

---

## 10. Sources Read

1. `/Users/makinja/projects/bookstack-api/CLAUDE.md` — Agent context file
2. `/Users/makinja/projects/bookstack-api/README.md` — Upstream BookStack project README
3. `/Users/makinja/projects/bookstack-api/package.json` — JS build scripts + dependencies
4. `/Users/makinja/projects/bookstack-api/composer.json` — PHP dependencies + Laravel version
5. `/Users/makinja/projects/bookstack-api/docker-compose.yml` — Local dev infrastructure
6. `/Users/makinja/system/specs/ALAI-PROJECT-BLUEPRINT.md` — Diátaxis structure guidance (Section 4.4)

---

## 11. TBD Items for Investigation

| Item | Owner | Priority | Deadline |
|------|-------|----------|----------|
| Azure VM SSH credentials lookup | CEO / Securion | H | 2026-05-02 |
| Production deploy procedure documentation | Proveo | M | 2026-05-10 |
| Database backup verification | Proveo | H | 2026-05-05 |
| HTTPS cert renewal mechanism | Proveo | M | 2026-05-10 |
| CI/CD pipeline design | FlowForge | L | Post-Akershus (>2026-05-04) |

---

**Document Status:** DRAFT (first-pass from code archaeology). Requires Proveo validation + CEO input on Azure VM access.
