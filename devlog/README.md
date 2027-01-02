# NK Dev — Daily Devlog

One small, working dev note every day: snippets, fixes and patterns from real
work across PHP/MySQL, Python, JavaScript, React Native, Flutter, Next.js and
Linux server admin.

Entries live in `devlog/YYYY/MM/YYYY-MM-DD.md`.

| Date | Topic |
|------|-------|
| 2026-11-16 | [Debounced search input (vanilla JS)](2026/11/2026-11-16.md) |
| 2026-11-17 | [Race-safe stock deduction with PDO transactions](2026/11/2026-11-17.md) |
| 2026-11-18 | [GST invoice totals with Decimal rounding](2026/11/2026-11-18.md) |
| 2026-11-19 | [Nightly MySQL backups with cron and 7-day rotation](2026/11/2026-11-19.md) |
| 2026-11-24 | [Low-stock reorder report with CTEs](2026/11/2026-11-24.md) |
| 2026-11-25 | [Parts catalog search API with a Next.js route handler](2026/11/2026-11-25.md) |
| 2026-11-26 | [Billing cart state with ChangeNotifier in paise](2026/11/2026-11-26.md) |
| 2026-11-27 | [Find the commit that broke GST totals with git bisect run](2026/11/2026-11-27.md) |
| 2026-11-29 | [Fast parts catalog list with FlatList getItemLayout](2026/11/2026-11-29.md) |
| 2026-11-30 | [Validate GSTIN check digits before saving a customer](2026/11/2026-11-30.md) |
| 2026-12-01 | [Rate-limit the ERP login endpoint with Nginx](2026/12/2026-12-01.md) |
| 2026-12-02 | [Gap-free invoice numbers per financial year in PHP/MySQL](2026/12/2026-12-02.md) |
| 2026-12-03 | [Upsert a supplier price list CSV into the parts catalog](2026/12/2026-12-03.md) |
| 2026-12-04 | [Start the ERP app only after MySQL is healthy with Docker Compose](2026/12/2026-12-04.md) |
| 2026-12-05 | [Invoice amount in words with lakh/crore grouping](2026/12/2026-12-05.md) |
| 2026-12-06 | [Running stock ledger balance with window functions](2026/12/2026-12-06.md) |
| 2026-12-07 | [Block .env files and debug calls with a Git pre-commit hook](2026/12/2026-12-07.md) |
| 2026-12-08 | [Format and parse rupee amounts as integer paise in JavaScript](2026/12/2026-12-08.md) |
| 2026-12-09 | [Offline invoice queue with AsyncStorage and NetInfo](2026/12/2026-12-09.md) |
| 2026-12-10 | [Debounced parts search field in Flutter](2026/12/2026-12-10.md) |
| 2026-12-11 | [On-demand revalidation of parts pages after a price update](2026/12/2026-12-11.md) |
| 2026-12-12 | [Filter parts by bike model fitment with a safe PDO IN() list](2026/12/2026-12-12.md) |
| 2026-12-13 | [FIFO cost of goods sold for stock issues in Python](2026/12/2026-12-13.md) |
| 2026-12-14 | [Detect USB barcode scanner input on the billing screen](2026/12/2026-12-14.md) |
| 2026-12-15 | [Stop overlapping cron runs of the stock sync with flock](2026/12/2026-12-15.md) |
| 2026-12-16 | [Find when a GST rate changed with git log -S and -G](2026/12/2026-12-16.md) |
| 2026-12-17 | [Customer receivables ageing report in MySQL](2026/12/2026-12-17.md) |
| 2026-12-18 | [Cursor-paginated parts list with FlatList onEndReached](2026/12/2026-12-18.md) |
| 2026-12-19 | [Rupee price field with a custom TextInputFormatter](2026/12/2026-12-19.md) |
| 2026-12-20 | [HSN-wise GST summary for GSTR-1 in Python](2026/12/2026-12-20.md) |
| 2026-12-21 | [Stream a large parts CSV export from a Next.js route handler](2026/12/2026-12-21.md) |
| 2026-12-22 | [Atomic ERP deploys with release folders and a symlink switch](2026/12/2026-12-22.md) |
| 2026-12-23 | [Stop duplicate invoices from double-tapped Save with an idempotency key](2026/12/2026-12-23.md) |
| 2026-12-24 | [Ship a billing hotfix mid-feature with git worktree](2026/12/2026-12-24.md) |
| 2026-12-25 | [Top 3 best-selling parts per bike brand with ROW_NUMBER()](2026/12/2026-12-25.md) |
| 2026-12-26 | [Split GST into CGST/SGST or IGST by place of supply](2026/12/2026-12-26.md) |
| 2026-12-27 | [Billing-screen cart with useReducer and integer paise](2026/12/2026-12-27.md) |
| 2026-12-28 | [Parse a large parts catalog JSON off the UI thread with Isolate.run](2026/12/2026-12-28.md) |
| 2026-12-29 | [Dynamic sitemap for parts catalog pages with app/sitemap.ts](2026/12/2026-12-29.md) |
| 2026-12-30 | [Rotate ERP app logs daily with logrotate](2026/12/2026-12-30.md) |
| 2026-12-31 | [Fast parts search by name, part number and bike model with MySQL FULLTEXT](2026/12/2026-12-31.md) |
| 2027-01-01 | [Recover lost billing commits after a bad reset with git reflog](2027/01/2027-01-01.md) |
| 2027-01-02 | [Reorder-point alerts for fast-moving parts in Python](2027/01/2027-01-02.md) |
