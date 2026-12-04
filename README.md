# JP Glass — Business Website

A responsive business website for **JP Glass Balustrades**, a custom glass installation company serving Auckland, New Zealand. Customers can compare glass and hardware options, browse installation examples, and request a quote with photos of their project.

[Project website](https://jpglass.co.nz) · [Homepage](screenshots/home-full.png) · [Services](screenshots/services-full.png) · [Gallery](screenshots/gallery-full.png) · [Contact](screenshots/contact-full.png)

## Features

- **Service catalogue** covering glass balustrades, glass pool fencing and gates, shower boxes, custom stair glass, and handrails. Each service has its own page with product options and examples.
- **Interactive product previews** for frameless, sliding, and walk-in shower boxes, plus shower sets. Customers can browse available shapes and finishes and switch between clear and Euro Black glass on framed balustrade and pool fence options.
- **Project gallery** organised by service, with enlarged photos that visitors can browse using the arrow keys.
- **Quote enquiry form** with service-specific finish choices and optional project photos. The form validates inputs in the browser, and `POST /api/contact` validates the submission again before sending it through Resend. The email includes the submitted photos and sets the customer's address as the reply-to address.
- **Search metadata** with page titles and descriptions, Open Graph metadata, and an XML sitemap at `/sitemap.xml` that includes the individual service pages.

## Tech stack

| Area | Technologies |
| --- | --- |
| Application | Next.js 16 App Router, React 19, TypeScript |
| Styling | Tailwind CSS 4 and CSS Modules |
| UI tooling | Custom React components, Lucide React icons, and a shadcn/ui setup based on Base UI |
| Forms and validation | React Hook Form and Zod |
| Email | Resend via a Next.js Route Handler |

## My role

**Tay Oh — Web Developer and UI/UX Designer**

I designed and built the site's navigation, responsive page layouts, reusable service components, product previews, and quote enquiry flow. I used a shared service catalogue to drive the service pages and gallery so descriptions, options, and example photos could be maintained in one place.

## Run locally

Use Node.js 20.9 or newer and npm.

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Use `npm run lint` to run ESLint, `npm run build` to create a production build, and `npm run start` to serve that build locally.

### Configure quote emails

Copy [`.env.example`](.env.example) to `.env.local` and set these values to enable email delivery. Use a test inbox when checking the form locally.

| Variable | Purpose |
| --- | --- |
| `RESEND_API_KEY` | Server-side API key for Resend |
| `RESEND_FROM_EMAIL` | Sender address authorised in Resend |
| `QUOTE_TO_EMAIL` | Inbox that receives quote requests |

## Key files

| Path | Purpose |
| --- | --- |
| [`src/app/`](src/app/) | Pages, service detail routes, and sitemap |
| [`src/data/services.ts`](src/data/services.ts) | Service descriptions, options, and gallery examples |
| [`src/components/QuoteForm.tsx`](src/components/QuoteForm.tsx) | Quote form, client validation, and photo selection |
| [`src/app/api/contact/route.ts`](src/app/api/contact/route.ts) | Server validation and email delivery |
| [`public/images/`](public/images/) | Product photos and site images |
