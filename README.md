# Shaheen Bagh Fitness Club — Node.js + SQLite Edition

A self-contained local gym website and management demo using Node.js built-in `node:sqlite`, plain HTML/CSS/JavaScript and no third-party npm packages.

## Requirements
- Node.js 22.5 or newer (the project was designed for the Node 22 `node:sqlite` API).
- Windows 10/11, PowerShell.

## Start
1. Extract this ZIP to a folder such as `C:\Users\AFZAL\Downloads\Shaheen_Bagh_Fitness_Club_Node_SQLite`.
2. Open PowerShell in the extracted folder.
3. Run:

```powershell
node --version
node server.js
```

4. Open `http://127.0.0.1:3000`.

No `npm install`, PostgreSQL, Prisma, `.env`, or build step is required. Node may show an ExperimentalWarning for `node:sqlite`; this is expected with Node 22 and is not an application error.

## Demo accounts
**Admin**
- Email: `owner@shaheenfitness.local`
- Password: `ChangeMe123!`

**Customer**
- Email: `customer@shaheenfitness.local`
- Password: `Customer123!`

Change the demo admin password before using the app with real customer information. This local demo is not hardened for public internet deployment.

## Included features
### Customer website
- Home, Membership, Store, Offers and Contact sections
- Product listing, category filter and search
- Shopping cart and demo order placement
- Customer registration/login and order history
- Membership plan enquiry and enquiry form
- Offers loaded from the database

### Admin panel
- Dashboard summary
- Add/edit/hide products, image upload, price and stock
- Add/edit/hide membership plans and benefits
- Create/edit/hide offers and upload banner images
- View customers, orders and enquiries
- Update enquiry/order status
- View and add gym shifts, including Ladies Only 11:00–16:00

## Data and images
- SQLite database is created automatically at `db/shaheen_fitness.sqlite`.
- Uploaded images are stored in `uploads/`.
- Keep the `db` and `uploads` folders when backing up the app.
- Demo products and offers use remote sample image URLs; uploaded images are stored locally.

## Important demo limitations
- Checkout creates a local demo order with `PAY_ON_PICKUP`; no Razorpay/card/UPI payment is processed.
- Membership plans are displayed and editable; online membership purchase, renewals and QR check-in are not part of this local demo yet.
- Staff accounts/role permissions, WhatsApp/SMS, cloud image storage, GST invoices, refunds and production deployment controls are not implemented.
- Product and offer image upload accepts PNG/JPG/WEBP up to 4 MB.
- External sample images and Google Fonts need internet access. Replace them with club photos through Admin uploads for products and offers; homepage hero/gallery photos are currently sample image URLs and can be changed in `public/index.html`.

## Backup
Stop the server with `Ctrl+C`, then copy the complete project folder. The SQLite database and uploaded images are inside `db/` and `uploads/`.

## Reset demo data
Do not delete the database if it contains data you want to keep. For a fresh demo only, stop the server and delete `db/shaheen_fitness.sqlite`; the next start will recreate and seed it.
