<div align="center">

<img src="public/logo-192.png" alt="WILD Hike Club logo" width="110" />

# WILD Hike Club

**A full-stack hiking and tour booking platform for exploring Pakistan.**

**[🌐 View Live Site](https://wildhikeclub.vercel.app/)**

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)

[Features](#features) · [Tech stack](#tech-stack) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Documentation](#documentation)

</div>

---

## About

WILD Hike Club is a hiking, travel and social community based at NUST, Islamabad. On this site, members browse trips, reserve seats, upload payment receipts and request custom tours. Admins manage trips, payments, quotes and the gallery from a separate portal.

## Features

### For members

- **Trip booking:** browse day hikes and multi-day tours, reserve seats and upload a payment receipt
- **Dashboard:** follow bookings and custom trip requests, and cancel online with the refund worked out from the club's policy
- **Custom trips:** request a private or group itinerary and get a quote
- **Trip finder:** a short quiz that recommends trips and explains each match
- **Smart search:** search in everyday language, with each recognised filter shown as a removable chip
- **Voice assistant:** a Gemini assistant that can search trips, open pages, fill in the booking form and change display settings
- **Weather:** forecasts and season advice for trips
- **Languages and currencies:** 22 languages and live exchange rates
- **Gallery:** photo albums by place, with member ratings

### For admins

- **Overview:** key figures and charts
- **Payment checks:** approve, reject or refund bookings, with seat counts updated automatically
- **Customer updates:** booking status emails and pre-filled WhatsApp messages
- **Content:** manage trips, custom quotes and gallery photos

### Accessibility

- Ready-made profiles for visual impairment, seizures, colour vision deficiency, ADHD, dyslexia and learning
- Adjustable text size and spacing, plus readable and dyslexia-friendly fonts
- Dark, light and high contrast, inverted colours, saturation controls and monochrome
- Reading guide, reading mask, large cursors, and highlighted headings, links and buttons
- Options to stop animations and hide images

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | [Next.js 14](https://nextjs.org) (App Router), React 18, TypeScript |
| Styling | Tailwind CSS, custom CSS, Lucide icons |
| Database, auth and storage | [Supabase](https://supabase.com) (PostgreSQL with Row Level Security) |
| Email | Nodemailer over SMTP |
| AI assistant and translation | Google Gemini API |
| Weather | [Open-Meteo](https://open-meteo.com) |
| Exchange rates | [ExchangeRate-API](https://www.exchangerate-api.com) (`open.er-api.com`) |

## Getting started

### Prerequisites

- Node.js 20 or later
- A [Supabase](https://supabase.com) project
- Optional: a [Gemini API key](https://aistudio.google.com/apikey) and an SMTP account

> **Just want a look?** Without Supabase keys, the public pages still run on bundled sample data. Booking, login and the admin portal need Supabase.

### 1. Clone and install

```bash
git clone https://github.com/ranaabdulrehmannoon/Wild-Hike-Club.git
cd Wild-Hike-Club
npm install
```

### 2. Set up the database

In the Supabase **SQL Editor**, run these in order:

1. [`supabase/schema.sql`](supabase/schema.sql) creates the tables, access policies, functions and storage buckets.
2. [`supabase/seed.sql`](supabase/seed.sql) adds sample trips and gallery photos.

A new project needs only these two. The other files in `supabase/` are updates for older databases, except `past-trip-demo.sql`, which changes a trip's date for a demo.

To offer Google sign-in, also turn on the Google provider in Supabase under **Authentication**.

### 3. Configure the environment

Copy `.env.local.example` to `.env.local` and fill in your values:

| Variable | Required | Purpose |
| --- | :---: | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Creates bookings and stores receipts. **Server-only** |
| `NEXT_PUBLIC_WHATSAPP_NUMBER` | Before launch | Number that WhatsApp links open |
| `NEXT_PUBLIC_PAYMENT_RAAST_ID` | Before launch | JazzCash / Raast number customers pay |
| `NEXT_PUBLIC_PAYMENT_ACCOUNT_TITLE` | No | Account name shown to customers |
| `NEXT_PUBLIC_PAYMENT_IBAN` | No | Bank account; hidden when empty |
| `GEMINI_API_KEY` | No | Voice assistant and trip content translation. **Server-only** |
| `GEMINI_MODEL` | No | Gemini model to try first |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | No | Booking status emails. Gmail needs an App Password. **Server-only** |
| `EMAIL_FROM` | No | Sender name and address |
| `NEXT_PUBLIC_SITE_URL` | No | Site address used in email links |

> [!IMPORTANT]
> The contact and payment numbers in this repository are placeholders. Before going live, set the two "Before launch" variables, and update the phone and email in [`lib/config.ts`](lib/config.ts). Never commit `.env.local` or give a server-only key the `NEXT_PUBLIC_` prefix.

### 4. Run it

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Create an admin

Sign up at `/login`, then run this in the Supabase SQL Editor with your email:

```sql
update public.profiles
   set role = 'admin'
 where id = (select id from auth.users where email = 'you@example.com');
```

Sign in again and open `/admin`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check types |

## How it works

**Booking flow**

1. A signed-in member chooses a trip and submits their details with a receipt or transaction reference.
2. The server checks the request, calculates the price from the database and saves the booking as pending.
3. An admin checks the payment and approves or rejects it.
4. Approval takes the seats in one locked database transaction, so a trip can't be overbooked. Rejecting, refunding or cancelling an approved booking gives them back.
5. The admin can email the customer the result.

**Access and privacy**

- Row Level Security limits members to their own bookings and requests.
- The admin role is checked on the server, and members can't change their own role.
- Receipts are kept in a private bucket, and admins open them through short-lived links.

**Translations and prices**

- Interface text ships with the app. Trip and gallery text is translated by Gemini once per language, then cached.
- Prices are stored in PKR and converted for display, with built-in rates as a fallback.

## Project structure

```text
app/
  (site)/         Public pages and member dashboard
  admin/          Admin portal
  api/            Bookings, custom requests, assistant, translation, rates, weather
components/       Public interface
  admin/          Admin interface
lib/              Data access, email, currency, search and recommendations
  i18n/           Interface translations
  supabase/       Supabase clients
supabase/         Database schema, sample data and updates
docs/             Design and evaluation notes
middleware.ts     Session refresh and protected routes
```

## Documentation

- [Intelligent UI features](docs/intelligent-ui.md): the trip finder, smart search, weather advice and voice assistant
- [Heuristic evaluation](docs/heuristic-evaluation.md): usability findings, fixes and accessibility work

## License

Released under the [MIT License](LICENSE).
