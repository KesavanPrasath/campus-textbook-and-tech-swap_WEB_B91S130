###Campus Textbook & Tech Swap###

A full-stack MERN (MongoDB Atlas, Express, React + Vite, Node.js) web application built for university students to list, browse, edit, delete, and coordinate exchanges of used textbooks, lab equipment, and tech accessories across Textbook, Tech, and Other categories.

•	Module: B9IS130 – Web Development for Information Systems (Dublin Business School)
•	Author: Kesavan Prasath Kathireshan (Student ID: 20101776)
•	Module Leader: Dr. Obinna Izima
•	GitHub Repository: KesavanPrasath/campus-textbook-and-tech-swap_WEB_B91S130
•	Live Frontend (Vercel): campus-textbook-and-tech-swap-web-b.vercel.app
•	Live Backend API (Render): campus-textbook-and-tech-swap-web-b91s130.onrender.com

Table of Contents

1.	Overview
2.	System Architecture & Tech Stack
3.	Application Views & Features
4.	Local Setup Instructions
5.	Directory Layout
6.	Backend Architecture & API Endpoints
7.	Database Schemas (MongoDB Atlas)
8.	Cloud Deployment & Key Debugging Lesson
9.	Verification, Limitations & AI Disclosure

__________________________________________________________________

1. Overview

At the end of every semester, university students often end up with textbooks, calculators, cables, monitors, and small electronics they no longer need, while incoming students face high upfront costs for the same gear. Relying on scattered group chats or physical noticeboards makes items hard to browse by category and leaves buyer–seller conversations disconnected from specific listings.

Campus Textbook & Tech Swap addresses this with a dedicated campus marketplace:

•	Full-Stack MERN Architecture: Built with React (Vite), Node.js, Express, and MongoDB Atlas via Mongoose.
•	Student Accounts & Ownership Enforcement: Registration and login with salted password hashing, JWT Bearer authentication, and backend ownership checks on item updates and deletions.
•	Categorised Listing CRUD: Create, view, edit, and delete listings organised under Textbook, Tech, and Other categories, including graceful empty states when no items match or are listed yet.
•	Persistent Buyer–Seller Inbox: Asynchronous message threads (MessageThread) linked to listings and participants so buyers and sellers can coordinate exchanges inside the app.
•	Centralised API & Auth Interceptor: A shared Axios client (client/src/api.js) that normalises VITE_API_URL to target /api and attaches Authorization: Bearer <token> from localStorage.

(Out of scope for this coursework build: in-app payment processing/escrow, institutional SSO, and real-time WebSocket push notifications.)


2. System Architecture & Tech Stack

The platform uses a decoupled three-tier cloud architecture over HTTPS:

| Layer | Technology / Service | Role in Campus Swap |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, Axios | Single-page application served on Vercel with client-side route rewrites (`vercel.json`) and centralised `/api` request handling. |
| **Backend** | Node.js, Express | Stateless REST API deployed on Render, handling routing, payload validation, JWT middleware, and Mongoose queries. |
| **Database** | MongoDB Atlas + Mongoose | Cloud-hosted cluster (`CampusSwapCluster` / `campus_swap`, MongoDB v8.0.39) storing users, items, and `messagethreads`. |
| **Security & Auth** | `jsonwebtoken`, salted password hashing, env vars | Protects private mutations, enforces item ownership, and keeps secrets out of source control via environment variables. |


3. Application Views & Features
   
3.1 Authentication (Register & Login)
•	Students can register a new account or sign in with existing credentials.
•	Passwords are hashed before storage rather than saved in plain text, and successful login returns a signed JWT stored in localStorage and attached automatically via the Axios request interceptor.
•	Logging out clears client session state/token, and protected API routes reject missing or invalid tokens.

3.2 Marketplace Browse & Navigation
•	Displays available listings across Textbook, Tech, and Other categories with clear navigation (Marketplace, + Post Item, Login / Register / Logout, and an Inbox indicator).
•	Includes graceful empty-state messaging (such as "No items listed yet. Be the first to post!") when a fresh deployment or filter has no listings.

3.3 Create, Edit & Delete Listings (+ Post Item / EditItem.jsx)
•	Signed-in students can post new items with details such as title, category (Textbook, Tech, Other), condition, price/swap notes, and description.
•	Listing owners can edit existing items or delete listings no longer available; the backend verifies both record existence and seller ownership before allowing modifications.

3.4 Buyer–Seller Inbox Messaging
•	Buyers and sellers can start and continue saved message threads tied to listings and participants, persisted in MongoDB Atlas across page reloads and sessions.
•	Uses database-backed REST persistence rather than persistent WebSockets so conversations remain reliable across free-tier hosting restarts.

4. Local Setup Instructions

Prerequisites
•	Node.js and npm
•	Git
•	A MongoDB Atlas cluster (or local MongoDB instance)

1. Clone the Repository

git clone https://github.com/KesavanPrasath/campus-textbook-and-tech-swap_WEB_B91S130.git
cd campus-textbook-and-tech-swap_WEB_B91S130

2. Configure & Start the Backend API

Create a .env file with your environment variables (never commit .env to Git):

PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_signing_secret


Install root dependencies and start the server:
npm install
node server.js


3. Configure & Start the Frontend Client

Create a .env file inside client/:
VITE_API_URL=http://localhost:5000


Install client dependencies and run the Vite development server:

cd client
npm install
npm run dev

5. Directory Layout

campus-textbook-and-tech-swap_WEB_B91S130/
├── client/                  # React + Vite frontend (deployed on Vercel)
│   └── src/
│       ├── api.js           # Centralised Axios client, /api normalisation & Bearer token interceptor
│       └── ...              # Marketplace views, auth forms, EditItem.jsx, and Inbox UI
├── server/                  # Modular Express backend structure
│   ├── config/              # Database connection setup
│   ├── controllers/         # Auth, item CRUD, and messaging handlers
│   ├── middleware/          # authMiddleware.js (JWT verification)
│   ├── models/              # Mongoose schemas (User.js, Item.js, MessageThread.js)
│   └── routes/              # authRoutes.js, itemRoutes.js, messageRoutes.js
├── server.js                # Express server entry point
└── README.md


6. Backend Architecture & API Endpoints

The backend separates HTTP routing, authentication middleware, controllers, and Mongoose models to keep endpoints predictable and easy to inspect in browser developer tools.

| Method | Endpoint Path | Access Control | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Registers a new student user account with hashed password |
| `POST` | `/api/auth/login` | Public | Authenticates credentials and issues a signed JWT |
| `GET` | `/api/items` | Public / Auth | Retrieves available listings across Textbook, Tech, and Other |
| `POST` | `/api/items` | Authenticated (JWT) | Creates a new item listing persisted in MongoDB Atlas |
| `PUT` / `PATCH` | `/api/items/:id` | Authenticated (Owner) | Updates an existing item listing after ownership verification |
| `DELETE` | `/api/items/:id` | Authenticated (Owner) | Deletes an item listing after ownership verification |
| `GET` / `POST` | `/api/messages` | Authenticated (JWT) | Retrieves or creates persistent buyer–seller message threads |


7. Database Schemas (MongoDB Atlas)
   
MongoDB Atlas (CampusSwapCluster -> campus_swap) stores data across three core Mongoose collections:
•	users (User.js): Student name, unique email address, hashed password, role/profile fields, and timestamps; referenced by listings and message threads.
•	items (Item.js): Listing title, category (Textbook, Tech, Other), condition, price/swap details, description, availability, seller/owner reference, and timestamps.
•	messagethreads (MessageThread.js): Referenced listing and buyer/seller participants alongside embedded ordered messages (sender, body, timestamp) so conversations stay compact and easy to load per thread.

8. Cloud Deployment & Key Debugging Lesson
   
•	Frontend (Vercel): Connected to the main branch with client as the root directory, Vite build settings, environment variable VITE_API_URL, and vercel.json rewrites for client-side routes such as /login and /register.
•	Backend (Render): Deployed as a Node.js web service running node server.js with MONGO_URI and JWT_SECRET configured in Render's environment settings and CORS enabled for cross-origin frontend requests.
•	Database (MongoDB Atlas): Connected via Mongoose using environment-injected credentials and network access rules allowing cloud connections.

Debugging Case Study: Resolving the 404 /api Route Mismatch

After initial cloud deployment, submitting the registration form returned an HTTP 404 Not Found (Cannot POST /auth/register) even though the 204 CORS preflight succeeded. Inspecting Chrome DevTools Network and HAR logs showed that VITE_API_URL on Vercel pointed to the Render root URL without /api, while Express mounted auth routes under /api/auth. Normalising trailing slashes and appending /api in client/src/api.js resolved the issue—subsequent registration returned HTTP 201 Created, and item and message endpoints returned HTTP 200 OK.

9. Verification, Limitations & AI Disclosure
Verification & Honest Limitations

•	Testing Approach: Verified end-to-end user flows (registration, login, item CRUD across categories, and buyer–seller messaging) alongside browser DevTools Network/Console checks and live cloud smoke tests. Automated unit/integration test suites (such as Jest, Vitest, or Supertest) are not yet included in the repository.
•	Operational & Security Trade-Offs: Render's free tier spins down after inactivity (causing ~30–60s cold starts), free Atlas M0 clusters have bounded storage and no automated backups enabled, localStorage JWTs cannot be revoked individually before expiry without additional token/denylist mechanics, and rate-limiting/brute-force controls are minimal.
•	Privacy & Ethics: Collects only data needed for accounts, listings, and messages (aligned with GDPR data-minimisation principles), excludes secrets via .gitignore, and uses semantic UI labels and contrast practices.

Academic Integrity & AI Disclosure

Developed independently for B9IS130 Continuous Assessment 1 at Dublin Business School. In accordance with academic integrity guidelines and Section 8.5 of the accompanying report, an AI assistant was used transparently as a technical sounding board for error/HTTP status troubleshooting (including the /api baseURL routing issue), architectural trade-off review, and documentation refinement, while all design choices, repository integration, live testing, and cloud deployments were carried out by the author.












