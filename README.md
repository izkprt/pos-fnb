<p align="center">
  <img src="screenshots/02-dashboard.png" alt="POS-F&B Dashboard" width="800" />
</p>

<h1 align="center">🍜 POS-F&B</h1>
<p align="center"><strong>Open-source Point of Sale for Restaurants, Cafés & Karaoke</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.0-blue" alt="Version 1.2.0" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
  <img src="https://img.shields.io/badge/Next.js-16-black" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/Prisma-PostgreSQL-blue" alt="Prisma + PostgreSQL" />
  <img src="https://img.shields.io/badge/i18n-6%20languages-orange" alt="6 languages" />
</p>

---

> [!WARNING]
> **Projeto sem manutenção desde dezembro de 2026.** Não haverá novas versões nem correções de segurança, e issues e PRs não serão respondidos.
> A licença MIT permite fazer um fork e continuar. Se for usar, atualize as dependências antes.
>
> ***Unmaintained since December 2026.** There will be no new versions or security fixes, and issues and pull requests will not be answered.
> The MIT licence lets you fork it and carry on. If you use it, update the dependencies first.*

> [!NOTE]
> This is a fork of [datnp1003/pos-fnb](https://github.com/datnp1003/pos-fnb). It moves the database from SQLite to PostgreSQL and adds
> versioned migrations, Docker Compose, tests, CI and Portuguese.

## ✨ What is POS-F&B?

POS-F&B is a **complete restaurant management system** built with Next.js. It handles everything from table orders and kitchen printing to inventory, cash flow, and business reports — all in one app.

> 🎯 Born from real restaurant needs in Vietnam. Ready for the world.

### 📸 Screenshots

| Login | Dashboard | Order |
|-------|-----------|-------|
| <img src="screenshots/01-login.png" width="250" /> | <img src="screenshots/02-dashboard.png" width="250" /> | <img src="screenshots/03-order-tables.png" width="250" /> |

| Inventory | Cash | Reports |
|-----------|------|---------|
| <img src="screenshots/04-inventory.png" width="250" /> | <img src="screenshots/05-cash.png" width="250" /> | <img src="screenshots/06-reports.png" width="250" /> |

---

## 🚀 Features

### 🧾 Order Management
- **Table grid view** — drag & drop tables by area (Restaurant, Karaoke, Takeaway)
- **Open / Merge / Split tables** with guest count tracking
- **Product catalog** with categories, toppings, VAT, excise tax
- **Send to kitchen** — prints kitchen tickets (order items only, no price)
- **Pre-bill** & **Checkout** with multiple payment methods (cash, transfer, Momo, etc.)
- **Discounts** (% or fixed), **service charges**, happy hour, holiday surcharges

### 📦 Inventory & Stock
- **Stock In / Stock Out** tracking with suppliers
- **Unit conversion** (purchase unit ↔ base unit)
- **Recipe-based usage** — auto-deduct ingredients per dish sold
- **Low stock alerts** with min-stock thresholds

### 💰 Cash Flow
- **Cash register** — open/close shift with opening/closing balance
- **Income & Expense** tracking by category
- **Discrepancy detection** (expected vs actual)

### 📊 Reports & Excel Export
- **Revenue Report** — by day, payment method, expense category
- **Ingredient Report** — stock in/out detail, supplier breakdown
- **Warehouse Report** — current stock overview, low stock alerts
- **Sold Items Report** — top-selling products
- **Invoice Report** — all transaction history
- **Export to Excel** — all reports downloadable as .xlsx

### 🖨️ Dual-Mode Printing
- **Server Mode** — server sends TCP directly to thermal printers (for local networks)
- **Client Mode** — server builds content, device prints via WiFi/Bluetooth/USB (for cloud deployments)
- **Visual Template Editor** — drag & drop toggle for header/body/footer fields
- **Separate ORDER vs BILL templates** — kitchen tickets show only items×qty (no money); bills show full header/footer with prices

### 🌐 Multi-Language (i18n)
- 🇻🇳 Tiếng Việt | 🇬🇧 English | 🇨🇳 中文 | 🇰🇷 한국어 | 🇯🇵 日本語 | 🇧🇷 Português
- Switch language from header or login page
- LocalStorage persistence

### ⚙️ System Modules
- Toggle individual modules on/off (Orders, Inventory, Reports, Karaoke, KDS)
- Disabled modules are hidden from the sidebar menu

### 🔐 Auth & Roles
- NextAuth.js with credential provider
- Role-based access control (Admin, Staff, etc.)
- Custom permission JSON per role

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router, Turbopack) |
| **Language** | TypeScript |
| **Database** | PostgreSQL via [Prisma](https://www.prisma.io/) |
| **Auth** | [NextAuth.js](https://next-auth.js.org/) v5 (Credentials) |
| **UI** | [shadcn/ui](https://ui.shadcn.com/) + Tailwind CSS |
| **Icons** | [Lucide](https://lucide.dev/) |
| **Excel Export** | [ExcelJS](https://github.com/exceljs/exceljs) |
| **PDF/Screenshots** | Puppeteer |
| **Charts** | Recharts |
| **Toast** | Sonner |
| **i18n** | Custom context + provider (6 languages) |
| **Printing** | TCP sockets (server) / Web Bluetooth API (client) |
| **Package Manager** | npm |

---

## 📦 Quick Start

### Prerequisites
- **Docker** with Compose for the shortest path ([Docker](#docker)), or
- **Node.js** 24 (the version CI uses), **npm** and a **PostgreSQL** database

### 1. Clone & Install
```bash
git clone https://github.com/izkprt/pos-fnb.git
cd pos-fnb
npm install
```

### 2. Environment Setup
```bash
cp .env.example .env
# Edit .env with your values:
#   AUTH_SECRET       = any random string (openssl rand -base64 32)
#   AUTH_URL          = http://localhost:3000
#   POSTGRES_PASSWORD = the database password
#   DATABASE_URL      = same password; outside Docker, use host `localhost` instead of `db`
```

### 3. Database Setup
The Prisma CLI does not read `.env` in this project, so load it into the shell first (bash/zsh).
```bash
docker compose up -d db     # or use your own PostgreSQL
set -a; . ./.env; set +a
npx prisma generate         # Generate the Prisma client
npx prisma migrate deploy   # Apply the committed migrations
npx prisma db seed          # Creates default admin account + sample data
```

### Docker
```bash
cp .env.example .env   # set POSTGRES_PASSWORD and the matching DATABASE_URL (host `db`)
docker compose up -d --build                 # db → migrate (prisma migrate deploy) → app
docker compose --profile seed run --rm seed  # optional: sample data
```
Schema changes ship as migrations (`npx prisma migrate dev --name <change>`); the
containers never run `prisma db push`. A database created earlier with `db push`
must be baselined once: `npx prisma migrate resolve --applied 20261221000000_init_postgresql`.

### 4. Run
```bash
npm run dev           # Development (Turbopack)
# OR
npm run build && npm start   # Production
```

Open **http://localhost:3000** — default login: `admin` / `admin123`

---

## 🚢 Production Deployment

```bash
# Build
npm run build

# Start with PM2
pm2 start npm --name pos-fnb -- start
pm2 save
```

For HTTPS, use a reverse proxy (nginx, Caddy, Cloudflare Tunnel).

### Printer Setup
- **Local network**: Set printer mode to "Server" → enter IP & port of your thermal printer
- **Cloud / Mobile**: Set printer mode to "Device" → print from phone browser via Bluetooth/WiFi

---

## 📁 Project Structure

```
pos-fnb/
├── prisma/
│   ├── schema.prisma        # Database schema (40+ models)
│   ├── seed.ts              # Seed data (sample menu, accounts)
│   └── migrations/
├── src/
│   ├── app/
│   │   ├── (auth)/login/    # Login page
│   │   └── (pos)/
│   │       ├── dashboard/    # Dashboard with stats & timeline
│   │       ├── order/        # Table management & ordering
│   │       ├── inventory/    # Stock in/out & tracking
│   │       ├── cash/         # Cash register & flow
│   │       ├── reports/      # 5 report types + Excel export
│   │       └── settings/     # 20+ config pages
│   ├── server/              # Server actions (Prisma queries)
│   ├── i18n/                # 6-language dictionaries
│   ├── hooks/               # React hooks (useBluetoothPrinter)
│   ├── components/ui/       # shadcn/ui components
│   └── lib/                 # Utilities (db, auth, utils)
├── screenshots/             # App screenshots
├── docs/                    # User guides
└── public/                  # Static assets
```

---

## 🌍 Internationalization

POS-F&B supports 6 languages out of the box:

| Language | Code | Coverage |
|----------|------|----------|
| 🇻🇳 Tiếng Việt | `vi` | 100% (reference) |
| 🇬🇧 English | `en` | 100% |
| 🇨🇳 中文 | `zh` | 100% |
| 🇰🇷 한국어 | `ko` | 100% |
| 🇯🇵 日本語 | `ja` | 100% |
| 🇧🇷 Português | `pt` | see `src/i18n/pt.ts` |

To add a new language: copy `src/i18n/vi.ts` → translate values → register in `src/i18n/dictionaries.ts`.

---

## 🧪 Testing

Unit tests run on [Vitest](https://vitest.dev) with Testing Library and isolated mocks (no real database, network, printer or Bluetooth).

```bash
npm run test            # Run the unit test suite
npm run test:coverage   # Run with coverage (enforces 80% global gates)
```

Coverage gates are set to 80% for statements, branches, functions and lines in `vitest.config.ts`. After running with coverage, open `coverage/index.html` for the HTML report; `coverage/lcov.info` is produced for CI integration. Tests live next to the code they cover as `*.test.ts` / `*.test.tsx`.

---

## 🤝 Contributing

This fork is unmaintained, so issues and pull requests here will not be answered. To contribute, go to the original project,
[datnp1003/pos-fnb](https://github.com/datnp1003/pos-fnb), or carry on in your own fork (MIT). Before each change, run `npm run lint` and `npx vitest run`.

---

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.

---

## 👥 Authors

- **Công Tử** — Product owner, domain expertise
- **Mập 🐼** — AI assistant, development & maintenance

📧 Contact: [datnp100394@gmail.com](mailto:datnp100394@gmail.com)

---

## 📄 License

MIT — see [LICENSE](LICENSE) for details. Free for personal and commercial use.

---

<p align="center">
  <sub>Built with ☕ and 🍜 by restaurant people, for restaurant people.</sub>
</p>
