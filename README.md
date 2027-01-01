<div align="center">

# Black Bullet: Garage Website + CMS

**A bilingual (English / Arabic) website for a Dubai performance garage, with an admin panel that controls its content, bookings and campaigns.**

![Next.js](https://img.shields.io/badge/Next.js_16-000?logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-20232a?logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-0f172a?logo=tailwindcss)
![Express](https://img.shields.io/badge/Express_5-222?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-13231a?logo=mongodb)

[Backend repo](https://github.com/Moh-nihal/Black-bullet-backend) · [Features](#features) · [Screenshots](#screenshots) · [Run it locally](#run-it-locally)

![Site tour: home page, before/after slider and the switch to Arabic](docs/media/site-tour.gif)

</div>

## About

I built this as a freelance project. The client did not go ahead, so it was never launched, and I am sharing it as a portfolio piece.

This repository is the Next.js app: the public website and the admin panel. The REST API is in [Black-bullet-backend](https://github.com/Moh-nihal/Black-bullet-backend).

> All names, bookings and figures in the images below are made-up demo data.

## Features

### Edit the site without touching code

Change a heading in the admin panel, save, and it is live on the next page load. Home, services, gallery, blog and global settings each have their own editor, with English and Arabic fields side by side.

![Editing the home page heading in the CMS and seeing it on the live site](docs/media/cms-edit.gif)

### Book a slot in four steps

Visitors enter their details, vehicle, service and time. Available times come from the working hours set in the CMS, minus the slots already taken. The form is protected by reCAPTCHA.

![Filling in the four-step booking form](docs/media/booking-flow.gif)

### Run the business from one panel

Bookings, leads, services, blog posts and campaign pages. Campaign landing pages support weighted A/B variants and track views, devices and WhatsApp, call and form conversions.

![Tour of the admin panel](docs/media/admin-tour.gif)

### Also included

- **Full Arabic support:** `/en` and `/ar` routes with a right-to-left layout
- **Auto-translate:** fills in the Arabic fields from the English text, ready for review
- **Interactive gallery:** category filters and a draggable before/after slider
- **SEO basics:** page metadata, `AutoRepair` structured data, a sitemap, and optional Google Analytics and Tag Manager
- **Responsive:** designed for phones as well as desktops

## Screenshots

| Home | Home in Arabic |
| --- | --- |
| ![Home page](docs/media/home.jpg) | ![Arabic home page, right to left](docs/media/home-ar.jpg) |
| **Services** | **Service detail** |
| ![Services page](docs/media/services.jpg) | ![Service detail page](docs/media/service-detail.jpg) |
| **Gallery** | **Blog** |
| ![Gallery with category filters](docs/media/gallery.jpg) | ![Blog page](docs/media/blog.jpg) |
| **Campaign landing page** | **Campaign analytics** |
| ![Landing page with quote form](docs/media/landing.jpg) | ![A/B variant analytics](docs/media/admin-analytics.jpg) |

<details>
<summary><b>More admin screens</b></summary>
<br>

| Dashboard | Bookings |
| --- | --- |
| ![Admin dashboard](docs/media/admin-dashboard.jpg) | ![Booking management](docs/media/admin-bookings.jpg) |
| **Leads** | **Services** |
| ![Lead pipeline](docs/media/admin-leads.jpg) | ![Service catalogue](docs/media/admin-services.jpg) |
| **Bilingual blog editor** | **Gallery** |
| ![Blog editor with English and Arabic fields](docs/media/admin-blog-new.jpg) | ![Gallery management](docs/media/admin-gallery.jpg) |

</details>

<details>
<summary><b>Mobile</b></summary>
<br>

![Home, Arabic home and booking on a phone](docs/media/mobile.jpg)

</details>

## How it fits together

```mermaid
flowchart LR
    V[Visitor] --> N[Next.js app]
    A[Admin] --> N
    N -->|"/api/* proxied"| E[Express API]
    E --> M[(MongoDB)]
    E --> C[Cloudinary<br/>images and video]
    E --> R[Google reCAPTCHA]
    N -->|/api/translate| T[MyMemory<br/>translation]
```

- The browser talks to the API through a Next.js rewrite, so the admin session stays in an `httpOnly` cookie on the same origin.
- `middleware.js` adds the language prefix to public URLs and sends signed-out users to the admin login. The API checks the session again on every admin request.

## Run it locally

You need Node.js 20.19+ and MongoDB 6.0+.

**1. Start the API** by following the [backend README](https://github.com/Moh-nihal/Black-bullet-backend#run-it-locally). It covers seeding the content and creating your first admin.

**2. Start this app**

```bash
git clone https://github.com/Moh-nihal/Black-bullet-frontend.git
cd Black-bullet-frontend
npm install
npm run dev
```

Open <http://localhost:3000> for the site and <http://localhost:3000/admin> for the admin panel.

**3. Optional settings**, in `.env.local`:

| Variable | Purpose | Default |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend address, without `/api` | `http://localhost:5001` |
| `NEXT_PUBLIC_SITE_URL` | Public address, for the sitemap and structured data | `http://localhost:3000` |
| `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` | reCAPTCHA v2 site key | Google's public test key |
| `NEXT_PUBLIC_GA_ID` | Google Analytics ID | off |
| `NEXT_PUBLIC_GTM_ID` | Google Tag Manager ID | off |

## Project structure

```text
app/
  (public)/[locale]/   Public pages: home, services, gallery, blog, booking, landing
  (admin)/admin/       Admin panel
  api/translate/       Translation endpoint
components/            Shared UI
  cms/                 CMS editors and landing page components
lib/                   API client, language helpers, auto-translate
middleware.js          Language prefix and admin redirect
```

## Known issues

Development stopped before launch, so some things are unfinished:

- Some admin figures are placeholders, such as blog engagement and technician numbers.
- Google Reviews has a UI but no API endpoint. The sitemap lists only the fixed pages.

## Credits

Built by [Moh-nihal](https://github.com/Moh-nihal), with [Kaighassy2002](https://github.com/Kaighassy2002) on the backend.
