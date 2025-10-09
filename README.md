# Cravings

Cravings is a MERN-based food ordering platform with three projects in this repository:

- Frontend (React + Vite): [Cravings/frontend](Cravings/frontend) — runs on port 5173
- Admin (React + Vite): [Cravings/admin](Cravings/admin) — runs on port 5174
- Backend (Express + MongoDB): [Cravings/backend](Cravings/backend) — API server (default port 4000)

Quick links:
- Backend entry: [`server.js`](Cravings/backend/server.js)
- DB connector: [`connectDB`](Cravings/backend/config/db.js)
- Backend env: [Cravings/backend/.env](Cravings/backend/.env)
- Frontend app: [`App.jsx`](Cravings/frontend/src/App.jsx)
- Frontend context: [`StoreContextProvider`](Cravings/frontend/src/Context/StoreContext.jsx)
- Frontend package: [Cravings/frontend/package.json](Cravings/frontend/package.json)
- Backend package: [Cravings/backend/package.json](Cravings/backend/package.json)
- Admin package: [Cravings/admin/package.json](Cravings/admin/package.json)

Project structure (top-level):
- `frontend/` — public-facing React app
- `admin/` — admin panel React app
- `backend/` — Express API, controllers, models, routes, uploads
  - Routes: [userRoute.js](Cravings/backend/routes/userRoute.js), [foodRoute.js](Cravings/backend/routes/foodRoute.js), [cartRoute.js](Cravings/backend/routes/cartRoute.js), [orderRoute.js](Cravings/backend/routes/orderRoute.js)

Environment variables
- Backend requires these env variables in [Cravings/backend/.env](Cravings/backend/.env):
  - `JWT_SECRET` — secret for signing JWT tokens
  - `STRIPE_SECRET_KEY` — Stripe secret key for checkout
  - `MONGODB_URI` — MongoDB connection string

Setup

1. Backend
   - Open terminal in `Cravings/backend`
   - Install deps:
     ```sh
     npm install
     ```
   - Create/update [Cravings/backend/.env](Cravings/backend/.env) with valid values
   - Start server:
     ```sh
     npm run server
     ```
   - The server starts at `http://localhost:4000` and exposes APIs implemented in:
     - [`routes/userRoute.js`](Cravings/backend/routes/userRoute.js)
     - [`routes/foodRoute.js`](Cravings/backend/routes/foodRoute.js)
     - [`routes/cartRoute.js`](Cravings/backend/routes/cartRoute.js)
     - [`routes/orderRoute.js`](Cravings/backend/routes/orderRoute.js)

2. Frontend (Customer)
   - Open terminal in `Cravings/frontend`
   - Install deps:
     ```sh
     npm install
     ```
   - Start dev server:
     ```sh
     npm run dev
     ```
   - App entry: [`src/main.jsx`](Cravings/frontend/src/main.jsx) — app runs on port 5173 by default

3. Admin Panel
   - Open terminal in `Cravings/admin`
   - Install deps:
     ```sh
     npm install
     ```
   - Start dev server:
     ```sh
     npm run dev
     ```
   - Admin entry: [`admin/src/main.jsx`](Cravings/admin/src/main.jsx) — runs on port 5174 by default

APIs (overview)
- Authentication: Login / Register — [`routes/userRoute.js`](Cravings/backend/routes/userRoute.js) → controllers in [`controllers/userController.js`](Cravings/backend/controllers/userController.js)
- Food: list / add / remove — [`routes/foodRoute.js`](Cravings/backend/routes/foodRoute.js) → controllers in [`controllers/foodController.js`](Cravings/backend/controllers/foodController.js)
- Cart: get / add / remove — [`routes/cartRoute.js`](Cravings/backend/routes/cartRoute.js) → controllers in [`controllers/cartController.js`](Cravings/backend/controllers/cartController.js)
- Orders: place (stripe), place COD, list, verify, update status — [`routes/orderRoute.js`](Cravings/backend/routes/orderRoute.js) → controllers in [`controllers/orderController.js`](Cravings/backend/controllers/orderController.js)

Notes & tips
- Image files uploaded by the admin are stored in `backend/uploads` and served at `/images` (see [`server.js`](Cravings/backend/server.js)).
- The frontend context [`StoreContextProvider`](Cravings/frontend/src/Context/StoreContext.jsx) expects the backend to be reachable at `http://localhost:4000` by default (modify `url` there if needed).
- The database connection string lives in the env and is used by [`connectDB`](Cravings/backend/config/db.js). Avoid special characters in DB user password or URL-encode them.
- Stripe checkout success/cancel redirect goes to the frontend verify page (`/verify`), implemented in [`frontend/src/pages/Verify/Verify.jsx`](Cravings/frontend/src/pages/Verify/Verify.jsx).

Troubleshooting
- DB connection issues: verify `MONGODB_URI` in [Cravings/backend/.env](Cravings/backend/.env) and network access.
- JWT errors: check `JWT_SECRET` in env and ensure tokens are saved to localStorage by frontend login flow.
- CORS: backend uses `cors()`; adjust config in [`server.js`](Cravings/backend/server.js) if needed.

License
- MIT

If you want, I can:
- expand the README with API examples (curl / Postman) or
- add a docker-compose file to run all services together.

```// filepath: Cravings/README.md
# Cravings

Cravings is a MERN-based food ordering platform with three projects in this repository:

- Frontend (React + Vite): [Cravings/frontend](Cravings/frontend) — runs on port 5173
- Admin (React + Vite): [Cravings/admin](Cravings/admin) — runs on port 5174
- Backend (Express + MongoDB): [Cravings/backend](Cravings/backend) — API server (default port 4000)

Quick links:
- Backend entry: [`server.js`](Cravings/backend/server.js)
- DB connector: [`connectDB`](Cravings/backend/config/db.js)
- Backend env: [Cravings/backend/.env](Cravings/backend/.env)
- Frontend app: [`App.jsx`](Cravings/frontend/src/App.jsx)
- Frontend context: [`StoreContextProvider`](Cravings/frontend/src/Context/StoreContext.jsx)
- Frontend package: [Cravings/frontend/package.json](Cravings/frontend/package.json)
- Backend package: [Cravings/backend/package.json](Cravings/backend/package.json)
- Admin package: [Cravings/admin/package.json](Cravings/admin/package.json)

Project structure (top-level):
- `frontend/` — public-facing React app
- `admin/` — admin panel React app
- `backend/` — Express API, controllers, models, routes, uploads
  - Routes: [userRoute.js](Cravings/backend/routes/userRoute.js), [foodRoute.js](Cravings/backend/routes/foodRoute.js), [cartRoute.js](Cravings/backend/routes/cartRoute.js), [orderRoute.js](Cravings/backend/routes/orderRoute.js)

Environment variables
- Backend requires these env variables in [Cravings/backend/.env](Cravings/backend/.env):
  - `JWT_SECRET` — secret for signing JWT tokens
  - `STRIPE_SECRET_KEY` — Stripe secret key for checkout
  - `MONGODB_URI` — MongoDB connection string

Setup

1. Backend
   - Open terminal in `Cravings/backend`
   - Install deps:
     ```sh
     npm install
     ```
   - Create/update [Cravings/backend/.env](Cravings/backend/.env) with valid values
   - Start server:
     ```sh
     npm run server
     ```
   - The server starts at `http://localhost:4000` and exposes APIs implemented in:
     - [`routes/userRoute.js`](Cravings/backend/routes/userRoute.js)
     - [`routes/foodRoute.js`](Cravings/backend/routes/foodRoute.js)
     - [`routes/cartRoute.js`](Cravings/backend/routes/cartRoute.js)
     - [`routes/orderRoute.js`](Cravings/backend/routes/orderRoute.js)

2. Frontend (Customer)
   - Open terminal in `Cravings/frontend`
   - Install deps:
     ```sh
     npm install
     ```
   - Start dev server:
     ```sh
     npm run dev
     ```
   - App entry: [`src/main.jsx`](Cravings/frontend/src/main.jsx) — app runs on port 5173 by default

3. Admin Panel
   - Open terminal in `Cravings/admin`
   - Install deps:
     ```sh
     npm install
     ```
   - Start dev server:
     ```sh
     npm run dev
     ```
   - Admin entry: [`admin/src/main.jsx`](Cravings/admin/src/main.jsx) — runs on port 5174 by default

APIs (overview)
- Authentication: Login / Register — [`routes/userRoute.js`](Cravings/backend/routes/userRoute.js) → controllers in [`controllers/userController.js`](Cravings/backend/controllers/userController.js)
- Food: list / add / remove — [`routes/foodRoute.js`](Cravings/backend/routes/foodRoute.js) → controllers in [`controllers/foodController.js`](Cravings/backend/controllers/foodController.js)
- Cart: get / add / remove — [`routes/cartRoute.js`](Cravings/backend/routes/cartRoute.js) → controllers in [`controllers/cartController.js`](Cravings/backend/controllers/cartController.js)
- Orders: place (stripe), place COD, list, verify, update status — [`routes/orderRoute.js`](Cravings/backend/routes/orderRoute.js) → controllers in [`controllers/orderController.js`](Cravings/backend/controllers/orderController.js)

Notes & tips
- Image files uploaded by the admin are stored in `backend/uploads` and served at `/images` (see [`server.js`](Cravings/backend/server.js)).
- The frontend context [`StoreContextProvider`](Cravings/frontend/src/Context/StoreContext.jsx) expects the backend to be reachable at `http://localhost:4000` by default (modify `url` there if needed).
- The database connection string lives in the env and is used by [`connectDB`](Cravings/backend/config/db.js). Avoid special characters in DB user password or URL-encode them.
- Stripe checkout success/cancel redirect goes to the frontend verify page (`/verify`), implemented in [`frontend/src/pages/Verify/Verify.jsx`](Cravings/frontend/src/pages/Verify/Verify.jsx).

Troubleshooting
- DB connection issues: verify `MONGODB_URI` in [Cravings/backend/.env](Cravings/backend/.env) and network access.
- JWT errors: check `JWT_SECRET` in env and ensure tokens are saved to localStorage by frontend login flow.
- CORS: backend uses `cors()`; adjust config in [`server.js`](Cravings/backend/server.js) if needed.

License
- MIT
