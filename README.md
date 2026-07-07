# FayyaaScan AI

A production-ready healthcare information platform — AI Doctor chat, visible-condition
image analysis, hospital finder with Google Maps, appointment booking, medical history,
and a full admin panel. Built with **Next.js (React) + Tailwind CSS** on the frontend and
**Node.js + Express + MongoDB** on the backend.

Owner: **Saami** · saamif6@gmail.com · +251 93 250 8482

> ⚠️ **Medical disclaimer**: FayyaaScan AI provides general informational content only.
> It does not diagnose disease and does not replace a licensed healthcare professional.
> Every AI response includes a reminder to consult a qualified professional, and emergency
> symptoms are always redirected to emergency services.

---

## 1. Tech stack

| Layer      | Technology |
|------------|------------|
| Frontend   | Next.js 14 (App Router), React 18, Tailwind CSS |
| Backend    | Node.js, Express 4 |
| Database   | MongoDB (Mongoose) |
| Auth       | JWT (JSON Web Tokens) + bcrypt password hashing |
| AI         | Anthropic Claude API (chat + vision) |
| Maps       | Google Maps JavaScript API (`@react-google-maps/api`) |
| Email      | Nodemailer (SMTP) |
| Ads        | Google AdSense-ready slot component |
| i18n       | English & Afaan Oromo (lightweight built-in dictionary) |

---

## 2. Folder structure

```
fayyaascan-ai/
├── backend/
│   ├── server.js                  # Express app entry point
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── config/db.js           # MongoDB connection
│       ├── models/                # Mongoose schemas (User, Hospital, Appointment, ...)
│       ├── controllers/           # Route handlers / business logic
│       ├── routes/                # Express routers, mounted in server.js
│       ├── middleware/            # auth (JWT), upload (multer), error handler
│       ├── utils/                 # generateToken, sendEmail, aiClient, seed script
│       └── uploads/                # Local file storage (avatars, attachments)
│
├── frontend/
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── .env.example
│   └── src/
│       ├── app/                   # Next.js App Router pages
│       │   ├── page.js            # Home
│       │   ├── about/  services/  hospitals/  ai-doctor/  appointments/
│       │   ├── contact/  privacy-policy/  terms/  disclaimer/
│       │   ├── login/  register/  dashboard/  profile/  medical-history/  admin/
│       │   ├── layout.js          # Root layout, SEO metadata, AdSense script
│       │   ├── sitemap.js  robots.js
│       │   └── globals.css
│       ├── components/            # Navbar, Footer, ChatWidget, HospitalMap, ...
│       ├── context/                # Theme, Language, Auth React contexts
│       └── lib/                    # api.js (axios client), translations.js
│
└── README.md (this file)
```

---

## 3. Installation guide

### Prerequisites
- Node.js 18+ and npm
- MongoDB (local install or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)
- An [Anthropic API key](https://console.anthropic.com/) (for AI Doctor Chat & image analysis)
- A [Google Maps JavaScript API key](https://console.cloud.google.com/google/maps-apis) (for Hospital Finder)
- (Optional) SMTP credentials for the contact form, and a Google AdSense publisher ID

### 3.1 Backend setup
```bash
cd backend
cp .env.example .env
# Edit .env and fill in MONGO_URI, JWT_SECRET, ANTHROPIC_API_KEY, SMTP_*, etc.
npm install
npm run seed     # creates the admin account (saamif6@gmail.com) + sample hospitals
npm run dev       # starts on http://localhost:5000
```

### 3.2 Frontend setup
```bash
cd frontend
cp .env.example .env.local
# Edit .env.local: NEXT_PUBLIC_API_URL, NEXT_PUBLIC_GOOGLE_MAPS_API_KEY, NEXT_PUBLIC_ADSENSE_CLIENT_ID
npm install
npm run dev       # starts on http://localhost:3000
```

Visit `http://localhost:3000`. Log in with the seeded admin account
(email from `.env` `ADMIN_EMAIL`, default password `ChangeMe123!` — **change this immediately**).

---

## 4. Environment variables reference

### backend/.env
| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Long random string used to sign auth tokens |
| `JWT_EXPIRES_IN` | Token lifetime, e.g. `7d` |
| `ANTHROPIC_API_KEY` | Powers AI Doctor Chat & image analysis |
| `ANTHROPIC_MODEL` | Model name, e.g. `claude-sonnet-4-6` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | Outgoing email for the contact form |
| `CONTACT_RECEIVER_EMAIL` | Inbox that receives contact form submissions |
| `CLIENT_URL` | Frontend origin, used for CORS |
| `ADMIN_NAME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Used once by `npm run seed` |

### frontend/.env.local
| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend API base URL, e.g. `http://localhost:5000/api` |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Enables the Hospital Finder map |
| `NEXT_PUBLIC_ADSENSE_CLIENT_ID` | Your `ca-pub-xxxxxxxxxxxxxxxx` AdSense publisher ID |
| `NEXT_PUBLIC_SITE_URL` | Production URL, used for SEO metadata & sitemap |

---

## 5. Security features included
- Passwords hashed with **bcrypt** (12 salt rounds), never stored in plain text.
- **JWT** authentication with role-based access control (`user`, `doctor`, `admin`).
- `helmet`, `express-mongo-sanitize`, and `xss-clean` middleware against common web attacks.
- Rate limiting on all `/api` routes, with a stricter limiter on `/api/auth/login` and `/register` to slow brute-force attempts.
- Server-side validation on every model (Mongoose schema validation + `validator`).
- File upload restricted to image MIME types and 8MB max size (multer).
- Admin routes protected by `protect` + `authorize('admin')` middleware — never trust the frontend alone.
- CORS locked to `CLIENT_URL`.

**Before going to production:** rotate `JWT_SECRET`, use HTTPS everywhere, set strong SMTP/DB credentials, and change the seeded admin password immediately after first login.

---

## 6. Deployment guide

### Option A — Vercel (frontend) + Render/Railway (backend) + MongoDB Atlas (recommended, fastest)

**Database — MongoDB Atlas**
1. Create a free cluster at https://cloud.mongodb.com
2. Add a database user and allow network access (or `0.0.0.0/0` for simplicity, tightened later)
3. Copy the connection string into `MONGO_URI`

**Backend — Render or Railway**
1. Push the `backend/` folder to a Git repository
2. Create a new Web Service, root directory `backend`
3. Build command: `npm install` — Start command: `npm start`
4. Add all variables from `backend/.env.example` in the dashboard's Environment settings
5. Deploy — note the public URL (e.g. `https://fayyaascan-api.onrender.com`)

**Frontend — Vercel**
1. Push the `frontend/` folder to a Git repository (or the monorepo, setting root directory to `frontend`)
2. Import the project in https://vercel.com/new
3. Add environment variables (`NEXT_PUBLIC_API_URL` = your backend URL + `/api`, Maps key, AdSense ID, site URL)
4. Deploy — Vercel builds and hosts the Next.js app on the edge with automatic HTTPS

**Post-deploy**
- Update backend `CLIENT_URL` to your live Vercel domain (for CORS)
- Run `npm run seed` once against the production database (or run it locally pointed at `MONGO_URI`) to create the admin account
- Update DNS to point your custom domain (e.g. `fayyaascan.ai`) to Vercel, and a subdomain (e.g. `api.fayyaascan.ai`) to your backend host

### Option B — Docker / VPS
Both apps are plain Node.js processes and can run behind Nginx or a process manager like PM2 on any VPS (DigitalOcean, AWS EC2, etc.):
```bash
# Backend
cd backend && npm install --production && pm2 start server.js --name fayyaascan-api

# Frontend
cd frontend && npm install && npm run build && pm2 start npm --name fayyaascan-web -- start
```
Put both behind an Nginx reverse proxy with TLS (Let's Encrypt / Certbot), proxying
`/api/*` to the backend port and everything else to the frontend port.

---

## 7. Google AdSense setup
1. Apply for AdSense with your live domain at https://www.google.com/adsense
2. Once approved, set `NEXT_PUBLIC_ADSENSE_CLIENT_ID` in the frontend environment
3. The root layout (`src/app/layout.js`) automatically injects the AdSense script when this variable is set
4. Use the `<AdSlot slotId="..." />` component anywhere you want an ad unit to appear (already placed on the Home page)

## 8. SEO
- Per-page `metadata` exports (title, description) on all major pages
- `sitemap.js` and `robots.js` auto-generate `/sitemap.xml` and `/robots.txt`
- Semantic headings, descriptive alt text, and fast Next.js server-side rendering for good Core Web Vitals

## 9. Internationalization (English / Afaan Oromo)
Translation strings live in `frontend/src/lib/translations.js`. The `LanguageContext`
persists the user's choice in `localStorage` and exposes a `t(key)` helper used across
components. Add new keys to both the `en` and `om` objects as you extend the UI.

## 10. Extending the AI safety behavior
All AI prompt logic lives in `backend/src/utils/aiClient.js`. The system prompts
explicitly forbid certain/definitive diagnoses, require a recommendation to consult a
licensed professional, and instruct escalation to emergency services for red-flag
symptoms. Every AI response is also wrapped with an additional disclaimer at the
controller level (`backend/src/controllers/aiController.js`) so the safety notice can
never be accidentally dropped, even if the model's own output omits it.

---

## 11. License
Proprietary — all rights reserved by the project owner, Saami. Not licensed for resale
without permission.
