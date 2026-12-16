# FoodDash

A food ordering app for a single restaurant: customers browse the menu, build a cart, place a delivery or pickup order and watch its status change live. Staff run the kitchen from a dashboard, moving orders along and managing the menu.

**Live:** [food-dash-app-nine.vercel.app](https://food-dash-app-nine.vercel.app/)

This repository is the React front end. The API is a separate Go service.

## Architecture

```
React (Vite) on Vercel ──HTTPS──► Go API (Gin) on Render ──► PostgreSQL
         ▲                               │
         └──────── WebSocket ◄───────────┘   live order status
```

**Front end (this repo):** React 19, React Router, Tailwind CSS, Axios.

**API:** Go with Gin and GORM on PostgreSQL. JWT authentication, role middleware for staff routes, and a WebSocket hub that pushes order updates. Built as a multi-stage Docker image that runs as a non-root user, with a `/healthz` endpoint that also checks the database.

## How it works

- **Auth.** Customers register and log in; the API returns a JWT. An Axios interceptor attaches it to every request, and a `401` response clears the session and sends the user back to log in. `ProtectedRoute` guards customer pages, and staff-only pages also check the role. The API enforces the same rules on its side.
- **Orders.** The API places an order in a single database transaction, copying each item's price onto the order line. A later menu price change therefore never rewrites past orders.
- **Live status.** `useOrderStatus` opens a WebSocket for the order and updates the page as staff move it along. It reconnects if the connection drops, re-fetches the order as a fallback, and stops once the order reaches a final state (delivered, picked up or cancelled).
- **Kitchen rules live in the API.** Orders move `RECEIVED → PREPARING → READY → DELIVERED / PICKED_UP`, and can be cancelled before they are ready. The API rejects any other move with `422 invalid status transition`, so the dashboard cannot put an order into an impossible state.
- **Staff tools.** Today's orders with status filters, a daily summary, menu and category management, availability toggles and sold-out notes.

## API routes used

| Area | Routes |
|---|---|
| Auth | `POST /api/v1/auth/register`, `POST /api/v1/auth/login` |
| Menu | `GET /api/v1/categories`, `GET /api/v1/menu` |
| Cart (signed in) | `GET/DELETE /api/v1/cart`, `POST /api/v1/cart/items`, `PATCH/DELETE /api/v1/cart/items/:id` |
| Orders (signed in) | `POST/GET /api/v1/orders`, `GET /api/v1/orders/:id`, WebSocket for live status |
| Staff | `GET /api/v1/staff/orders`, `PATCH /api/v1/staff/orders/:id/status`, menu and category management, `GET /api/v1/staff/summary` |

## Run it

```bash
npm install
echo "VITE_API_URL=http://localhost:8080/api/v1" > .env.local   # or point at the hosted API
npm run dev
```

`npm run lint` and `npm run build` run in GitHub Actions on every push. A `Dockerfile` serves the production build with nginx.
