# Open Books — an open-source AI CFO for small businesses

**The monthly summary a finance director would hand a small-business owner — built from the files the business already has.**

Most small businesses have no finance director. Their owners decide on cash, prices and credit alone, usually with numbers that only an accountant reads, months later. Open Books brings AI-powered financial direction to the owner: the financial clarity of a large company, working for a small business. It explains, in plain language:

- **How the month went** — status, the month in one sentence, sales, estimated result, cash in the bank and money owed, each compared with the month before; what went well and what went badly.
- **Cash** — how much money will be in the bank over the next 6 months, using each customer's real payment times, quarterly VAT and fixed costs, against a safety minimum.
- **Customers** — who pays late, who is slowing down, who the business depends on too much.
- **Margins and prices** — margin per product, cost per unit, the price that gives the margin the owner wants, and what a price rise means for profit and cash.
- **Banks** — balances across all accounts and where the money goes (salaries, rent, suppliers, taxes, loans, bank fees).
- **Three actions for next month** — in order of importance, each tied to the problem it fixes.

**Data sources:** the file every certified invoicing program already exports (SAF-T format in Portugal) and bank statements in CSV from any home banking. No new software, no data entry.

**Privacy first:** everything runs in the browser. Files are never uploaded anywhere. No accounts, no tracking, no external requests.

## Try it

Open `index.html` in any browser and click **"Experimentar com uma padaria fictícia"** (try it with a fictional bakery). The sample invoices and bank statements are generated in the page and are entirely fictional. Portuguese and English (PT/EN toggle). "Print / save PDF" produces the monthly summary.

## How it works

- Invoices, credit notes and receipts give sales, customers' real days to pay, money owed and units sold per product.
- Bank statements give the real balance and fixed costs; each movement is classified by transparent keyword rules.
- The forecast uses the same month last year (× chosen growth), collections lagged by real payment times, raw materials from product cost %, VAT by quarter and fixed costs. Invoices more than 60 days overdue are flagged and left out.
- In this version the summary, alerts and actions come from transparent rules — every number says where it comes from.

Single HTML file, no build step, no dependencies.

## Roadmap

1. **Forecast vs actual**, month by month.
2. **A note on the month written by a local AI model** of the user's choice, so the data stays on the user's machine.
3. Invoicing files from other countries — starting with Cabo Verde, Angola and Mozambique.
4. A version a finance professional can run for many small clients at once.

## License

MIT — see [LICENSE](LICENSE). © 2026 Lara Raquel.
