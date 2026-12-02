<p align="center">
  <img src="assets/brand/mark.png" alt="DriverWatch logo" width="96">
</p>

<h1 align="center">DriverWatch</h1>

<p align="center">
  Driver safety for commercial fleets: a phone app for drivers and a web dashboard for fleet managers.
</p>

<p align="center">
  <a href="https://app.driverwatch.tech"><img alt="Driver app" src="https://img.shields.io/badge/driver%20app-app.driverwatch.tech-0A2540?style=flat-square"></a>
  <a href="https://app.driverwatch.tech/fleet"><img alt="Fleet dashboard" src="https://img.shields.io/badge/fleet%20dashboard-%2Ffleet-5B8A9A?style=flat-square"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-working%20prototype-4a7585?style=flat-square">
  <img alt="Node" src="https://img.shields.io/badge/node-%3E%3D20-0A2540?style=flat-square">
</p>

---

## What DriverWatch is

DriverWatch helps fleet owners keep their drivers safe. Drivers run the app on their phone while they drive. Managers follow their fleet from a web dashboard.

**Where it stands today**

- The **driver app** and the **fleet dashboard** are working prototypes.
- The driver app already checks the driver's speed against the road's speed limit and detects crashes from the phone's motion sensors, then alerts the driver's emergency contact on WhatsApp.
- Camera based fatigue and distraction detection is designed to run on an **in cab device**, which ships in 2027. The phone app contains an early fatigue model used for prototyping. It is not a field tested product.
- There are no pilots or paying customers yet. The fleet dashboard runs on demo data until drivers report to it (see [What is demo data](#what-is-demo-data)).

## Live links

| What | Where |
|---|---|
| Driver app and sign in | https://app.driverwatch.tech |
| Fleet dashboard | https://app.driverwatch.tech/fleet |
| Company website | https://driverwatch.tech |
| Demo video (DriverWatch explainer) | https://drive.google.com/file/d/1TBMR9Sc3MuS70Jcp5zAKiaA4ZnM7NPWk/view |

## Features

### Driver app (`index.html`, `app.js`, `map.js`)

The app has four tabs: **Monitor**, **Routes**, **Vault** and **Profile**.

- **Speed limit check.** Reads GPS speed, looks up the road's `maxspeed` from OpenStreetMap (Overpass API) every 15 seconds, and sounds an alarm when the driver goes over. The emergency contact gets a WhatsApp message, at most once every 8 minutes.
- **Crash detection.** Watches the phone's motion sensors (`devicemotion`) for a sharp impact, confirmed over more than one reading. On impact it sends a WhatsApp alert with a map link and places a voice call through Twilio.
- **Emergency contact alerts.** Alerts always go to the contact saved in the driver's profile, never to a number sent from the browser. The server builds the message.
- **Nearby emergency services.** When an emergency alert starts, the app lists nearby emergency services from OpenStreetMap.
- **Dashcam recording.** Records the session with the browser's MediaRecorder and saves short incident clips. Clips upload straight to Cloudinary using a signed upload from the API; the list of clips lives in Supabase.
- **Vault.** Lists the driver's own recordings and updates live through Supabase Realtime. Clips can be played and deleted.
- **Routes.** MapLibre map with OpenFreeMap tiles, place search (Nominatim), directions (OSRM), and speed cameras, traffic signals and stop signs from OpenStreetMap.
- **Fatigue prototype.** A small image model in `model/` (Teachable Machine, labels `AWAKE`, `SLEEPY`, `NEUTRAL`) runs on the camera feed in the browser with TensorFlow.js, with smoothing to cut false alarms. This is the prototype for the in cab device work.
- **Installable.** Web app manifest and a service worker for the browser, plus an Android build through Capacitor.

### Sign in (`login.html`, `login.js`)

- One sign in page for drivers and fleet managers.
- Email and password works today.
- Google sign in and phone (SMS code) sign in are in the code but **switched off in Supabase**. See [Troubleshooting](#troubleshooting).
- After sign in, the page checks the `fleet_members` table. A manager goes to `/fleet/`; everyone else stays in the driver app.

### Fleet dashboard (`fleet/`, served at `/fleet`)

- Pages: Dashboard (overview and live map), Drivers, Driver detail, Alerts, Reports and Settings.
- Companies sign up at `/fleet/register`. Managers sign in at `/fleet/login` or on the main sign in page.
- Reports export to CSV.
- Each request is checked against the Supabase login, and the company always comes from the signed in user, so one company can never read another's data.

More detail is in [`fleet/README.md`](fleet/README.md).

## How it fits together

```mermaid
flowchart LR
    subgraph Phone["Driver phone (browser or Android app)"]
        DA["Driver app<br/>index.html + app.js"]
    end
    subgraph Web["Manager browser"]
        FD["Fleet dashboard<br/>React app at /fleet"]
    end
    LG["login.html<br/>shared sign in"]

    subgraph Vercel["Vercel (app.driverwatch.tech)"]
        SA["api/send-alert"]
        RC["api/recording-*"]
        FA["api/fleet<br/>Express API"]
    end

    SB[("Supabase<br/>Auth + Postgres + Realtime")]
    TW["Twilio<br/>WhatsApp + voice"]
    CL["Cloudinary<br/>video files"]
    OSM["OpenStreetMap services<br/>Overpass, Nominatim, OSRM"]

    LG --> SB
    DA -- "profile, recordings" --> SB
    DA -- "speed limits, map, routes" --> OSM
    DA -- "speeding or crash" --> SA --> TW
    DA -- "upload, play, delete" --> RC
    RC --> CL
    DA -- "signed upload" --> CL
    FD --> FA --> SB
    SA & RC -- "check login" --> SB
```

## Repo layout

| Path | What it is |
|---|---|
| `index.html`, `app.js`, `map.js`, `style.css` | Driver app |
| `login.html`, `login.js` | Shared sign in page for drivers and managers |
| `supabase-config.js` | Supabase project URL and public anon key for the browser |
| `service-worker.js`, `manifest.json`, icons | Installable web app |
| `model/` | Fatigue prototype model (`model.json`, `weights.bin`, `metadata.json`) |
| `training/`, `scripts/augment_data.py` | Training images and a data augmentation script for the model |
| `api/` | Vercel functions: `send-alert.js`, `recording-presign.js`, `recording-play-url.js`, `recording-delete-storage.js`, `fleet.mjs` |
| `api/_lib/` | Shared helpers: Supabase admin client and login check, Cloudinary signing, CORS for the Android app |
| `fleet/` | Fleet dashboard: React app in `src/`, Express API in `server/`, tests in `tests/` |
| `supabase/schema.sql` | Driver app tables and RLS (`profiles`, `recordings`) |
| `supabase/fleet.sql` | Fleet tables and RLS (`companies`, `fleet_members`, `drivers`, `trips`, `alerts` and more) |
| `tests/` | Tests for the alert function |
| `scripts/build-web.js` | Copies the driver app into `www/` |
| `www/` | Build output that Vercel and Capacitor serve. Tracked in git, except `www/fleet/` |
| `android/` | Capacitor Android project |
| `capacitor.config.json` | Capacitor settings (app id `com.driverwatch.enterprise`) |
| `vercel.json` | Vercel build command, cache headers and the `/fleet` and `/api/fleet` rewrites |
| `SUPABASE_MIGRATION.md` | Step by step Supabase setup |
| `firebase-config.js`, `firestore.*`, `storage.rules` | Legacy from before the move to Supabase. Not used |

## Tech stack

| Part | Built with |
|---|---|
| Driver app | Plain HTML, CSS and JavaScript, Supabase JS v2, TensorFlow.js with Teachable Machine, MapLibre GL, MediaRecorder and Web Audio |
| Fleet dashboard | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack React Query, Recharts, Leaflet, React Router, lucide-react |
| Fleet API | Express 5 running as one Vercel function, Postgres (`pg`), PGlite for local development |
| Back end | Vercel functions, Supabase (Auth, Postgres with RLS, Realtime), Twilio, Cloudinary |
| Mobile | Capacitor 8 (Android) |
| Tests | Node's built in test runner (`node --test`) |

## Getting started

### What you need

- Node.js 20 or newer (`engines` in `package.json`)
- A Supabase project (see [Supabase setup](#supabase-setup))
- For alerts and recordings: a Twilio account with WhatsApp and a Cloudinary account
- For Android: Android Studio with SDK 36 and JDK 21

### Install

```bash
git clone https://github.com/oteniyatobi/drive--watch.git
cd drive--watch
npm install
npm --prefix fleet install
```

### Environment variables

Never commit real values. `.env` is in `.gitignore`. On Vercel, set these under **Project, Settings, Environment Variables**.

**Root `.env` and Vercel (used by `api/`)**

| Name | Example | Where to get it | Used by |
|---|---|---|---|
| `SUPABASE_URL` | `https://your-ref.supabase.co` | Supabase, Project Settings, API | all API functions |
| `SUPABASE_SERVICE_ROLE_KEY` | `your-service-role-key` | Supabase, Project Settings, API. Server only: it bypasses RLS | all API functions |
| `DATABASE_URL` | `postgresql://user:password@host:6543/postgres` | Supabase, **Connect**, Transaction pooler | `api/fleet.mjs` |
| `TWILIO_ACCOUNT_SID` | `ACxxxxxxxx` | Twilio console | `api/send-alert.js` |
| `TWILIO_AUTH_TOKEN` | `your-auth-token` | Twilio console | `api/send-alert.js` |
| `TWILIO_WHATSAPP_FROM` | `whatsapp:+10000000000` | Twilio WhatsApp sender | `api/send-alert.js` |
| `TWILIO_PHONE_NUMBER` | `+10000000000` | Twilio voice number. Optional; falls back to the WhatsApp number | crash voice call |
| `TWILIO_POLICE_NUMBER` | `+10000000000` | Optional. Who the crash voice call goes to; defaults to the driver's emergency contact | crash voice call |
| `CLOUDINARY_CLOUD_NAME` | `your-cloud-name` | Cloudinary console | `api/recording-*` |
| `CLOUDINARY_API_KEY` | `your-api-key` | Cloudinary console | `api/recording-*` |
| `CLOUDINARY_API_SECRET` | `your-api-secret` | Cloudinary console | `api/recording-*` |

**`fleet/.env` (local fleet development only)**

Copy `fleet/.env.example` to `fleet/.env`.

| Name | Example | Notes |
|---|---|---|
| `SUPABASE_URL` | `https://your-ref.supabase.co` | Same as the root value. Sign in always goes through Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | `your-service-role-key` | Same as the root value |
| `DATABASE_URL` | empty | Leave empty to use a local database in `fleet/.data/` |
| `VITE_MAP_TILES` | `https://tiles.example.com/{z}/{x}/{y}.png` | Map tiles for the dashboard. Use a paid provider before real traffic |
| `SIMULATE` | `false` | Optional. Stops the demo vehicles moving |
| `SEED_DEMO` | `false` | Optional. Skips the demo company |
| `PORT` | `4000` | Optional. Local API port |

The browser side needs no `.env`. Its Supabase URL and anon key are in `supabase-config.js`. The anon key is public by design; RLS protects the data.

### Run the driver app

```bash
npm start
```

This serves the repo root at http://localhost:3000 (it fetches the `serve` package the first time). Open `/login.html` to sign in. The camera and motion sensors only work on `localhost` or HTTPS.

`npm start` serves static files only, so the `api/` functions (alerts and recordings) do not run. To run them locally you need the Vercel CLI and a linked project, then `npx vercel dev`. The Vercel CLI is not a dependency of this repo.

### Run the fleet dashboard

```bash
cd fleet
npm run dev
```

This starts the API on port 4000 and the site on http://localhost:5173/fleet/. To make your account the manager of the demo company:

```bash
npm run seed -- you@example.com
```

### Run the tests

```bash
npm test                 # alert function tests (tests/)
npm --prefix fleet test  # fleet API tests, always on a throwaway in memory database
```

Neither suite sends real messages or touches a real database.

## Supabase setup

Full steps are in [`SUPABASE_MIGRATION.md`](SUPABASE_MIGRATION.md). In short:

1. Create a Supabase project.
2. Run `supabase/schema.sql` in the SQL Editor. It creates:
   - `profiles`: one row per driver (name, emergency contact and so on). Each user can read, insert and update only their own row.
   - `recordings`: clip details and the Cloudinary URL. Each user can read, insert and delete only their own rows. The table is added to Realtime so the Vault updates live.
3. Run `supabase/fleet.sql` for the dashboard. It creates `companies`, `fleet_members`, `notification_prefs`, `drivers`, `driver_scores`, `trips` and `alerts`, all with RLS on. The browser can only read its own `fleet_members` row; everything else goes through the fleet API with the server key. A row in `fleet_members` is what makes an account a manager, and only the server writes it.
4. Put the project URL and anon key in `supabase-config.js`.
5. Under **Authentication, URL Configuration**, set the site URL to `https://app.driverwatch.tech` and add the redirect URLs listed in `SUPABASE_MIGRATION.md`, including `http://localhost:3000/login.html` for local work.
6. Set the server environment variables above in Vercel.

Schema and RLS changes belong in `supabase/*.sql`. The fleet test suite checks that `supabase/fleet.sql` and `fleet/server/schema.sql` have the same tables, so change both together.

## Build

```bash
npm run build
```

This runs two steps, which you can also run on their own:

| Command | What it does |
|---|---|
| `npm run build:web` | Deletes `www/` and copies the driver app files listed in `scripts/build-web.js` into it |
| `npm run build:fleet` | Runs `npm ci` in `fleet/`, type checks, and builds the dashboard into `www/fleet/` |

`www/` is tracked in git (except `www/fleet/`). After changing driver app files, run the build and commit the `www/` changes with your source changes.

## Android app (Capacitor)

| Command | What it does |
|---|---|
| `npm run cap:sync` | Builds `www/` and copies it into the Android project |
| `npm run cap:open` | Opens `android/` in Android Studio |
| `npm run cap:run` | Builds `www/` and runs the app on a connected device or emulator |

Notes:

- The Android app loads its pages from the device, so it calls the live API at `app.driverwatch.tech` across origins. `api/_lib/cors.js` allows only the app's own origins.
- The Android app does not include the fleet dashboard. A manager who signs in there is told to use the website.
- Native Google sign in uses the web client id in `capacitor.config.json`. It also has to be listed under Authorized Client IDs in the Supabase Google provider.

## Deployment

- Vercel builds from the `main` branch with `npm run build` and serves `www/` (see `vercel.json`).
- **A push to `main` goes live** at app.driverwatch.tech. Use a branch and check the Vercel preview first.
- `vercel.json` rewrites `/fleet/*` to the dashboard and `/api/fleet/*` to `api/fleet.mjs`, and sets HTML and JS to revalidate on every load.
- New environment variables must be added in Vercel before the code that needs them is deployed.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Google sign in fails (Supabase says the provider is not enabled) | Google is switched off in Supabase. Turn it on under **Authentication, Providers, Google** (steps in `SUPABASE_MIGRATION.md`). Phone sign in is off too and needs Twilio set as the SMS provider. |
| New user sees "Check your inbox" and can't continue | **Confirm email** is on in Supabase. The user has to click the link in the email first. |
| Fleet dashboard says "The fleet database is not configured." | `DATABASE_URL` is missing in Vercel. Use the Transaction pooler string (port 6543). |
| A manager lands in the driver app | Their account has no row in `fleet_members`. Sign up through `/fleet/register`, or locally run `npm run seed -- you@example.com` in `fleet/`. |
| Alerts return 401 | The request has no valid Supabase login token. The driver must be signed in. |
| Alert says no emergency contact | The driver hasn't saved one in Profile. The server never uses a number from the request. |
| Speed limit shows `---` | OpenStreetMap has no `maxspeed` for that road, or the Overpass API did not answer. No speeding alarm can fire without a limit. |
| Camera or crash detection does nothing | The page must be on HTTPS or `localhost`, and the browser needs camera and motion permission. iPhone asks for motion permission separately. |
| Android app shows old code | Run `npm run cap:sync` after changing driver app files. |
| Browser shows old code | The service worker fetches fresh files first, but a hard refresh, or bumping `CACHE_NAME` in `service-worker.js`, clears a stuck cache. |
| Fleet map tiles are slow or blocked | OpenStreetMap's public tiles are not meant for production. Set `VITE_MAP_TILES`. |

## What is demo data

On the fleet dashboard, the demo company's drivers, trips, scores and alerts are made up. Routes are drawn between real Kigali areas and don't follow roads. The driver app does not report to the dashboard yet, and safety scores are stored numbers, not calculated from driving. Email and SMS preferences are saved but nothing is sent yet. See [`fleet/README.md`](fleet/README.md).

## Contributing

- Branch from `main` and open a pull request. Don't push straight to `main`: it deploys.
- Keep to the existing patterns: plain JS and the CSS variables in `style.css` (`--navy`, `--teal`, `--bg` and so on) for the driver app, and the existing components in `fleet/src/components/` for the dashboard. Check layouts at phone width.
- Escape anything a user typed before putting it into HTML (`escapeHtml` in `app.js`).
- Before a pull request, run `npm test`, `npm --prefix fleet test` and `npm run build`, and commit the `www/` changes the build makes.
- Never commit secrets. Only the Supabase anon key belongs in the code.
- Match each file's line endings; several files use CRLF.

## License

There is no license file in this repo. Please contact the team before reusing the code.

## Contact

[driverwatch.tech](https://driverwatch.tech)
