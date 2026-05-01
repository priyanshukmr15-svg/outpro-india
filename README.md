# Outpro.India — Corporate Website

A premium, fully responsive corporate website for Outpro.India built with React, Vite, and Tailwind CSS. Contact form submissions are stored in PostgreSQL via Vercel Serverless Functions.

## Tech Stack

- **Frontend:** React 19, Vite 6, Tailwind CSS 4
- **Routing:** Wouter
- **Forms:** React Hook Form + Zod
- **Data Fetching:** TanStack Query
- **API:** Vercel Serverless Functions (Node.js)
- **Database:** PostgreSQL (Neon, Supabase, or any PG provider)

## Folder Structure

```
outpro-india/
├── api/
│   └── contact.ts         # Serverless API: GET & POST /api/contact
├── public/
│   ├── hero-bg.png
│   ├── portfolio-*.png
│   ├── opengraph.jpg
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── cards/         # ServiceCard, ProjectCard, TestimonialCard
│   │   ├── layout/        # Navbar, Footer
│   │   └── ui/            # Button, Form, Input, Toast, etc.
│   ├── hooks/
│   │   ├── use-contact.ts # Contact form mutation hook
│   │   └── use-toast.ts
│   ├── lib/
│   │   ├── data.ts        # Site content (services, portfolio, team, testimonials)
│   │   └── utils.ts
│   ├── pages/
│   │   ├── home.tsx
│   │   ├── about.tsx
│   │   ├── services.tsx
│   │   ├── service-detail.tsx
│   │   ├── portfolio.tsx
│   │   ├── testimonials.tsx
│   │   ├── contact.tsx
│   │   └── not-found.tsx
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── vercel.json
```

## Local Development

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_postgresql_connection_string
```

You can get a free PostgreSQL database from:
- [Neon](https://neon.tech) (recommended for Vercel)
- [Supabase](https://supabase.com)
- [Railway](https://railway.app)

### 3. Run locally

```bash
npm run dev
```

The frontend will be at `http://localhost:3000`.

> **Note:** For local API testing, you need to run the Vercel dev server instead:
> ```bash
> npx vercel dev
> ```
> This runs everything (frontend + API functions) on one port with proper routing.

## Deploying to Vercel

### Step 1: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Outpro.India corporate website"
git remote add origin https://github.com/YOUR_USERNAME/outpro-india.git
git push -u origin main
```

### Step 2: Import to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Vercel will auto-detect Vite — confirm the following settings:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`

### Step 3: Add environment variables

In Vercel project settings → **Environment Variables**, add:

| Key | Value |
|-----|-------|
| `DATABASE_URL` | Your PostgreSQL connection string |

For Neon, your URL looks like:
```
postgresql://user:password@ep-xxx.us-east-1.aws.neon.tech/neondb?sslmode=require
```

### Step 4: Deploy

Click **Deploy**. Vercel will build and deploy your site. The contact form API (`/api/contact`) will auto-provision and create the `contacts` table on first request.

## Customisation

### Update company content

Edit `src/lib/data.ts` to update:
- Services (title, description, benefits, process steps)
- Portfolio projects (KPIs, images, descriptions)
- Team members
- Testimonials

### Replace placeholder images

Replace the images in `public/` with your actual photos:
- `hero-bg.png` — hero section background
- `portfolio-finedge.png`, `portfolio-healthpulse.png`, `portfolio-retailx.png`, `portfolio-govconnect.png` — project thumbnails
- `opengraph.jpg` — social share preview (1200x630px)

### Change brand colours

Edit the CSS variables in `src/index.css` under `:root`:
- `--primary` — main accent colour (currently electric orange)
- `--secondary` — dark background/secondary sections (currently deep navy)

## Contact Form

Submissions are stored in a `contacts` table in your PostgreSQL database with these fields:
- `id`, `name`, `email`, `phone`, `company`, `message`, `service`, `created_at`

To view submissions, query your database directly or add an admin UI.
