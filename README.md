# The Dork Knight

A two-phase **Google Dorking & OSINT Document Discovery** workbench and standalone **Python 3 CLI** (`dork_knight.py`) built for authorized bug bounty research, OSINT investigations, and defensive attack-surface auditing.

```text
    _,    _   _    ,_                                      _,    _   _    ,_
 .o888P     Y8o8Y     Y888o.                          .o888P     Y8o8Y     Y888o.
 d88888      888      88888b      THE Dork KNIGHT     d88888      888      88888b
d888888b_  _d888b_  _d888888b                        d888888b_  _d888b_  _d888888b
88888888888888888888888888888   Two-Phase OSINT CLI  88888888888888888888888888888
Y8888P'Y888P'Y8P'Y888P'Y8888P                        Y8888P'Y888P'Y8P'Y888P'Y8888P
  'Y'   'Y'   '   'Y'   'Y'                            'Y'   'Y'   '   'Y'   'Y'
```

> **Disclaimer:** Use this tool strictly on domains and systems you own or have explicit written authorization to test. It is designed for defensive hygiene checks, authorized bug bounty scopes, and public OSINT discovery.

---

## Key Features

### Two-Phase Workflow (No Auto-Downloads)
- **Phase 1 — Discovery & Listing:** Build targeted Google Dork queries by domain, filetype, suite preset, exact phrase, exclusions, date window, proximity (`AROUND(N)`), and repeatable `intext:` filters. Execute searches on Google and stage discovered document URLs into a manifest (`dork_manifest.json`) without automatically downloading anything.
- **Phase 2 — Explicit Retrieval:** Review all staged URLs in the **Retrieval Queue** (or via `retrieve --list`), selectively download only the file IDs you approve, or export `dork_manifest.json` for local CLI retrieval.

### Web Workbench
- **Command Flag Builder:** Visual builder synced bidirectionally with the CLI command string (`-d`, `-f`, `-p`/`--all`, `-k`, `--exact`, multiple `--intext` / `-it`, `-e`, `--after`, `--before`, and `AROUND(N)`).
- **Interactive Command Shell:** Run `dork-knight`, `retrieve`, `help`, and `clear` directly inside the browser console.
- **Multiple `intext:` Operator Stacking:** Add and remove any number of `intext:` body-text filters in a single dork query.
- **Dork Catalog:** Searchable reference of **22 Google Search operators**, **18 filetypes** (plus `all-docs`), and **33 curated dork templates** across **12 bug bounty & OSINT suites** with audit purpose and defensive remediation guidance.
- **Retrieval Queue:** Stage URLs individually or in bulk, load sample entries to test the workflow, mark/retrieve selected documents, and export `dork_manifest.json`.
- **Built-in Exporters:** One-click download of the standalone `dork_knight.py` script or the full project `.zip` archive from the **Python CLI** tab.
- **Local Persistence:** Builder configuration and staged files are stored in browser `localStorage` (no backend database required).

### Standalone Python 3 CLI (`dork_knight.py`)
- Zero third-party dependencies (**Python 3 standard library only**).
- ANSI truecolor Batman + Google-colored **Dork** banner (supports `--no-color` and `NO_COLOR`).
- Safe download protections (HTTP/HTTPS scheme checks, filename sanitization, path traversal guard, and a 50 MB size limit per file).

---

## Included Dork Suites (12 Suites · 33 Templates)

| Flag (`-p`) | Suite | Focus |
| :--- | :--- | :--- |
| `documents` | Document & Report Discovery | PDFs, Office docs, CSV/JSON/XML/YAML datasets, internal markers, text notes |
| `directories` | Open Directory Listings | Apache, Nginx, IIS, and servlet auto-index listings |
| `api_endpoints` | API Specs & Endpoints | Swagger/OpenAPI, GraphQL playgrounds, versioned REST & WSDL routes |
| `auth_portals` | Login & Admin Portals | Sign-in gateways, administrative panels, SSO/SAML/OAuth endpoints |
| `subdomains` | Subdomain & Dev Environments | Non-`www` subdomains, staging, dev, QA, UAT, and sandbox hosts |
| `cloud_storage` | Cloud Storage & Buckets | Public AWS S3, GCS, Azure Blob, DO Spaces, and cloud share references |
| `parameters` | URL Parameters & Routes | Redirect, file/template, ID, search, and callback parameters |
| `config_audit` | Config, Backup & Log Audits | Defensive hygiene checks for dotfiles, backups, SQL dumps, logs, and diagnostics |
| `errors` | Error & Stack Trace Audits | Database/SQL warnings and verbose framework tracebacks |
| `code_leaks` | External Repo & Paste Mentions | Public GitHub/GitLab/Bitbucket repos, paste sites, and project boards |
| `cms_stack` | CMS & Platform Fingerprints | WordPress, Jira, Confluence, Jenkins, Grafana, and Kibana portals |
| `governance` | Security & Governance Files | RFC 9116 `security.txt`, disclosure policies, `robots.txt`, and sitemaps |

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS 4
- **Icons & Fonts:** `lucide-react`, Plus Jakarta Sans, DM Sans, JetBrains Mono
- **CLI Export:** Standalone Python 3 (standard library only)

---

## Getting Started (Web Workbench)

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- `npm`

### Installation & Local Development

```bash
git clone https://github.com/<your-username>/dork_knight.git
cd dork_knight

# Install dependencies
npm install
# Note: If you encounter an esbuild/vite peer dependency conflict, use:
# npm install --legacy-peer-deps (temporary fix) 

# Start the development server
npm run dev
```

Open `http://localhost:3000` in your browser.

> If you are running on a headless Linux host (e.g., Kali Linux over SSH), forward port `3000`:
> ```bash
> ssh -L 3000:localhost:3000 user@your-host-ip
> ```

### Build & Type-Check

```bash
npm run lint     # TypeScript check (tsc --noEmit)
npm run build    # Production build to dist/
npm run preview  # Preview the production build locally
```

---

## Standalone Python CLI Usage (`dork_knight.py`)

Download `dork_knight.py` from the top bar or **Python CLI** tab in the web workbench, then run it in any terminal with Python 3:

```bash
chmod +x dork_knight.py

# Phase 1: Discovery & Listing (never auto-downloads files)
python3 dork_knight.py -d example.com -f pdf
python3 dork_knight.py -d example.com -f pdf --intext confidential --intext "internal use"
python3 dork_knight.py -d example.com -p api_endpoints --open
python3 dork_knight.py -d example.com --all
python3 dork_knight.py -d example.com -f pdf --add-url https://example.com/guide.pdf

# Optional: Stage results via Google Custom Search JSON API (for existing CSE accounts)
export GOOGLE_CSE_API_KEY="your_api_key"
export GOOGLE_CSE_CX="your_search_engine_id"
python3 dork_knight.py -d example.com -f pdf --api

# Phase 2: Inspect & Explicitly Retrieve Staged Documents
python3 dork_knight.py retrieve --list
python3 dork_knight.py retrieve --id 1,2 -o ./downloads
python3 dork_knight.py retrieve --all-docs -m dork_manifest.json
```

### CLI Reference

| Flag | Description |
| :--- | :--- |
| `-d`, `--domain` | Target domain (e.g. `example.com`) |
| `-f`, `--filetype` | Extension to dork (e.g. `pdf`, `docx`, `xlsx`, `all-docs`) |
| `-p`, `--preset` | Run one of the 12 bug bounty / OSINT suites |
| `--all` | Generate all 12 dork suites |
| `-k`, `--keyword` | Additional keyword or operator filter |
| `--exact` | Exact quoted phrase filter |
| `-it`, `--intext` | Add an `intext:` operator (repeatable for multiple terms) |
| `-e`, `--exclude` | Space or comma-separated terms to exclude (e.g. `www,blog`) |
| `--after` / `--before` | Filter results by date (`YYYY-MM-DD`) |
| `--around` | Proximity filter formatted as `word1:distance:word2` |
| `--open` | Open generated Google Search queries in your default browser |
| `--api` | Query Google Custom Search JSON API and stage results |
| `--add-url` | Manually stage a discovered URL into the manifest (repeatable) |
| `-m`, `--manifest` | Manifest JSON path (default: `dork_manifest.json`) |
| `--no-color` | Disable ANSI color output |

> **Note on `--api`:** Google has restricted Custom Search JSON API access for new customers. If you do not have an existing Custom Search API key and Search Engine ID (`cx`), use Phase 1 to generate/open Google links and stage discovered URLs with `--add-url` or the web **Retrieval Queue**.

---

## Project Structure

```text
├── index.html                        # HTML entry point & Google Fonts
├── package.json                      # Scripts & dependencies
├── vite.config.ts                    # Vite & Tailwind CSS config
├── README.md                         # Project documentation
└── src/
    ├── App.tsx                       # Shell, tabs, localStorage state & downloads
    ├── main.tsx                      # React entry point
    ├── index.css                     # Tailwind theme & base styles
    ├── data/
    │   └── dorkCatalog.ts            # 22 operators, 18 filetypes, 12 suites (33 templates)
    ├── utils/
    │   ├── dorkEngine.ts             # Query builder, CLI parser & manifest helpers
    │   ├── pythonCliGenerator.ts     # Generates standalone dork_knight.py
    │   ├── projectFiles.ts           # Vite raw file glob for project ZIP export
    │   └── zipExporter.ts            # Zero-dependency client-side ZIP creator
    └── components/
        ├── AsciiBanner.tsx           # Batman ASCII banner & Google-colored "Dork"
        ├── TopBar.tsx                # Navigation header & CLI download CTA
        ├── TerminalWorkbench.tsx     # Flag builder, shell & Phase 1 query list
        ├── DorkEncyclopedia.tsx      # Searchable operator & technique catalog
        ├── RetrievalManifest.tsx     # Phase 2 staging queue & manifest export
        └── PythonCliView.tsx         # CLI usage docs, source viewer & exports
```

---

## License

Apache-2.0
