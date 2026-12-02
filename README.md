# Fidato — Mobile Capture App

Lightweight Progressive Web App (PWA) for capturing **sales**, **purchases**, and **banking** on a phone. Data stays on the device (browser localStorage). Export CSV/JSON and paste into the **Fidato Inventory Excel** template.

## Use immediately (no install)

1. Copy the entire `fidato` folder to your phone or open `index.html` in a mobile browser (Chrome / Safari).
2. Or host the folder on any static host (see Publish below).

## Features

- **Sale** — item, qty, price, batch (FIFO), customer, staff, payment mode, receipt no  
- **Purchase** — item, qty, unit cost, batch, date, expiry, supplier, invoice  
- **Banking** — deposits, withdrawals, cash expenses, set opening float  
- **Home** — today’s sales / purchases totals and estimated cash on hand  
- **Data** — view history, export Sales / Purchases / Banking CSV or full JSON  

## Publish (make it installable on phones)

### Option A — GitHub Pages (free)

1. Create a GitHub repository (e.g. `fidato-app`).
2. Upload the contents of this `fidato` folder to the repo root (or a `docs` folder).
3. Settings → Pages → Source: Deploy from branch `main` (root or `/docs`).
4. Open `https://YOURUSER.github.io/fidato-app/` on the phone.
5. In Chrome: menu → **Add to Home screen** / **Install app**.

### Option B — Netlify / Cloudflare Pages / Vercel

Drag-and-drop the `fidato` folder onto [Netlify Drop](https://app.netlify.com/drop) or connect the repo. You get a public URL in seconds.

### Option C — Local network

Serve the folder on your PC:

```bash
cd fidato
python3 -m http.server 8080
```

Open `http://YOUR-PC-IP:8080` from the phone (same Wi‑Fi).

## Link to Excel

1. Export CSV from the Data tab.
2. Open `Fidato_Inventory_Template.xlsx`.
3. Paste new rows into **Sales** or **Purchases** (map columns: Item name → look up ItemID, etc.).
4. Use the PDF scripts to print receipts and reorder lists from the workbook.

## Privacy

All data is stored only in the browser on that device. Nothing is sent to a server unless you host the files yourself.
