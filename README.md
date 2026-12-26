# Ever After

A paycheck planner for phones. It shows what's left until payday after bills, then projects your balance, debts, savings and investments for years ahead.

There's no bank login and no account. Everything you enter stays in your own browser on your own device.

## What it does

- What's left after bills, and how much that is a day until payday
- Bills, income and transfers on a calendar
- Credit cards and loans with payoff dates, fees and points
- Investments, dividends and the things you own
- A financial report with cash flow, net worth, a debt schedule and a statement
- What matters now: one ranked list of what needs attention
- Entries marked cleared or not cleared, and what the bank should show until they clear
- Goals with dates, milestones, when work is optional, and a what-if test for a lost paycheck or a big bill
- Room rent and home office in the tax estimate
- A PIN lock
- Backup files, with an optional password, that restore everything on a new phone
- Trades with tax lots, a yearly gain and loss report, and a federal tax estimate
- Previous saves you can look at or go back to
- Receipt photos that fill in the entry, and pick the account when its last 4 digits are in the name
- "Ask me anything" for questions like "Can I buy a truck for 1000 a month for 8 years?"
- Reads bills and receipts from photos and PDFs, on the device

It's a calculator, not financial, tax or legal advice.

## Put it online with GitHub Pages

1. Create a repository on GitHub, for example `ever-after`. On a free GitHub plan it has to be public for Pages to work.
2. Upload every file here. They all sit together, with no folders.
3. Open **Settings**, then **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and tap **Save**.
5. After a minute or two, the site is at `https://YOUR-USERNAME.github.io/ever-after/`.

No build step or server is needed.

## Try it on a computer first

From this folder, run:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Your numbers

- Data is saved in the browser, for that web address only. A new address starts empty.
- To move numbers in, use **More > Backup and data > Export my data** in the old place, then **Bring in a list or file** in the new one.
- Clearing the browser's data deletes the numbers, so export a copy now and then. There's no cloud backup.
- Never commit an exported file. Exports hold real balances.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `tesseract.min.js`, `worker.min.js`, `core.js`, `eng.txt`, `pdf.min.js`, `pdf.worker.min.js` | Photo and PDF readers, loaded only when needed |
| `icon-*.png`, `apple-touch-icon.png`, `manifest.webmanifest` | Lets people add it to their home screen |
| `sw.js` | Lets it open without a connection after the first visit |
| `THIRD-PARTY-NOTICES.md` | Licenses for the open-source pieces |

## Before sharing it widely

The contact email in the terms is set in `index.html`, at `const MAKER=`. You can add a name there too.

## License

No open-source license is included, so all rights are reserved for the app's own code. The third-party pieces keep their own licenses.
