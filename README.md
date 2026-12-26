# Sobre: Sell, Observe, Restock

Sobre is a web-based point-of-sale and inventory system for small shops in the Philippines. Cashiers ring up sales by tapping products or scanning QR codes. Managers track stock batch by batch, see what is running low or about to expire, and review sales and past changes in one place.

This repository holds the React frontend. The Express API lives in [sobre-project-backend](https://github.com/KRMeeag/sobre-project-backend).

## Features

**Sell**
- Product grid with search and category filters
- Camera scanner that adds a batch to the cart from its QR code or barcode
- Cart-wide discount, tendered amount and change calculation, and an invoice number for each sale
- Layout that adapts to phones, with a slide-out cart

**Observe**
- Sales summary with revenue, net profit, cost and items sold, each for today, the last 7 days, the last 30 days or all time
- Sales list filtered by invoice number, date, time, item count or discount
- Voiding of a whole sale or a single item
- Audit history showing who added, updated or deleted what, and when

**Restock**
- Stock tracked in batches, each with its own supplier, expiry date, barcode and downloadable QR label
- Sorting and filters for category, supplier, stock status, restock needed and expiring soon
- Average daily sales and a suggested order quantity for each product
- CSV import that sorts rows into errors, updates and new items, so problems can be fixed before anything is saved
- PDF exports: an operational report (stock and expiry status) and a financial report (inventory value)

**Manage**
- Two-step sign-up that creates the manager's account and the store together
- Staff accounts, with a shorter menu for staff (POS, Inventory and Sales) than for managers (also History and Settings)
- Store address fields filled from the official Philippine list of provinces, cities and barangays

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router 7, Tailwind CSS 4 |
| Backend | Node.js, Express 5, Puppeteer (PDF reports) |
| Data, auth and file storage | Supabase (PostgreSQL, Auth, Storage) |
| Scanning and import | html5-qrcode, qrcode.react, Papa Parse |
| External data | [PSGC API](https://psgc.gitlab.io/api/) for Philippine locations |

## How it fits together

```mermaid
flowchart LR
    UI[React app] -->|Products, sales, stock, reports| API[Express API]
    UI -->|Sign-in, profile, avatars| SB[(Supabase)]
    UI -->|Provinces, cities, barangays| PSGC[PSGC API]
    API -->|Queries, product photos| SB
```

Most data goes through the Express API. The app talks to Supabase directly only for sign-in, the user's own profile and avatar uploads.

## Getting started

You need:

- Node.js 20.19 or later in the 20.x line, or 22.12 or later
- A Supabase project with the Sobre tables, described in the [backend README](https://github.com/KRMeeag/sobre-project-backend#database)
- The [backend](https://github.com/KRMeeag/sobre-project-backend) running locally

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/KRMeeag/sobre-project-frontend.git
   cd sobre-project-frontend
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   VITE_API_URL=http://localhost:3000/api
   ```

   `VITE_API_URL` must include `/api`. Use the Supabase **anon** key here, never the service role key, because Vite puts these values in the code sent to the browser.

3. Start the app:

   ```bash
   npm run dev
   ```

4. Open http://localhost:5173 and choose **Create a manager's account** to set up your first store. Depending on your Supabase settings, you may need to confirm your email before signing in.

The scanner needs camera access, which browsers allow only on `localhost` or over HTTPS. To test it on a phone, use a deployed HTTPS version.

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server with hot reload |
| `npm run build` | Type-checks the project and builds it into `dist/` |
| `npm run preview` | Serves the production build locally |
| `npm run lint` | Runs ESLint |

## CSV import format

Choose one supplier for the whole file, then upload a `.csv` with these exact column names:

| Column | Rules |
| --- | --- |
| `Goods` | Product name. Matched to existing products, ignoring case, spaces and punctuation. |
| `Price` | Unit **cost** from the supplier, greater than 0 |
| `Expiry Date` | `YYYY-MM-DD` and in the future. The column is required, but cells can be blank. |
| `Quantity` | Greater than 0 |

```csv
Goods,Price,Expiry Date,Quantity
C2 Red Medium,18.50,2027-06-30,48
Bath Soap,32.00,,24
```

Rows that match an existing product add a new stock batch. For products not yet in the inventory, you set the category and selling price during review.

## Project structure

```
src/
├── pages/              Screens: POS, inventory, sales, history, profile, settings
├── components/
│   ├── pos/            Product grid, cart, scanner
│   ├── inventory/      Inventory table, batch records, CSV import, QR labels
│   └── general/        Shared inputs, toast, file upload
├── hooks/              Inventory data, filters, CSV import, PDF export
├── lib/                Supabase client and PSGC location lookups
├── types/              Shared TypeScript types
└── utils/              Date formatting and CSV validation
```

`src/App.tsx` defines the routes. Everything except the sign-in page requires a logged-in user.

## Deployment

The app builds to static files. `vercel.json` sends every path to `index.html`, so refreshing a page such as `/inventory` works on Vercel. Set the three `VITE_` variables in the hosting dashboard before building, and set the backend's `FRONTEND_URL` to the deployed address.

## Team

- [KRMeeag](https://github.com/KRMeeag)
- [Kenzhu-A](https://github.com/Kenzhu-A)
- [reivenplusgit](https://github.com/reivenplusgit)
