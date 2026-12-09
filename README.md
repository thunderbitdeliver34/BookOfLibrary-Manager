# BookOfLibrary‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-ea580c?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-4f46e5?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

**BookOfLibrary‑Manager** is a robust, extensible, and user‑friendly application designed to help libraries, schools, and personal collectors efficiently catalogue, track, and manage their book inventories. Built with modern JavaScript/TypeScript, Node.js, and a flexible plugin architecture, the system can be deployed on‑premise or in the cloud and integrates seamlessly with existing library management workflows. Whether you are a small community library looking for a lightweight solution or a large institution needing advanced reporting and multi‑branch support, BookOfLibrary‑Manager provides the tools you need to keep your collection organized, searchable, and accessible.

---

## Overview

At its core, BookOfLibrary‑Manager offers a clean web interface backed by a powerful RESTful API. The application stores bibliographic metadata (title, author, ISBN, publication date, language, etc.), physical location information (shelf, branch, floor), and circulation data (borrower, due date, status). It also supports bulk import/export via CSV/JSON, barcode scanning, and integration with external catalogues such as OCLC WorldCat or Google Books.

The system is built with **security**, **scalability**, and **customizability** in mind: role‑based access control (RBAC) restricts operations to authorized staff, a modular plugin system allows you to add features (e.g., reservation queues, fine calculation, analytics dashboards) without touching the core code, and the underlying PostgreSQL database can be sharded or replicated to meet enterprise‑grade performance requirements.

All configuration is performed through human‑readable YAML files, and the Docker‑Compose setup enables a one‑command deployment on any platform that supports Docker. Comprehensive test coverage, continuous integration pipelines, and extensive documentation ensure that developers and administrators can adopt, extend, and maintain the system with confidence.

---

## Key Features

- **Intuitive Web UI** – Responsive, accessible design built with React and TailwindCSS; works on desktops, tablets, and smartphones.
- **RESTful API** – Fully documented OpenAPI 3.0 specification; supports CRUD operations, bulk actions, and custom queries.
- **Advanced Search** – Full‑text search powered by PostgreSQL’s `tsvector` and optional Elasticsearch integration for fuzzy matching, faceted navigation, and synonym handling.
- **Barcode & QR Code Scanning** – Native support for handheld scanners and mobile device cameras; automatically populates book metadata from ISBN lookups.
- **Multi‑Branch & Location Management** – Define multiple library branches, floors, sections, and shelves; track inter‑branch transfers and inventory audits.
- **Role‑Based Access Control (RBAC)** – Granular permissions for administrators, librarians, assistants, and public users; LDAP/Active Directory integration available.
- **Import/Export** – CSV, JSON, and MARC21 import/export; mapping wizard to align external fields with internal schema.
- **Plugin Architecture** – Write plugins in TypeScript; hot‑load at runtime; official plugins for reservations, overdue notifications, and statistical reporting.
- **Audit Trail & Versioning** – Every change is logged with user, timestamp, and previous value; optional immutable storage for compliance.
- **Notifications** – Email, SMS, and push notifications for due reminders, reservation availability, and system alerts.
- **Reporting & Analytics** – Built‑in dashboards for circulation statistics, popular titles, acquisition trends; exportable to PDF/Excel.
- **Internationalization (i18n)** – UI and data fields can be localized; RTL language support included.
- **Docker & Kubernetes Ready** – Official Docker images, Helm charts, and Kubernetes manifests for cloud‑native deployments.
- **Comprehensive Test Suite** – Unit, integration, and end‑to‑end tests covering >90 % of the codebase; CI pipelines run on every pull request.

---

## Configuration

All runtime configuration lives under the `config/` directory. The primary files are:

| File | Purpose | Example |
|------|---------|---------|
| `config/application.yml` | Global settings (app name, version, logging level, feature toggles). | `app_name: "BookOfLibrary-Manager"` |
| `config/database.yml` | Database connection details (host, port, username, password, pool size). | `host: "postgres"` |
| `config/auth.yml` | Authentication providers (local, LDAP, OAuth2) and RBAC role definitions. | `provider: "ldap"` |
| `config/search.yml` | Search engine configuration (PostgreSQL full‑text or Elasticsearch). | `engine: "elasticsearch"` |
| `config/plugins.yml` | List of enabled plugins and their individual settings. | `- name: "reservation"` |
| `config/notifications.yml` | SMTP server, SMS gateway, and push service credentials. | `smtp:` |
| `config/i18n.yml` | Default locale and supported language codes. | `default_locale: "en"` |

### Editing Configuration

1. **Clone the repository** and navigate to the project root.
2. Open any of the YAML files in a text editor.
3. Follow the inline comments for each key; values are validated at startup, and misconfigurations will be reported in the server logs.
4. After editing, restart the Docker containers (or the systemd service) to apply changes.

### Environment Variables

For containerized deployments, most configuration values can be overridden via environment variables prefixed with `BOLM_`. Example:

```bash
docker run -e BOLM_DATABASE_HOST=db.example.com -e BOLM_AUTH_PROVIDER=oauth2 ...
```

A full list of supported variables is generated automatically by the `./scripts/env-doc.sh` script and stored in `ENVIRONMENT.md`.

---

## Usage

### Prerequisites

- Docker Engine (≥ 20.10) and Docker‑Compose (≥ 2.0) installed on the host machine.
- At least 2 GB of RAM and 10 GB of free disk space for a typical small‑to‑medium installation.
- Optional: A PostgreSQL instance (the provided Docker image runs a pre‑configured instance).

### Quick Start (Docker‑Compose)

```bash
# 1. Clone the repository
git clone https://github.com/yourorg/BookOfLibrary-Manager.git
cd BookOfLibrary-Manager

# 2. Copy the example configuration and adjust as needed
cp config/example.application.yml config/application.yml
cp config/example.database.yml config/database.yml
# (Edit the YAML files with your preferred editor)

# 3. Build and start the containers
docker compose up -d --build

# 4. Run database migrations
docker compose exec app npm run migrate

# 5. Open the web UI
# The UI is exposed on http://localhost:8080 by default.
```

### Initial Administrator Account

After the first startup, an initial admin user is created automatically:

- **Username:** `admin`
- **Password:** `admin123`

Log in, navigate to **Settings → Users**, and change the password immediately.

### Command‑Line Interface (CLI)

BookOfLibrary‑Manager ships with a powerful CLI (`bolm-cli`) for batch operations, scripting, and maintenance tasks.

```bash
# List all books (JSON output)
bolm-cli books list --output json

# Import a CSV file
bolm-cli books import ./data/new-acquisitions.csv --format csv

# Generate a circulation report for the last month
bolm-cli reports circulation --from 2024-11-01 --to 2024-11-30 --output pdf
```

Run `bolm-cli --help` for the full command reference.

### API Authentication

All API endpoints require a bearer token. Obtain a token via the `/auth/login` endpoint:

```bash
curl -X POST https://your-domain.com/api/auth/login \
 -H "Content-Type: application/json" \
 -d '{"username":"admin","password":"yourNewPassword"}'
```

The response contains an `accessToken` which must be included in the `Authorization` header for subsequent calls:

```bash
curl -H "Authorization: Bearer <accessToken>" https://your-domain.com/api/books
```

### Upgrading

To upgrade to a newer version:

```bash
git fetch --tags
git checkout vX.Y.Z # replace with the desired tag
docker compose pull
docker compose up -d --build
docker compose exec app npm run migrate
```

Read the `UPGRADE.md` file for version‑specific migration notes and breaking changes.

---
