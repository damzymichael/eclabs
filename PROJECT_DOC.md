# EC Laboratory (`ec-labs`)

Web application for **EC-Lab (Express Clinical Laboratory) Ltd**, a diagnostic and pathology service provider in Nigeria with branches in Benin City, Irrua, and Auchi. Visitors can browse laboratory services, learn about the organization, book appointments, and request callbacks from medical professionals.

---

## Table of Contents

1. [Tech Stack](#tech-stack)
2. [How Astro + React + Tailwind Work Together](#how-astro--react--tailwind-work-together)
3. [Project Structure](#project-structure)
4. [Pages & Routes](#pages--routes)
5. [How Forms & the Backend Work](#how-forms--the-backend-work)
6. [Getting Started (Local Setup)](#getting-started-local-setup)
7. [Available Commands](#available-commands)
8. [Interview Prep: Questions & Answers](#interview-prep-questions--answers)

---

## Tech Stack

| Technology | Package(s) | Role in This Project |
| :--- | :--- | :--- |
| **Astro** | `astro` (`^7.1.1`) | Core web framework. Handles file-based routing, static HTML generation, and server-side API endpoints. |
| **React** | `react`, `react-dom` (`^19.2.7`), `@astrojs/react` | Powers interactive UI components ("islands") such as forms, modals, navigation, and carousels. |
| **Tailwind CSS v4** | `tailwindcss`, `@tailwindcss/vite` (`^4.3.3`) | Utility-first CSS framework integrated directly into Vite for styling. |
| **TypeScript** | Configured via `tsconfig.json` | Adds static type safety across `.ts`, `.tsx`, and `.astro` files using `astro/tsconfigs/strict`. |
| **React Hook Form** | `react-hook-form` (`^7.82.0`) | Manages form inputs, submission states, and validation errors without unnecessary re-renders. |
| **Zod** | `zod` (`^4.4.3`), `@hookform/resolvers` | Defines shared validation schemas (`src/lib/schema.ts`) used on **both** the frontend and backend. |
| **Fetch & Axios** | Native `fetch`, `axios` (`^1.18.1`) | Sends form payloads from React components to Astro API routes (`AppointmentForm` uses `fetch`; `Professional` uses `axios`). |
| **Nodemailer** | `nodemailer` (`^9.0.3`) | Sends formatted HTML emails from the backend API routes through Brevo's SMTP relay (`smtp-relay.brevo.com`). |
| **Embla Carousel** | `embla-carousel-react`, `embla-carousel-autoplay` | Powers smooth image/content carousels with autoplay support. |
| **React Icons** | `react-icons` (`^5.7.0`) | Provides SVG icons used across Astro pages and React components. |
| **Vercel Adapter** | `@astrojs/vercel` (`^11.0.3`) | Enables deploying both static pages and server-rendered API routes to Vercel. |

---

## How Astro + React + Tailwind Work Together

### 1. Astro's Islands Architecture
Most websites built with traditional SPAs (Single Page Applications) send a large JavaScript bundle to the browser even for static text and images. **Astro** flips this:
- By default, `.astro` files (like `src/layouts/Layout.astro` and `src/pages/index.astro`) render to **pure HTML and CSS** with **zero client-side JavaScript**.
- When a section needs interactivity (state, click handlers, form validation), we mount a **React component** as an "island" using a client directive such as `client:load`:
  ```astro
  <Navbar client:load />
  <AppointmentForm client:load />
  ```
- `client:load` tells Astro to hydrate that specific React component immediately when the page loads, while keeping the rest of the page lightweight static HTML.

### 2. Tailwind CSS v4 Setup
Instead of a separate `tailwind.config.js` file, Tailwind CSS v4 is configured as a Vite plugin in `astro.config.mjs`:
```js
import tailwindcss from "@tailwindcss/vite"

export default defineConfig({
  integrations: [react()],
  vite: {
    plugins: [tailwindcss()],
  },
  adapter: vercel(),
})
```
And imported once in `src/styles/global.css`:
```css
@import "tailwindcss";
```
`src/layouts/Layout.astro` imports `../styles/global.css`, making Tailwind utility classes available across all pages and React components.

---

## Project Structure

```text
eclabs/
├── public/                        # Static assets served directly at `/` (images, logos, PDFs)
│   ├── ec_labs_full_test_menu.pdf
│   ├── global-labconnect-brochure.pdf
│   └── ...                        # Branch photos, logos, map image, icons
├── src/
│   ├── components/                # Interactive React (.tsx) components
│   │   ├── AppointmentForm.tsx    # Full appointment booking form (uses fetch + React Hook Form + Zod)
│   │   ├── HeroSwiper.tsx         # Hero section carousel
│   │   ├── Navbar.tsx             # Responsive site navigation bar
│   │   ├── OurServices.tsx        # Tabbed services overview
│   │   ├── Professional.tsx       # "Speak to a professional" modal form (uses axios + RHF + Zod)
│   │   └── Reviews.tsx            # Customer testimonials/reviews carousel
│   ├── layouts/
│   │   └── Layout.astro           # Shared HTML shell (<head>, fonts, Navbar, <slot />, Footer)
│   ├── lib/
│   │   ├── data.ts                # Static structured data (service tabs, test categories, steps)
│   │   ├── nodemailer.ts          # Nodemailer SMTP transporter (Brevo relay on port 587)
│   │   └── schema.ts              # Shared Zod validation schemas (contactSchema, appointmentSchema)
│   ├── pages/                     # File-based routing (each file = a URL route)
│   │   ├── index.astro            # Home page (`/`)
│   │   ├── about-us/index.astro   # About Us page (`/about-us`)
│   │   ├── book-appointment/
│   │   │   └── index.astro        # Book Appointment page (`/book-appointment`)
│   │   ├── services/
│   │   │   ├── index.astro                    # Services overview (`/services`)
│   │   │   ├── diagnostic-tests/index.astro   # `/services/diagnostic-tests`
│   │   │   ├── dna-testing/index.astro        # `/services/dna-testing`
│   │   │   ├── drug-sti-testing/index.astro   # `/services/drug-sti-testing`
│   │   │   └── general-health-screening/index.astro # `/services/general-health-screening`
│   │   └── api/                   # Server-side API endpoints (not pre-rendered)
│   │       ├── appointment.ts     # POST /api/appointment
│   │       └── contact.ts         # POST /api/contact
│   ├── styles/
│   │   └── global.css             # Tailwind CSS v4 import & global button cursor rule
│   └── templates/                 # HTML email templates with {{placeholder}} tokens
│       ├── appointment.html       # Email template for appointment bookings
│       └── contact.html           # Email template for professional contact requests
├── astro.config.mjs               # Astro, React, Tailwind Vite plugin, and Vercel adapter config
├── env.d.ts                       # TypeScript definitions for ADMIN_EMAIL and ADMIN_PASSWORD
├── package.json                   # Dependencies, Node engine requirement (>=22.12.0), and scripts
└── tsconfig.json                  # Strict TypeScript + React JSX compiler config
```

---

## Pages & Routes

Astro uses **file-based routing** inside `src/pages/`:

- `/` — Home page (`src/pages/index.astro`)
- `/about-us` — Company background, leadership, and branches (`src/pages/about-us/index.astro`)
- `/services` — Main services hub (`src/pages/services/index.astro`)
- `/services/diagnostic-tests` — Diagnostic testing details
- `/services/dna-testing` — DNA testing details
- `/services/drug-sti-testing` — Drug & STI testing details
- `/services/general-health-screening` — General health screening details
- `/book-appointment` — Appointment booking page (`src/pages/book-appointment/index.astro`)
- `/api/appointment` — Backend endpoint for appointment submissions (`POST`)
- `/api/contact` — Backend endpoint for professional callback requests (`POST`)

---

## How Forms & the Backend Work

There are two forms in the application, and both follow a **full-stack validation + email notification** pipeline.

### Shared Validation (`src/lib/schema.ts`)
Both the frontend (React) and backend (Astro API routes) import the exact same Zod schemas:
- `appointmentSchema`: validates `name`, `email`, `phone`, `address`, `age`, `sex` (`Male` | `Female` | `Other`), `testName`, `serviceCategory`, `collectionOption` (`Home` | `Office` | `Lab`), and optional `additionalMessage`.
- `contactSchema`: validates `name`, `phone`, `datetime`, and `background`.

Why validate in both places?
- **Client-side** (`zodResolver` in React Hook Form): gives users instant, field-level error messages without waiting for a network round-trip.
- **Server-side** (`schema.parse(data)` in the API route): protects the backend against invalid or tampered requests sent directly to `/api/*`.

### Flow 1: Appointment Booking (`/book-appointment` → `POST /api/appointment`)
1. **User submits the form** in `src/components/AppointmentForm.tsx`.
2. **Client validation**: `react-hook-form` runs `zodResolver(appointmentSchema)`. If invalid, errors display inline under each field.
3. **HTTP Request**: `AppointmentForm` sends a `POST` request with `fetch("/api/appointment", ...)` and a JSON body, showing a loading state (`isSubmitting`).
4. **Server-side API Route** (`src/pages/api/appointment.ts`):
   - `export const prerender = false` tells Astro **not** to pre-render this file as static HTML at build time—it must run dynamically on the server for every request.
   - Parses `await request.json()` and validates it with `appointmentSchema.parse(data)`.
   - Reads `src/templates/appointment.html` from disk using Node's `fs.readFileSync` and replaces `{{name}}`, `{{email}}`, `{{phone}}`, etc.
   - Calls `transporter.sendMail(...)` from `src/lib/nodemailer.ts` to email `info@eclaboratory.com` via Brevo's SMTP relay (`smtp-relay.brevo.com`, port `587`).
5. **Response**:
   - Returns HTTP `201` with a confirmation message on success.
   - Returns HTTP `400` if Zod throws a `ZodError`.
   - Returns HTTP `500` for unexpected server or SMTP errors.

### Flow 2: "Speak to a Professional" Modal (`Professional.tsx` → `POST /api/contact`)
1. **User clicks** `"Speak to a professional"` to open the modal in `src/components/Professional.tsx`.
2. **Client validation**: `react-hook-form` validates inputs against `contactSchema`.
3. **HTTP Request**: Sends `axios.post("/api/contact", data)`.
4. **Server-side API Route** (`src/pages/api/contact.ts`):
   - `export const prerender = false` enables dynamic server execution.
   - Validates the payload with `contactSchema.parse(data)`.
   - Converts `validatedData.datetime` into a human-readable date/time string formatted for the `Africa/Lagos` timezone.
   - Reads `src/templates/contact.html`, injects the values into `{{placeholders}}`, and sends the email via `transporter.sendMail(...)`.
5. **Response**: Returns HTTP `201` with a success message (or `500` on error), which the modal displays to the user.

---

## Getting Started (Local Setup)

### Prerequisites
- **Node.js `>= 22.12.0`** (specified in `package.json` under `"engines"`)
- **npm** (comes with Node.js)
- A **Brevo** (formerly Sendinblue) SMTP account (or another SMTP provider if you update `src/lib/nodemailer.ts`) to test sending emails.

### 1. Clone the repository & install dependencies
```sh
git clone <your-repo-url>
cd eclabs
npm install
```

### 2. Configure environment variables
Create a `.env` file in the project root (`.env` is git-ignored so secrets are never committed). Based on `env.d.ts` and `src/lib/nodemailer.ts`, add:

```env
ADMIN_EMAIL=your-smtp-login-email@example.com
ADMIN_PASSWORD=your-smtp-password-or-api-key
```

> **Note:** In Astro, environment variables accessed via `import.meta.env.ADMIN_EMAIL` inside server-only files (`src/lib/nodemailer.ts`, `src/pages/api/*.ts`) stay on the server and are **never** exposed to the browser.

### 3. Start the development server
```sh
npm run dev
```
Open [http://localhost:4321](http://localhost:4321) in your browser.

---

## Available Commands

Run all commands from the root of the project:

| Command | Action |
| :--- | :--- |
| `npm install` | Installs project dependencies |
| `npm run dev` | Starts the local Astro dev server at `localhost:4321` |
| `npm run build` | Builds the production site and server functions into `./dist/` |
| `npm run preview` | Previews the production build locally |
| `npm run astro ...` | Runs Astro CLI commands (e.g., `npm run astro check`) |

---

## Interview Prep: Questions & Answers

**Q: Why did you use Astro instead of building the whole site in plain React (SPA)?**  
A: Most pages on a clinic/laboratory website (services, about us, branch info) are informational and don't need heavy JavaScript. Astro renders those sections as fast, SEO-friendly static HTML with zero JS by default, and only hydrates interactive parts—like `Navbar`, `AppointmentForm`, `HeroSwiper`, and `Professional`—using React islands (`client:load`).

**Q: What does `client:load` do in `.astro` files?**  
A: It is an Astro client directive that tells Astro to load and hydrate that React component's JavaScript as soon as the page loads, making buttons, modals, carousels, and forms interactive.

**Q: How do your API routes work in an Astro project?**  
A: Files inside `src/pages/api/` export HTTP method handlers like `export const POST: APIRoute = ...`. Setting `export const prerender = false` ensures Astro runs them on the server (via the `@astrojs/vercel` adapter in production) instead of trying to pre-build them as static files.

**Q: Why use Zod on both the frontend and backend?**  
A: Sharing schemas in `src/lib/schema.ts` gives us a single source of truth. On the frontend, `@hookform/resolvers/zod` gives instant validation feedback to the user. On the backend, `schema.parse(data)` ensures no invalid or malicious payload can bypass the UI and reach Nodemailer.

**Q: How are emails sent, and are SMTP credentials safe?**  
A: Emails are sent strictly on the server inside `src/pages/api/appointment.ts` and `src/pages/api/contact.ts` using `nodemailer` (`src/lib/nodemailer.ts`) connected to Brevo's SMTP relay (`smtp-relay.brevo.com`). Credentials are stored in `.env` (`ADMIN_EMAIL`, `ADMIN_PASSWORD`) and read on the server via `import.meta.env`, so they are never bundled into client-side JavaScript.

**Q: How is Tailwind CSS configured in this project?**  
A: It uses Tailwind CSS v4 via the `@tailwindcss/vite` plugin in `astro.config.mjs` and `@import "tailwindcss";` in `src/styles/global.css`, which is imported by `src/layouts/Layout.astro`.
