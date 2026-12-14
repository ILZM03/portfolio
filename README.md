# Ivan Lim — Project Portfolio

Software Engineer (frontend & mobile) based in Malaysia. This repo showcases my projects with screenshots, live links and the current release status of each.
Source code for client and company projects is private; walkthroughs are available on request.

- **Web version:** https://ilzm03.github.io/portfolio/
- **PDF:** [Ivan-Lim-Portfolio.pdf](Ivan-Lim-Portfolio.pdf)
- **Contact:** ivanlimzm@outlook.com · [LinkedIn](https://www.linkedin.com/in/ivan-lim-zhe-min)

| # | Project | Type | Stack | Status | Link |
|---|---|---|---|---|---|
| 01 | [EduSync Mobile](#01--edusync-mobile) | School companion app | Expo · React Native · Spring Boot · Supabase | Prototype, on hold | Demo on request |
| 02 | [Clinkies](#02--clinkies) | Social connection app | React Native · Agora · Pusher · Laravel API | iOS TestFlight | TestFlight on request |
| 03 | [InfluenSync](#03--influensync) | Creator scheduling app | Expo · React Native · Supabase | iOS TestFlight | TestFlight on request |
| 04 | [CodeSync Client Portal](#04--codesync-client-portal) | Client progress portal | React · Vite · Supabase | Live | [portal.codesync.my](https://portal.codesync.my) |
| 05 | [CodeSync Systems](#05--codesync-systems) | Studio website | Next.js · Tailwind · GSAP | Live | [codesync.my](https://codesync.my) |
| 06 | [Evercom Engineering](#06--evercom-engineering) | Client website | PHP · GSAP · Laravel API | Live | [evercom.com.my](https://evercom.com.my) |
| 07 | [Eco Granite](#07--eco-granite) | Client website | HTML/CSS/JS · PHP · MySQL | Live | [ecogranite.com.my](https://ecogranite.com.my) |
| 08 | [AISmart Holidays](#08--aismart-holidays) | Client website | HTML/CSS/JS · Swiper · PHP | Live | [aismartholidays.com](https://aismartholidays.com) |
| 09 | [ERP with AI assistant](#09--erp-with-ai-assistant) | Business system | Node.js · Supabase · Llama 3.1 | In progress | Private |
| 10 | [FootfallCam systems](#10--footfallcam-systems) | Professional work | Electron · C# · ASP.NET Core · Python | In production | Company, private |

### Apps not yet on the app stores

| App | Platform | Where it is now | Next step |
|---|---|---|---|
| InfluenSync | iOS | TestFlight beta | App Store release in Malaysia and Singapore |
| Clinkies | iOS & Android | iOS TestFlight | Not yet scheduled |
| EduSync Mobile | iOS & Android | Team prototype, demo build | On hold |

---

## 01 · EduSync Mobile

**Status:** Team prototype, on hold. Not on the app stores.

A phone-first companion to the EduSync school platform. Students, parents and teachers see attendance, grades, exams, fees and messages from the same live data as the school's web dashboard.

**Role:** Co-founder at CodeSync Systems; built the mobile app front to back.
**Stack:** Expo SDK 57, React Native 0.86, expo-router, Pusher, Spring Boot API, Supabase Postgres, Jest.

<p>
<img src="img/edu-1.jpg" width="190"> <img src="img/edu-2.jpg" width="190"> <img src="img/edu-3.jpg" width="190"> <img src="img/edu-4.jpg" width="190">
</p>

- Three role-based experiences (student, parent, instructor) in one codebase, each with its own navigation shell.
- Reads the same backend and database as the web dashboard, so both always show the same data.
- 15-second request ceilings and de-duplicated token refresh for unreliable school wifi.
- Realtime updates over Pusher; a self-contained web demo packaged as a Windows .exe for presentations.

## 02 · Clinkies

**Status:** iOS TestFlight. Not on the App Store yet.

<img src="img/clinkies-icon.png" width="96" align="right">

A social app for meeting new people and turning online chats into real meetups.

**Role:** Mobile developer, user app.
**Stack:** React Native 0.76, Expo 52 + EAS, Redux Toolkit, Agora RTC, Firebase Cloud Messaging, Pusher, Laravel REST API.

- 38 screens across onboarding, chat, calls, social feed, meetups and account security, backed by 9 API service modules.
- Random chat matching by interests, friends, and realtime chat with photos, video, documents and voice notes.
- One-to-one voice and video calls on Agora with incoming, connecting and in-call screens.
- Offline meetups: host or join events with invitations and per-pax or auto-split pricing.
- IC capture and face verification, device management, OTP and session-expiry handling.

## 03 · InfluenSync

**Status:** iOS TestFlight. App Store release planned for Malaysia and Singapore.

A scheduling app for content creators: one calendar for shoots and posts, with clash detection, a free-slot finder and hour tracking.

**Role:** Front-end lead; backend by a CodeSync partner.
**Stack:** Expo, React Native, Supabase, Edge Functions, GitHub Actions.

- Calendar with clash detection and a free-slot finder; hour tracking with break reminders; content pipeline.
- Row-level security on every table, database tests, and CI/CD (staging on merge, production on approval).

## 04 · CodeSync Client Portal

**Status:** Live at [portal.codesync.my](https://portal.codesync.my)

Progress portal where the studio's clients follow their projects.

**Stack:** React, Vite, Supabase, PostgreSQL.

<p><img src="img/portal-hero.jpg" width="620"> <img src="img/portal-m.jpg" width="150"></p>

- Drag-and-drop Kanban with custom columns, Gantt timeline, comments, activity log and meeting reports.
- Bookings inbox that turns website enquiries into confirmed calls; client access enforced with row-level security.

## 05 · CodeSync Systems

**Status:** Live at [codesync.my](https://codesync.my)

Marketing site for my software studio: services, process, work, pricing, FAQ, contact form and intro-call booking.

**Stack:** Next.js, React, Tailwind CSS, GSAP, PHP, CI/CD.

<p><img src="img/codesync-hero.jpg" width="620"> <img src="img/codesync-m.jpg" width="150"></p>

## 06 · Evercom Engineering

Company website for a Melaka electrical contractor with 30+ years in business. **Live:** [evercom.com.my](https://evercom.com.my)

**Stack:** PHP, HTML/CSS/JS, GSAP ScrollTrigger, Laravel API, PHPMailer, reCAPTCHA.

<p><img src="img/evercom-hero.jpg" width="620"> <img src="img/evercom-m.jpg" width="150"></p>

- Service listings pulled from a Laravel back office, so the client updates content without code changes.
- GSAP scroll animations and counters; contact form via PHPMailer, protected by reCAPTCHA.

## 07 · Eco Granite

Website for a Johor company that turns quarry waste into useful products. **Live:** [ecogranite.com.my](https://ecogranite.com.my)

**Stack:** HTML/CSS/JS, PHP, MySQL, Swiper, PHPMailer, reCAPTCHA.

<p><img src="img/ecogranite-hero.jpg" width="620"> <img src="img/ecogranite-m.jpg" width="150"></p>

- Consultation form stored in MySQL and emailed via PHPMailer, with reCAPTCHA.
- Dedicated pages for each service; responsive navigation for phones.

## 08 · AISmart Holidays

Travel agency website with domestic and international tour packages. **Live:** [aismartholidays.com](https://aismartholidays.com)

**Stack:** HTML/CSS/JS, Swiper 11, jQuery, PHP, PHPMailer, reCAPTCHA.

<p><img src="img/aismart-hero.jpg" width="620"> <img src="img/aismart-m.jpg" width="150"></p>

- Package catalogue with pricing and minimum group size; touch-friendly Swiper carousels.
- Booking enquiries emailed via PHPMailer with reCAPTCHA; about, packages and blog pages.

## 09 · ERP with AI assistant

**Status:** In progress.

An ERP where staff ask a chatbot to carry out actions, such as leave applications, through tool calling on a local Llama 3.1 (8B) model via Ollama: no API cost, and company data stays on its own server. Validation and retry logic guard the model's output.

**Stack:** Node.js, Supabase, Llama 3.1, Ollama.

## 10 · FootfallCam systems

**Status:** Company systems in production use. Software Engineer, Apr – Nov 2026.

- **FootfallTools:** Electron factory app to commission, flash, test, calibrate, QC and label every device, with parallel multi-device testing and Data Matrix label printing over TSPL.
- **Analytics Manager V9:** customer platform for clients such as Kering, Watsons and Decathlon; 25+ features, faster pages, an Australia rollout, and French and Chinese localisation.
- **AI model operations:** workspaces for the model registry, training, conversion and bulk deployment, plus internal tools for incidents, forecasts and ticket routing.
