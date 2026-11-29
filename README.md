# Foodly

Foodly is a responsive React + TypeScript food discovery and booking experience. The current frontend prototype includes restaurant search and filtering, favourites, delivery bag management, table reservation, and a promotional spotlight section.

## Run locally

```bash
npm install
npm run dev
```

This starts both the Vite frontend and the payment API server. Vite forwards `/api` requests to the server on port `4242`.

## Customer accounts

- The **Sign in** link lets customers register with a name, email address, and password, or sign in with email/password or Google. The email address is the account user ID.
- **Forgot your password?** sends a one-time six-digit code to the registered email. Codes expire after 10 minutes and allow up to five attempts.
- To enable Google sign-in, create a Google OAuth **Web application** client ID and set `GOOGLE_CLIENT_ID` in `.env`. Add the site's origin to the authorized JavaScript origins in Google Cloud.
- To enable password recovery, set `RESEND_API_KEY` and `EMAIL_FROM` in `.env`. Verify the sender domain/address with Resend. If these are not configured, email recovery will report that it is unavailable.

Customer accounts, rider accounts, and delivery orders are stored in local SQLite by default, in `server/data/foodly.sqlite`. To use MySQL instead, create the database (for example, `CREATE DATABASE foodly CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`) and set `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DATABASE` in `.env`; MySQL requires an explicit user and password. The server creates the required tables and indexes on startup. To copy existing SQLite records, back up the SQLite file, configure MySQL, and run `npm run migrate:sqlite` once against an empty MySQL database. The command keeps the source file unchanged. Set `FOODLY_DATABASE_PATH` to use a different SQLite file. Passwords are stored as salted hashes. Customer and staff sessions are held in memory, so users must sign in again after a server restart.

Signed-in customers can use **My orders** to view their order history, payment status, and restaurant confirmation. Guest orders can still be tracked after checkout but are not attached to an account history.

## Staff order confirmations

The **Staff login** link opens the dedicated `/staff` page, separate from customer sign-in and ordering. Set `STAFF_EMAIL` and `STAFF_PASSWORD` in `.env`; the password must be at least 12 characters. Staff can request an account on the staff page and choose their own email and password. Requests remain pending until the primary staff account approves them; only approved staff can access orders and reports. Passwords are stored as salted hashes in the database. Staff can review all delivery orders and use **Confirm restaurant order** or **Reject**. Confirmation updates the customer's live order tracker, and only confirmed orders become available to riders.

For local development, if `STAFF_EMAIL` and `STAFF_PASSWORD` are not set, use username `staff@foodly.com` and password `FoodlyStaff123!`. Change both values in `.env` before deploying.

## Delivery and rider demo

- Customers can give saved delivery locations custom names (for example Home, Office, or Gym), select one from the navbar or checkout, and see the current delivery address in the navbar. Saved addresses are stored in the current browser.
- The **Rider login** link opens a separate delivery-partner account flow. Riders can accept available confirmed orders, call customers, open the destination in Google Maps, update pickup/on-the-way status, and complete deliveries with the customer's six-digit on-screen OTP or a JPG/PNG/WebP photo (up to 1 MB).
- After a rider accepts an order, the assigned rider and customer can call each other from their delivery tracking/order screens. Customer phone numbers are hidden from unassigned riders and public tracking responses.
- For an active delivery, both the customer and assigned rider can opt in to share their device's live location. The map uses OpenStreetMap tiles and shows the latest shared positions; sharing can be stopped at any time. Browser geolocation requires permission and a secure context (HTTPS or localhost).
- The rider dashboard shows active orders, completed-order history, daily/monthly totals, and a switchable per-day/per-month earnings breakdown. Earnings are calculated from each order's delivery fee.
- Delivery status changes are sent to the customer through Socket.IO. Statuses no longer advance automatically; a signed-in rider updates them.

This is a local prototype, not a production dispatch system. Rider accounts and delivery orders persist in MySQL, but rider and customer sessions reset on server restart. Rider registration is open, OTPs are shown in the customer's browser (not sent by SMS), addresses are browser-local, and live locations are held in memory only while the server is running. Delivery proof photos are stored in the order database; before launch, add approved rider onboarding, an SMS/OTP provider, private proof-image storage, and production authorization, privacy, and retention controls.

## Razorpay test payments

1. Create a Razorpay account and copy the **Test Mode** API credentials.
2. Copy `.env.example` to `.env` and set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
3. Run `npm run dev`.
4. Add an item, continue to checkout, and choose UPI or Card. Razorpay Checkout will open.

The secret key is used only by `server/index.js`. The backend creates the Razorpay order and verifies the returned signature at `/api/payments/verify`; it is never exposed to the browser. Do not commit `.env`. This is a local test integration; add payment-provider webhooks, HTTPS, and production security controls before launch. If payment verification succeeds but saving the order fails, do not retry the payment; contact the site operator with the payment reference.

## Checks

Run `npm test` for the persistence and API tests and `npm run build` for the TypeScript check and production build.
