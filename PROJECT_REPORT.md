# FOODLY
## Food Booking and Delivery Web Application

### Project Report

**Submitted by:** [Student name]  
**Registration / roll number:** [Registration number]  
**Programme and department:** [Programme / department]  
**Project guide:** [Guide name]  
**Institution:** [Institution name]  
**Academic year:** [Academic year]

---

## Table of Contents

1. [Abstract](#1-abstract)
2. [Chapter 1: Introduction](#2-chapter-1-introduction)
3. [Chapter 2: System Analysis](#3-chapter-2-system-analysis)
4. [Chapter 3: System Design](#4-chapter-3-system-design)
5. [Chapter 4: System Modules](#5-chapter-4-system-modules)
6. [Chapter 5: Technology Used](#6-chapter-5-technology-used)
7. [Chapter 6: Implementation](#7-chapter-6-implementation)
8. [Chapter 7: Source Code](#8-chapter-7-source-code)
9. [Chapter 8: Testing](#9-chapter-8-testing)
10. [Chapter 9: Results and Screenshots](#10-chapter-9-results-and-screenshots)
11. [Chapter 10: Advantages, Limitations and Future Scope](#11-chapter-10-advantages-limitations-and-future-scope)
12. [Chapter 11: Conclusion](#12-chapter-11-conclusion)
13. [Chapter 12: References](#13-chapter-12-references)

---

## 1. ABSTRACT

Foodly is a web-based food booking application that brings restaurant discovery, menu browsing, food ordering, table reservations and delivery tracking together in one place. Customers can browse the service without signing in, then create an account using an email address and password when they want to access the account features. Google sign-in and email-based password recovery are also available when the site administrator has configured the required services.

The customer interface is built with React and TypeScript. An Express server handles account authentication, delivery orders, rider operations and Razorpay test payments. Socket.IO supports live delivery-status updates. The project demonstrates how these components can work together in a single application.

Foodly is currently a local prototype rather than a production service. Account, session, rider and order records are held in server memory and are cleared when the server restarts. Several customer preferences and histories are stored in the browser. The application therefore provides a useful foundation for further development, but would need persistent storage, production security controls and full end-to-end testing before deployment.

## 2. CHAPTER 1: INTRODUCTION

### 1.1 Background

Finding a restaurant, choosing a meal, arranging a delivery and following an order are related tasks, but are often handled through separate services. Foodly explores a more connected experience by bringing these activities into one browser-based application. It also includes a separate portal for delivery partners, so customer and rider tasks remain distinct.

### 1.2 Problem statement

The project focuses on the challenge of presenting common food-booking tasks through a straightforward and consistent interface. The application is intended to help users move from discovering a restaurant to selecting a meal, submitting a delivery or reservation request, and viewing delivery progress.

### 1.3 Objectives

The objectives of Foodly are to:

- Provide a responsive interface for restaurant and menu discovery.
- Support cart management, checkout and delivery details.
- Allow customers to submit table reservation requests.
- Provide customer registration and sign-in using email and password.
- Offer optional Google sign-in and email-based password recovery.
- Demonstrate test payment processing and delivery-status updates.
- Provide a rider workflow for accepting orders and updating their status.

### 1.4 Scope

Foodly is a demonstration application intended to run locally. It covers the customer-facing food-booking experience and a basic delivery-partner workflow. The current scope does not include a persistent production database, restaurant-owner administration, live GPS tracking or a complete dispatch system. Customer sign-in is optional; users can browse the site without an account.

## 3. CHAPTER 2: SYSTEM ANALYSIS

### 2.1 Existing approach

In many food-ordering experiences, restaurant discovery, reservations, payment and delivery updates are separate steps. When these activities are split across different systems, users may need to repeat information or switch between interfaces to complete a meal booking.

### 2.2 Proposed system

Foodly brings restaurant discovery, menu browsing, ordering, table requests and delivery tracking into one application. Customers can create an account with their email address as their user ID, sign in with email and password, or use Google sign-in when it is configured. A customer who forgets their password can request a one-time code to the registered email address.

### 2.3 Functional requirements

The application supports the following functions:

1. Search and filter the available restaurants and dishes.
2. Add dishes to a cart, adjust quantities and review the calculated total.
3. Submit customer and delivery details to create a delivery order.
4. Create and verify Razorpay test payment orders when credentials are configured.
5. Submit a table request with a date, time, table, guest count and selected dishes.
6. Register and sign in to a customer account using an email address and password.
7. Sign in with Google when a valid OAuth client ID is configured.
8. Request and verify a password-reset code when email delivery is configured.
9. Register and sign in as a rider, claim an order and update its delivery status.
10. Receive order-status changes through Socket.IO.

### 2.4 Non-functional requirements

| Requirement | Application approach |
|---|---|
| Usability | Clear navigation, form feedback and responsive page layouts |
| Security | Server-side password hashing, Google token verification and expiring reset codes |
| Reliability | Invalid credentials and unavailable integrations return explicit errors |
| Maintainability | Customer interface, authentication dialog and API are kept in separate modules |
| Compatibility | Built with browser-based technologies and a Node.js server runtime |

### 2.5 Feasibility

The project uses established JavaScript and TypeScript tools and can be started locally through npm scripts. Google Identity Services, Resend and Razorpay are optional integrations: each requires configuration by the site administrator. The application is technically suitable for further development, though a production release would require additional storage, operational and security work.

## 4. CHAPTER 3: SYSTEM DESIGN

### 3.1 Architecture

Foodly follows a client-server design. The browser renders the React interface and sends JSON requests to an Express API. Socket.IO provides a separate channel for delivery updates. Where enabled, the server communicates with Google for identity-token verification, Resend for password-reset email and Razorpay for test payment operations.

The current prototype stores account, session, rider and order records in server memory. Selected preferences and customer histories are stored in browser local storage. This storage arrangement is suitable for a local demonstration, but it does not preserve server-side data across restarts.

### 3.2 Main components

| Component | Responsibility |
|---|---|
| `src/App.tsx` | Main customer experience, application state and navigation |
| `src/AuthDialog.tsx` | Customer registration, sign-in, Google sign-in and password recovery |
| `src/RiderPortal.tsx` | Rider registration, sign-in and order-status workflow |
| `src/styles.css` | Application styling and responsive layouts |
| `server/index.js` | Express API, authentication, payment routes and Socket.IO server |
| `vite.config.ts` | Local development proxy for API and Socket.IO requests |

### 3.3 Customer authentication

#### Email registration and sign-in

During registration, the customer submits a name, email address and password. The server trims and normalizes the email address, validates the submitted values, and hashes the password with Node.js `scrypt` and a random salt. When registration or sign-in succeeds, the server returns a random session token and public account details. The browser stores the token locally and uses it to restore the session.

#### Google sign-in

When Google sign-in is configured, Google Identity Services supplies an ID token to the browser. The browser sends that token to the Foodly API. The server verifies it with Google and checks the audience, issuer and verified email before signing the customer in.

#### Password recovery

The customer enters the email address used as their account ID. If Resend is configured, the server sends a six-digit reset code to that address. The server stores only a hash of the code. Codes expire after ten minutes and can be checked up to five times. A valid code allows the customer to set a new password, after which existing sessions for that account are revoked.

### 3.4 Data flow

```text
Customer browser
  ├── React interface ── HTTP/JSON ── Express API
  ├── Socket.IO client ───────────── Socket.IO server
  └── Google Identity Services
                                        ├── Google token verification
                                        ├── Resend reset-code email
                                        └── Razorpay test payments
```

### 3.5 Security and storage considerations

Customer passwords are not stored in plaintext. Passwords and reset codes are hashed by the server, and comparisons use timing-safe checks. Customer sessions expire after seven days, but are held in server memory and are lost if the server restarts. In this prototype, the browser stores the session token in local storage.

Before production use, the application should move to persistent storage, use HTTPS and secure HttpOnly cookies, add rate limiting and email verification, and establish monitoring and retention policies. The account-recovery process should also be reviewed for the needs of the intended users.

## 5. CHAPTER 4: SYSTEM MODULES

### 4.1 Restaurant discovery

The discovery page presents restaurant cards and lets customers search or filter the available options by category.

### 4.2 Menu and cart

Customers can browse dishes by menu category, add items to the cart and change quantities. The cart calculates the food subtotal, delivery fee, any applicable discount and final payable amount.

### 4.3 Customer account

The account module supports registration, email-and-password sign-in, optional Google sign-in, session restoration and sign-out. It also provides password recovery through a code sent to the registered email address when the email service is configured.

### 4.4 Checkout and payments

Checkout collects customer and delivery details and creates a delivery order. The server can create and verify Razorpay orders in test mode when the required credentials are present.

### 4.5 Table reservations

Customers can select a table, date, time, number of guests and dishes, then submit a table request. Reservation history in the current prototype is browser-local.

### 4.6 Delivery tracking

The tracking view presents the current delivery status and its update history. The customer browser joins the relevant Socket.IO room to receive status updates.

### 4.7 Rider portal

The rider portal provides rider registration and sign-in, displays available orders, and supports claiming orders and updating their status through pickup, en route and delivery completion.

### 4.8 Feedback and newsletter

The application includes customer feedback and newsletter-signup demonstrations. These records are stored in the current browser and are not submitted to a persistent backend.

## 6. CHAPTER 5: TECHNOLOGY USED

| Technology | Role in the project |
|---|---|
| React 18 | Builds the component-based user interface |
| TypeScript | Adds static types to the frontend |
| Vite | Runs the local development server and bundles the production frontend |
| Node.js | Runs the server-side application |
| Express | Provides REST API routes and request handling |
| Socket.IO | Delivers realtime order-status updates |
| Node.js `crypto` | Hashes passwords and reset codes, generates identifiers and verifies payment signatures |
| Google Identity Services | Enables optional Google account sign-in |
| Resend API | Sends optional password-reset email |
| Razorpay SDK | Supports test payment order creation |
| `lucide-react` | Provides interface icons |
| CSS | Defines the visual design and responsive layouts |

## 7. CHAPTER 6: IMPLEMENTATION

### 6.1 Frontend implementation

`src/App.tsx` coordinates the main customer experience and manages its application state. The account option is available in desktop navigation and in the mobile information menu. `src/AuthDialog.tsx` presents the registration, sign-in and recovery forms, then communicates with the API using JSON requests.

The interface supports optional integrations without exposing their secret credentials to the browser. For example, the server returns the public Google client ID when configured, while Google token verification takes place on the server.

### 6.2 Backend implementation

The Express application in `server/index.js` validates account requests and handles registration, sign-in, session restoration, sign-out, Google identity verification and password recovery. A successful account operation returns only public customer details and a session token; password hashes and salts remain server-side.

The same server also provides delivery-order and rider routes, creates and verifies Razorpay test orders, and emits delivery updates through Socket.IO.

### 6.3 Authentication API

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/auth/config` | GET | Returns optional Google sign-in configuration |
| `/api/auth/register` | POST | Creates an email/password account |
| `/api/auth/login` | POST | Authenticates an email/password account |
| `/api/auth/google` | POST | Verifies a Google ID token and signs in |
| `/api/auth/session` | GET | Restores an authenticated customer session |
| `/api/auth/logout` | POST | Revokes the current customer session |
| `/api/auth/forgot-password` | POST | Sends a reset code when email delivery is configured |
| `/api/auth/reset-password` | POST | Verifies a reset code and changes the password |

### 6.4 Configuration

The server reads configuration from `.env`. `GOOGLE_CLIENT_ID` enables Google sign-in. `RESEND_API_KEY` and `EMAIL_FROM` enable password-reset email and require a verified sender. Razorpay test payments use `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`. Real credentials should be kept out of source control.

## 8. CHAPTER 7: SOURCE CODE

The main implementation files are `src/App.tsx`, `src/AuthDialog.tsx`, `src/RiderPortal.tsx`, `src/styles.css` and `server/index.js`. Together, they contain the customer interface, account workflows, rider portal, responsive styling and API implementation.

The following server-side excerpt shows how a password is hashed using a random salt:

```js
function hashPassword(password, salt = crypto.randomBytes(16).toString('hex')) {
  return {
    salt,
    passwordHash: crypto.scryptSync(password, salt, 64).toString('hex'),
  }
}
```

The server stores the salt and derived hash, not the original password. At sign-in, it derives a hash from the submitted password and compares the result with the stored hash using `crypto.timingSafeEqual`. This excerpt illustrates the approach; request validation, account handling and error responses are implemented elsewhere in the server file.

## 9. CHAPTER 8: TESTING

### 8.1 Build and syntax verification

The production build was run with `npm run build`. TypeScript compilation and Vite bundling completed successfully. The server syntax check, `node --check server/index.js`, also completed successfully.

### 8.2 Authentication API tests

The following smoke tests were performed against the local API:

| Test case | Expected behavior | Result |
|---|---|---|
| Register a new email account | Return account details and a session token | Passed |
| Sign in using a different email letter case | Authenticate the same account | Passed |
| Register an email that already has an account | Reject the request with HTTP 409 | Passed |
| Sign in with an incorrect password | Reject the request with HTTP 401 | Passed |
| Restore an authenticated session | Return the account's public details | Passed |
| Sign out and reuse the revoked token | Reject the session request with HTTP 401 | Passed |
| Read configuration without Google credentials | Report Google sign-in as unconfigured | Passed |

### 8.3 Testing limitations

These checks cover the production build, server syntax and basic account API behavior; they are not a complete automated test suite. Google sign-in and email delivery require external credentials and were not tested end-to-end. Browser-based visual testing and live Razorpay transactions were also outside the scope of these checks.

## 10. CHAPTER 9: RESULTS AND SCREENSHOTS

### 9.1 Results

The local application builds successfully, and the tested account lifecycle behaves as expected. The API accepts new registrations, treats email addresses case-insensitively, rejects duplicate accounts and incorrect passwords, restores authenticated sessions and revokes sessions on sign-out.

### 9.2 Screenshots

Screenshots of the running application were not captured during the preparation of this report. For a final academic submission, insert genuine screenshots in the spaces below and use the captions provided.

**Figure 1. Foodly home page showing restaurant discovery and menu**  
*[Insert a screenshot captured from the running application.]*

**Figure 2. Customer sign-in dialog showing email/password and Google options**  
*[Insert a screenshot captured from the running application. Google sign-in is visible only when configured.]*

**Figure 3. Customer registration dialog**  
*[Insert a screenshot captured from the running application.]*

**Figure 4. Password-recovery flow**  
*[Insert a screenshot captured from the running application. Email recovery requires Resend configuration.]*

**Figure 5. Rider portal or delivery-tracking view**  
*[Insert a screenshot captured from the running application.]*

## 11. CHAPTER 10: ADVANTAGES, LIMITATIONS AND FUTURE SCOPE

### 10.1 Advantages

- Brings restaurant discovery, ordering, reservations and delivery tracking into one interface.
- Provides customer registration and sign-in with email and password.
- Supports Google sign-in and email-based password recovery when configured.
- Hashes passwords on the server rather than storing them in plaintext.
- Separates the customer experience from the rider workflow.
- Uses Socket.IO to deliver order-status updates.
- Uses a development toolchain that supports a straightforward local build.

### 10.2 Limitations

- Customer accounts, sessions, riders and delivery orders are stored in server memory and are lost when the server restarts.
- Google sign-in requires a configured OAuth client ID.
- Password recovery requires a configured Resend account and verified sender.
- The customer session token is stored in browser local storage in this prototype.
- Signing in is optional; the browsing experience is not restricted to authenticated customers.
- Razorpay is used for test integration, not production payments.
- Feedback, newsletter signups, addresses and some histories are browser-local demonstrations.
- The application does not include live GPS tracking or a production restaurant/order-management service.

### 10.3 Future scope

The next stage of development could introduce a persistent database for accounts, sessions, reservations and orders. Production readiness would also require secure cookie-based sessions, HTTPS, email verification, authentication rate limits and audit logging. Other worthwhile extensions include recovery for customers who lose access to their registered email, payment webhooks, restaurant-owner tools, map-based dispatch and automated accessibility and integration tests.

## 12. CHAPTER 11: CONCLUSION

Foodly brings several parts of the food-booking journey into one web application: restaurant discovery, menu selection, cart and checkout, table requests, customer accounts, rider operations and delivery tracking. The customer account feature supports email/password registration and sign-in, optional Google identity verification and email-based password reset when the relevant services are configured.

The production build and account API smoke tests confirm that the core prototype works as intended in the tested scenarios. Foodly is therefore a practical foundation for further development. Before it can be used as a production service, its in-memory data model and prototype session storage should be replaced with persistent, production-ready infrastructure, and the external integrations should be tested in their configured environments.

## 13. CHAPTER 12: REFERENCES

1. React documentation. <https://react.dev/learn>
2. TypeScript documentation. <https://www.typescriptlang.org/docs/>
3. Vite documentation. <https://vite.dev/guide/>
4. Express documentation. <https://expressjs.com/>
5. Socket.IO documentation. <https://socket.io/docs/v4/>
6. Node.js Crypto documentation. <https://nodejs.org/api/crypto.html>
7. Google Identity Services for the web. <https://developers.google.com/identity/gsi/web>
8. Resend API reference: Send Email. <https://resend.com/docs/api-reference/emails/send-email>
9. Razorpay Orders API. <https://razorpay.com/docs/api/orders/>
