# My Money Tracker — Android standalone PWA

## What is included
- `index.html`: the complete app
- `manifest.webmanifest`: installable app metadata
- `sw.js`: offline cache/service worker
- `icon-192.png`, `icon-512.png`: app icons

## Important storage/privacy note
Transactions, budgets and goals are stored in the browser's local storage on this phone. There is no bank connection, account, server database or cloud sync. The hosting provider serves the app files but does not receive transaction entries through this app. Anyone with access to the unlocked browser/profile may be able to access the app. Use your phone's screen lock and export JSON backups regularly.

## Free deployment using GitHub Pages
1. On a computer or phone browser, sign in to GitHub and create a **public** repository, for example `my-money-tracker`.
2. Upload all five files from this folder to the repository's root (not inside another folder).
3. In the repository open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The URL will look like `https://YOUR-USERNAME.github.io/my-money-tracker/`.
6. Open that URL in **Chrome on your Android phone**. Wait for it to load once while online.
7. Chrome menu **⋮ → Install app** or **Add to Home screen → Install**. The app icon will appear on your home screen.
8. Open the icon directly. After the first successful load, the app shell works offline.

## Free deployment alternative: Cloudflare Pages
1. Create a free Cloudflare account and open Workers & Pages → Create → Pages.
2. Choose upload static assets / direct upload.
3. Upload the contents of this folder (the files themselves).
4. Deploy, open the HTTPS URL on Android Chrome, then install from the browser menu.

## How to use
- Add entry: choose Expense, Income or Investment; enter amount, category, date and optional description.
- Budgets: set a monthly limit for each expense category.
- Reports: choose monthly or annual and generate.
- Goals: create a savings goal; use “Add savings” to update progress.
- Backup: download JSON regularly. CSV is useful for Excel/Sheets.
- Restore: choose a previously downloaded JSON backup. Restoring replaces current data.

## Practical cautions
- Do not clear Chrome site data or uninstall/reset the browser before exporting a backup.
- The data is tied to the browser profile and site origin. It will not automatically move to another phone or browser.
- Keep the app URL the same after deployment; changing domain/repository path creates a different storage location.
- This is a personal record-keeping tool, not a bank statement, accounting system or tax filing service.
- If you update the app files later, the service worker cache refreshes when the browser detects the new version. Close and reopen the app if an update is not immediately visible.
