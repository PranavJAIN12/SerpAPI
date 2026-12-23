# IntelliSearch (SerpAPI)

Full-stack search web application organized as a separate **React + Vite** client (`client/`) and **Express** API server (`server/`), integrating **Supabase** and **Stripe**.

---

## Project Structure

```text
SerpAPI/
├── client/     # React + Vite + Tailwind CSS frontend (with Stripe & Supabase)
└── server/     # Express backend API (Supabase & Stripe webhook handling)
```

## Tech Stack

| Part | Technologies |
|---|---|
| **Client** | React, Vite, React Router, Tailwind CSS, Framer Motion, Axios, Lucide Icons, Supabase, Stripe.js |
| **Server** | Node.js, Express, CORS, `dotenv`, Supabase, Stripe, UUID |

## Getting Started

### 1. Backend (`server/`)

```bash
cd server
npm install
```

Create `server/.env`:

```env
SUPABASE_URL=
SUPABASE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

Start the server:

```bash
npm run dev   # or npm start
```

### 2. Frontend (`client/`)

```bash
cd client
npm install
npm run dev
```

> **Configuration Note:** `client/src/pages/client.js` currently initializes the Supabase client directly. When running your own instance, replace with environment variables pointing to your Supabase project.

## Available Scripts

- **Client:** `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`
- **Server:** `npm run dev` (`nodemon index.js`), `npm start` (`node index.js`)
