<div align="center">

<img src="public/icon.svg" width="88" alt="Fin Track icon">

# Fin Track

**A private money tracker for India that works offline.<br>Type “450 lunch swiggy UPI” and it files the expense.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-works_offline-5A0FC8?logo=pwa&logoColor=white)
![Data](https://img.shields.io/badge/Data-stays_in_your_browser-22A06B)
[![CI](https://github.com/Benjamin-G-Leo/Fin_Track/actions/workflows/ci.yml/badge.svg)](https://github.com/Benjamin-G-Leo/Fin_Track/actions/workflows/ci.yml)

[**Open the app**](https://fin-track-six-flame.vercel.app) · [**What it does**](#what-it-does) · [**Getting started**](#getting-started) · [**How it works**](#how-it-works) · [**The logic**](#the-logic) · [**Privacy**](#privacy-and-security)

<a href="https://fin-track-six-flame.vercel.app"><img src="docs/screenshots/dashboard.jpg" width="820" alt="Fin Track dashboard showing safe-to-spend per day and the 50/30/20 split"></a>

*Sample data. No account, no server, no database.*

</div>

---

## What it does

| Area | Features |
|---|---|
| **Recording** | Natural-language quick add, manual entry, SMS "smart paste", bank statement import |
| **Ledger** | Search, filter by type, category, spending nature and account, edit in place, delete |
| **Dashboard** | Safe-to-Spend, 50/30/20 split, cash flow, category vs budget, daily and six-month trends |
| **Planning** | Monthly budgets, recurring bills, savings goals (sinking funds) |
| **Reimbursements** | "Owed to Me" tracker for money others need to pay back |
| **Automation** | Keyword rules that categorise merchants for you |
| **Data** | Excel and CSV export, full backup and restore |
| **Help and display** | First-visit tour, Tutorial tab, light, dark and system themes |
| **Optional AI** | Parsing, categorising and monthly savings tips using free models through your own OpenRouter key |
| **Protection** | Optional passphrase encryption |

Everything except the AI features works without an internet connection once the app has loaded.
Amounts are shown in rupees with Indian digit grouping, for example `₹1,25,000.00`.

![Category spending against budget, and spending through the month](docs/screenshots/charts.jpg)

## Getting started

**Just use it**

1. Open the [live app](https://fin-track-six-flame.vercel.app). It starts with sample data.
2. Explore, then press **Clear sample data**.
3. Add your first transaction in the quick-add bar.
4. Go to **Import & Export → Full backup** from time to time.

**Run it on your computer**

You need [Node.js](https://nodejs.org) 24 (the version used in CI) and npm.

```bash
git clone https://github.com/Benjamin-G-Leo/Fin_Track.git
cd Fin_Track
npm install
npm run dev
```

Then open the address printed in the terminal, usually http://localhost:5173.

## Using the app

Choose **Light**, **Dark** or **System** (follow your device) from the theme menu at the top.

A short tour opens on your first visit. The **Tutorial** tab replays it, lists its steps and explains each feature.

### Quick add

Type one line and press **Add**. A preview shows how it will be saved.

| You type | The app understands |
|---|---|
| `450 lunch swiggy UPI` | ₹450 expense, Food & Dining, HDFC UPI |
| `2500 electricity bill` | ₹2,500 expense, Utilities & Bills |
| `salary 1.25L sbi 1/11` | ₹1,25,000 income, SBI Savings, 1 November |
| `300 uber yesterday` | ₹300 transport expense dated yesterday |
| `1200 team lunch cash #r` | ₹1,200 reimbursable expense |
| `1000 atm withdrawal` | A transfer, not spending |

Dates are read day first. `k`, `L`/`lakh` and `cr` suffixes work.

### Smart paste (Transactions tab)

Paste one or more bank or UPI alerts. The app reads amount, payee, date and account offline, shows a
preview, and imports only the rows you keep.

### Bank statements (Import & Export tab)

1. Choose an `.xlsx`, `.xls` or `.csv` file.
2. Check the column mapping (Date, Narration, Debit, Credit, Account). Presets exist for HDFC, ICICI
   and SBI, and you can save your own.
3. Review the preview. Likely duplicates are flagged and left unticked.
4. Import.

### Export and backup (Import & Export tab)

| Button | Contents |
|---|---|
| **Export .xlsx** | Transactions, Monthly Summary, Recurring Bills, Savings Goals |
| **Full backup** | The above plus Budgets and Keyword Rules |
| **Transactions .csv** | Transactions only |

Use **Restore from a Fin Track file** to bring a backup back, either merging or replacing.
A backup does not include your API key, app settings or saved import presets.

### Optional AI features

Open **AI settings** and add an [OpenRouter](https://openrouter.ai) key. This unlocks:

- **AI parse** for a quick-add line
- **AI Categorize Unmatched** in smart paste and statement import
- **Generate AI Insights** on the dashboard

#### Free models only

Fin Track never uses paid models.

- The default is `openrouter/free`, which picks from the free models currently available.
- You can choose another model only if its ID ends in `:free`.
- Every request sets a maximum price of zero, so OpenRouter should refuse it rather than bill you.

Free models have trade-offs: answers can be less accurate and vary between requests, you may hit rate
limits, and some are unavailable while **Only use providers that do not store prompts** is ticked.
Always check results before saving. A low spending limit on your key is still sensible.

## How it works

Fin Track is a static single-page app. All logic runs in the browser.

```mermaid
flowchart LR
  I[Quick add, SMS, statements, forms] --> P[Parsers and keyword rules]
  P --> S[App store]
  S <--> L[(Browser localStorage<br/>optionally encrypted)]
  S --> D[Dashboard and charts]
  S <--> X[Excel and CSV files]
  P -. optional, masked text .-> A[OpenRouter]
  S -. category totals only .-> A
```

## The logic

**Understanding a line** such as `450 lunch swiggy UPI`:

1. Find the date first, so its digits aren't mistaken for the amount. No date means today.
2. Find the amount. A number marked with ₹, `k`, `L` or `cr` wins; otherwise it's the largest number.
3. Find the account, such as "UPI" or "HDFC". What's left is the merchant.
4. Match the words against the keyword rules to get a category. The longest matching keyword wins.
5. Decide the type: expense, income, transfer or investment.

**Avoiding duplicates.** Each transaction's ID is made from its date, amount and merchant. Importing the same statement twice
gives the same IDs, so repeats are easy to spot.

**Safe to spend.** Start with this month's income. Take away the bills still due, your savings target and what you've already
spent, then divide by the days left.

**Keeping data safe.** Every saved record is checked when the app loads, and good rows are kept even if others are damaged.
With the app lock on, everything is encrypted before it's saved.

## Privacy and security

**Where your data lives.** In your browser's `localStorage`. It does not sync, and each browser and web
address has its own copy. Clearing site data deletes it, so keep backups.

**App lock (Import & Export tab, off by default).** Encrypts stored data with AES-256-GCM using a key derived
from your passphrase (PBKDF2), and locks after 10 idle minutes.
**A forgotten passphrase cannot be recovered.** Exported files are not encrypted, and the lock cannot
stop a malicious browser extension while the app is unlocked.

**What AI requests send.**

| Feature | Sent to OpenRouter |
|---|---|
| AI parse | Your typed line (masked) and today's date |
| AI Categorize Unmatched | The selected message or narration text (masked), with debit or credit direction for statements |
| Monthly insights | Month, category totals and budget limits |

Masking hides common identifiers such as account, card, phone and PAN numbers and UPI IDs. It works by
pattern matching, so **names can still get through**. Add yours under **Always hide these words**.
Requests ask for providers that do not store prompts, which depends on those providers honouring it.

**Web protections.** `vercel.json` sets a Content Security Policy and other security headers. Imports
are limited to 10 MB and 50,000 rows.

This project has not had an independent security audit.

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **React 19** | The interface | Every chart and total updates when a transaction changes |
| **TypeScript** | The code itself | Money and dates are easy to mix up; types catch that early |
| **Browser `localStorage`** | Stores your records | Data stays on your device, with no account or server |
| **Vite** | Dev server and build | Fast, and produces plain files that can be hosted anywhere |
| **Tailwind CSS 4** | Styling | Light, dark and system themes from one set of styles |
| **Recharts** | Charts | Charts written as React components |
| **SheetJS** | Excel and CSV files | Reads the formats banks export, inside the browser. Installed from its official site because the npm copy is outdated. |
| **`@noble/ciphers` + Web Crypto** | The app lock | Established encryption code, not home-made |
| **vite-plugin-pwa** | Offline support | Saves the app itself on your device |
| **Vitest + GitHub Actions** | Tests | Every push to `main` and pull request is checked automatically |
| **Vercel** | Hosting | Serves the files and sets the security headers |

## What each file does

<details>
<summary><b>Logic, in <code>src/lib/</code></b></summary>

| File | What it does |
|---|---|
| [`quickAdd.ts`](src/lib/quickAdd.ts) | Turns one typed line into a transaction |
| [`sms.ts`](src/lib/sms.ts) | Reads bank and UPI alerts |
| [`statement.ts`](src/lib/statement.ts) | Finds the header and columns in a bank statement, and flags duplicates |
| [`rules.ts`](src/lib/rules.ts) | Matches keywords to categories |
| [`accounts.ts`](src/lib/accounts.ts) | Works out which account was used |
| [`transfers.ts`](src/lib/transfers.ts) | Spots money moving between your own accounts |
| [`analytics.ts`](src/lib/analytics.ts) | Dashboard sums, including safe-to-spend and 50/30/20 |
| [`ids.ts`](src/lib/ids.ts) | Transaction IDs and merging |
| [`validate.ts`](src/lib/validate.ts) | Checks and cleans every record |
| [`dates.ts`](src/lib/dates.ts), [`format.ts`](src/lib/format.ts) | Dates, due dates and rupee formatting |
| [`excel.ts`](src/lib/excel.ts) | Excel and CSV import and export |
| [`storage.ts`](src/lib/storage.ts) | Saves and loads data in the browser |
| [`vault.ts`](src/lib/vault.ts) | Encryption for the app lock |
| [`openrouter.ts`](src/lib/openrouter.ts) | Optional AI requests, limited to free models |
| [`redact.ts`](src/lib/redact.ts) | Hides account numbers and other identifiers before AI requests |
| [`sample.ts`](src/lib/sample.ts) | Sample data |
| [`theme.ts`](src/lib/theme.ts) | Light and dark themes |
| [`core.test.ts`](src/lib/core.test.ts) | Unit tests |

</details>

<details>
<summary><b>Screens and components</b></summary>

| File | What it does |
|---|---|
| [`main.tsx`](src/main.tsx), [`App.tsx`](src/App.tsx) | Start-up and unlock, then navigation |
| [`store.ts`](src/store.ts) | The saved data and every action that changes it |
| [`types.ts`](src/types.ts) | The shape of each record, and the fixed lists |
| [`Dashboard.tsx`](src/views/Dashboard.tsx), [`Transactions.tsx`](src/views/Transactions.tsx), [`Budgets.tsx`](src/views/Budgets.tsx), [`Bills.tsx`](src/views/Bills.tsx), [`Goals.tsx`](src/views/Goals.tsx), [`Rules.tsx`](src/views/Rules.tsx) | One file per tab |
| [`Data.tsx`](src/views/Data.tsx), [`Guide.tsx`](src/views/Guide.tsx) | The Import & Export and Tutorial tabs |
| [`QuickAdd.tsx`](src/components/QuickAdd.tsx), [`TransactionForm.tsx`](src/components/TransactionForm.tsx) | Adding by typing a line or filling in a form |
| [`SmartPaste.tsx`](src/components/SmartPaste.tsx), [`StatementImporter.tsx`](src/components/StatementImporter.tsx), [`PreviewTable.tsx`](src/components/PreviewTable.tsx) | Importing alerts and statements, with a preview |
| [`SafeToSpend.tsx`](src/components/SafeToSpend.tsx), [`SplitCard.tsx`](src/components/SplitCard.tsx), [`Charts.tsx`](src/components/Charts.tsx), [`Insights.tsx`](src/components/Insights.tsx) | Dashboard cards |
| [`AppLock.tsx`](src/components/AppLock.tsx), [`Unlock.tsx`](src/components/Unlock.tsx) | Turning on the lock, and unlocking |
| [`OpenRouterModal.tsx`](src/components/OpenRouterModal.tsx) | AI settings |
| [`SampleControls.tsx`](src/components/SampleControls.tsx), [`ThemeSwitch.tsx`](src/components/ThemeSwitch.tsx), [`Tour.tsx`](src/components/Tour.tsx), [`ui.tsx`](src/components/ui.tsx) | Sample data buttons, theme menu, tour and shared pieces |

</details>

<details>
<summary><b>Project files</b></summary>

| File | What it does |
|---|---|
| [`vercel.json`](vercel.json) | Security headers |
| [`vite.config.ts`](vite.config.ts) | Build and offline settings |
| [`ci.yml`](.github/workflows/ci.yml) | Runs the tests and build |
| [`icon.svg`](public/icon.svg) | App icon |

</details>

## Known limitations

- Bank presets and SMS reading have been tested on made-up examples, not a full range of real files.
  Always check the preview.
- AI features have had only a brief live test with made-up data. Free model quality is uneven.
- Statements with a single amount column and a Dr/Cr marker are not supported.
- No account balances, multi-device sync or multiple currencies.
- Fin Track is a record-keeping tool, not financial advice.

## Reference

<details>
<summary><b>How the numbers are calculated</b></summary>

**Safe to spend per day** (current month only)

```text
(income this month − bills due by month end − savings target − personal expenses)
÷ days left in the month, including today
```

- The savings target is 20% of income unless you set one.
- Investments made or still due count towards the target, and raise it if they exceed it.
- Overdue bills count once for each missed period.

**50/30/20** compares Needs (limit 50% of income), Wants (limit 30%) and Savings (aim for 20% or more).

**Owed to Me** is reimbursable expenses minus reimbursable income, per merchant. Reimbursable amounts
never count as your own spending or income.

**Transfers** (including ATM withdrawals and credit card bill payments) are left out of totals, so
money is not counted twice.

**Duplicates** are detected from date, amount and merchant name. A confirmed repeat is kept with a
`-2`, `-3` suffix on its id.

</details>

<details>
<summary><b>Data model</b></summary>

| Record | Fields |
|---|---|
| **Transaction** | `id`, `date`, `type`, `amount`, `category`, `subCategory`, `spendingNature`, `account`, `merchant`, `isReimbursable` |
| **Budget** | `category`, `monthlyLimit` |
| **RecurringBill** | `id`, `name`, `amount`, `frequency`, `nextDueDate`, `category`, `account` |
| **SinkingFund** | `id`, `goalName`, `targetAmount`, `currentSaved`, `targetDate` |
| **KeywordRule** | `keyword`, `category`, `subCategory`, `spendingNature` |

- **Types:** Expense, Income, Transfer, Investment
- **Categories:** Food & Dining, Rent & Housing, Transport, Utilities & Bills, Shopping, Health,
  Entertainment, Salary, Investments, Other
- **Spending nature:** Fixed Need, Variable Need, Want, Savings
- **Bill frequency:** Monthly, Quarterly, Yearly

Dates are stored as `YYYY-MM-DD` and amounts as positive numbers. Excel columns use the same field
names. Data is saved under keys starting `fin_tracker_v1_`.

</details>

<details>
<summary><b>Development</b></summary>

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm test` | Run the unit tests |
| `npm run build` | Type-check and create the production build in `dist/` |
| `npm run preview` | Serve that build with the production security headers |

### Code map

`graphify-out/` holds a knowledge graph of the code, built with
[graphify](https://docs.graphify.com): `GRAPH_REPORT.md` is the readable summary, `graph.json` the data
and `graph.html` an interactive view (download it and open it in a browser). It is a snapshot, so
refresh it after larger changes and commit those three files (use `git add -f` if your own Git settings
ignore the folder):

```bash
graphify update .
```

### Making a change

1. Update `main`, then create a branch.
2. Make the change and add a test.
3. Run `npm test` and `npm run build`.
4. Open a pull request and wait for the check to pass.
5. Merge.

If you add an external service, add its address to `connect-src` in `vercel.json`.

</details>

<details>
<summary><b>Deployment</b></summary>

The app is hosted on Vercel, connected to this repository.

- A push or merge to `main` deploys to the live site.
- Other branches get preview deployments.
- Settings: **Vite** preset, build command `npm run build`, output folder `dist`.
- No environment variables are needed.

Vercel does not necessarily wait for the GitHub check, so merge only once it has passed.

</details>

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
