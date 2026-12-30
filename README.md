# Dealvanta — website + AI-assisted product admin

This project now contains:
- Responsive public storefront (`index.html`, `styles.css`, `app.js`).
- Admin dashboard (`admin.html`, `admin.css`, `admin.js`).
- Browser-side PDF text extraction using PDF.js.
- AI catalogue organisation through a Cloudflare Workers AI binding.
- Cloudflare Worker API with admin-token protection and a D1 product database.
- CSV/JSON import support, manual review, JSON export and bulk publishing.

## Important behaviour and limitations

1. The admin dashboard does **not** blindly publish AI output. It creates a review queue. Review product names, categories, retailer names, prices and links; tick Approve; then publish.
2. The AI prompt instructs the model not to invent missing information. Still, AI can make mistakes, so verify every field before publishing.
3. PDF import extracts selectable text. Scanned/image-only PDFs need OCR, which this version does not include. Very large PDFs are split into text chunks for processing; products repeated across chunks are deduplicated by name in the browser.
4. The AI feature uses Cloudflare Workers AI. Account eligibility, model availability, free allowances and terms can change. The project does not guarantee unlimited free AI processing. Check Cloudflare's current pricing/limits before relying on it.
5. A product only publishes if it has a name, category, and at least one retailer offer with a positive price. Missing information must be fixed manually.
6. Product image upload is not included yet. The schema supports an emoji and specifications; image management can be added in a later milestone.
7. The initial nine products in `app.js` are demo placeholders. They are shown only when the API has no published catalogue. Remove/replace those sample records before a public launch.
8. Use retailer prices, product images, links and feeds only when permitted by the retailer/partner terms. Do not describe extracted prices as live unless a permitted source updates and verifies them.

## A. Deploy the public website free

1. Upload the contents of this folder to a GitHub repository (keep the folder structure).
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository. Framework preset: **None**. Build command: leave empty. Build output directory: `/` or `.`.
4. Deploy. Cloudflare provides a free `*.pages.dev` subdomain. A custom domain normally costs money.

The storefront works in preview mode without the backend, using the sample catalogue.

## B. Create the D1 database and Worker API

You need Node.js/npm on your computer. Open a terminal in the `worker` folder.

1. Install Wrangler if needed: `npm install -g wrangler`.
2. Sign in: `npx wrangler login`.
3. Create the database: `npx wrangler d1 create dealvanta-db`.
4. Cloudflare prints a database ID. Open `wrangler.toml` and replace `REPLACE_WITH_YOUR_D1_DATABASE_ID` with that ID.
5. Create the tables: `npx wrangler d1 execute dealvanta-db --remote --file=schema.sql`.
6. Create a long, random admin token. For example, in a terminal with OpenSSL: `openssl rand -hex 32`. Keep it private.
7. Save it as a Worker secret: `npx wrangler secret put ADMIN_TOKEN` and paste the token when prompted. Never put this token in public source code or GitHub.
8. Deploy: `npx wrangler deploy`.
9. In the Cloudflare Worker settings, confirm the **Workers AI** binding is named `AI`. The provided `wrangler.toml` includes this binding. If the dashboard requires it, add the binding there and redeploy.
10. Copy the deployed Worker URL, usually `https://dealvanta-api.<your-subdomain>.workers.dev`.

## C. Connect Pages to the Worker

1. Open `api-config.js` in the website root.
2. Set the Worker URL, for example:
   `window.DEALVANTA_API_BASE = 'https://dealvanta-api.YOUR-SUBDOMAIN.workers.dev';`
3. Commit/push this file and all project files to GitHub so Cloudflare Pages redeploys.
4. Open your Pages website and visit `/admin.html`.
5. Enter the same admin token you saved as `ADMIN_TOKEN`.
6. Upload a text-based PDF, CSV or JSON file → Extract → Organise with AI → review/edit → tick Approve → Publish.
7. Refresh the public homepage. Published catalogue products will load from D1 through the Worker API.

The Worker currently allows cross-origin API requests to support Pages and Workers on different free subdomains. Admin writes still require the secret token. For a hardened production setup, restrict allowed origins to your exact Pages domain and add Cloudflare Access/rate limits.

## CSV format

Use a header row. Suggested columns:

`name,brand,category,description,store,price,productUrl`

Each row represents one retailer offer. Multiple rows with the same product name are merged/updated by the API as the same product; the current simple CSV path sends the records through AI organisation, so for best results keep product rows grouped or use the AI review screen to confirm offers.

## JSON format

The AI endpoint expects source text and returns records shaped like:

```json
{
  "products": [
    {
      "name": "Example product",
      "brand": "Example brand",
      "category": "Electronics",
      "description": "Description copied from the source",
      "emoji": "📱",
      "specifications": {"storage": "128 GB"},
      "offers": [
        {"store": "Retailer", "price": 12345, "productUrl": "https://example.com/item", "source": "PDF import"}
      ]
    }
  ]
}
```

## Security notes

- Do not put `ADMIN_TOKEN` in `api-config.js`, HTML, JavaScript, or the GitHub repository. It belongs only in the Worker secret store and the private admin login field.
- The admin URL is not a security boundary; the Worker checks the token on every admin operation.
- Keep the token private, use a long random value, and rotate it if it is exposed.
- Before real users visit, add a privacy notice, terms, contact/complaint process, and a way to correct or remove product data.
- As the project owner is under 18, involve a parent/guardian for account ownership where required, contracts, affiliate programme applications and payment arrangements. Do not misstate age.

## Project structure

```text
dealvanta/
├── index.html
├── styles.css
├── app.js
├── api-config.js
├── admin.html
├── admin.css
├── admin.js
├── worker/
│   ├── wrangler.toml
│   ├── schema.sql
│   └── src/index.js
└── README.md
```
