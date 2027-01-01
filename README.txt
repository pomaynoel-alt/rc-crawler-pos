# RC Crawler POS (iPhone / local-only)

## Included
- Inventory: item name, SKU/item number, quantity, unit cost and selling price
- Sales: records quantity, actual unit sale price, deducts stock, calculates gross profit
- Expenses: records operating expenses and calculates estimated net profit
- Dashboard: sales, gross profit, net profit, stock and capital value
- Low-stock suggestions and online/offline status
- JSON full backup/restore and CSV sales export
- IndexedDB local browser database; no login, cloud account or server database

## iPhone setup
This is a small Progressive Web App. For a proper Home Screen install and reliable offline app-shell caching, serve the folder from an HTTPS static host (for example, a private/static site you control), then:
1. Open the HTTPS app URL in Safari on your iPhone.
2. Tap Share -> Add to Home Screen -> Add.
3. Open the installed app and create your inventory.
4. Use Backup -> Export full backup regularly and save the JSON in Files.

The app's business records remain in IndexedDB on that iPhone/browser. Hosting the app files does not upload your inventory. Do not clear Safari website data unless you have exported a backup. If you open index.html directly as a file, basic local use may work in Safari, but service-worker offline caching and Home Screen PWA installation are not guaranteed.

## Accounting notes
- Gross profit = sales total minus recorded item cost for units sold.
- Net profit shown = gross profit minus expenses entered in this app.
- Shipping/import costs should be included in each item's unit cost where possible, or entered as expenses if they are operating costs. Avoid counting the same cost twice.
- Inventory capital value = remaining quantity x unit cost.
- This is a basic single-user POS, not a tax-compliance or BIR invoicing system.
