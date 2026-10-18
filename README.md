# Ivan Lim — Project Portfolio

Software Engineer (frontend & mobile) based in Malaysia. This repo showcases my projects with screenshots and live links.
Source code for client and company projects is private; walkthroughs are available on request.

- **Web version:** https://ilzm03.github.io/portfolio/
- **PDF:** [Ivan-Lim-Portfolio.pdf](Ivan-Lim-Portfolio.pdf)
- **Contact:** limzmivan@outlook.com · [LinkedIn](https://www.linkedin.com/in/ivan-lim-zhemin)

| # | Project | Type | Stack | Link |
|---|---|---|---|---|
| 01 | [EduSync Mobile](#01--edusync-mobile) | School companion app | Expo · React Native · Spring Boot · Supabase | Demo on request |
| 02 | [Clinkies](#02--clinkies) | Social connection app | React Native · Agora · Pusher · Laravel API | iOS TestFlight |
| 03 | [Evercom Engineering](#03--evercom-engineering) | Client website | PHP · GSAP · Laravel API | [evercom.com.my](https://evercom.com.my) |
| 04 | [Eco Granite](#04--eco-granite) | Client website | HTML/CSS/JS · PHP · MySQL | [ecogranite.com.my](https://ecogranite.com.my) |
| 05 | [AISmart Holidays](#05--aismart-holidays) | Client website | HTML/CSS/JS · Swiper · PHP | [aismartholidays.com](https://aismartholidays.com) |

---

## 01 · EduSync Mobile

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

<img src="img/clinkies-icon.png" width="96" align="right">

A social app for meeting new people and turning online chats into real meetups.

**Role:** Mobile developer, user app.
**Stack:** React Native 0.76, Expo 52 + EAS, Redux Toolkit, Agora RTC, Firebase Cloud Messaging, Pusher, Laravel REST API.

- 38 screens across onboarding, chat, calls, social feed, meetups and account security, backed by 9 API service modules.
- Random chat matching by interests, friends, and realtime chat with photos, video, documents and voice notes.
- One-to-one voice and video calls on Agora with incoming, connecting and in-call screens.
- Offline meetups: host or join events with invitations and per-pax or auto-split pricing.
- IC capture and face verification, device management, OTP and session-expiry handling.

## 03 · Evercom Engineering

Company website for a Melaka electrical contractor with 30+ years in business. **Live:** [evercom.com.my](https://evercom.com.my)

**Stack:** PHP, HTML/CSS/JS, GSAP ScrollTrigger, Laravel API, PHPMailer, reCAPTCHA.

<p><img src="img/evercom-hero.jpg" width="620"> <img src="img/evercom-m.jpg" width="150"></p>

- Service listings pulled from a Laravel back office, so the client updates content without code changes.
- GSAP scroll animations and counters; contact form via PHPMailer, protected by reCAPTCHA.

## 04 · Eco Granite

Website for a Johor company that turns quarry waste into useful products. **Live:** [ecogranite.com.my](https://ecogranite.com.my)

**Stack:** HTML/CSS/JS, PHP, MySQL, Swiper, PHPMailer, reCAPTCHA.

<p><img src="img/ecogranite-hero.jpg" width="620"> <img src="img/ecogranite-m.jpg" width="150"></p>

- Consultation form stored in MySQL and emailed via PHPMailer, with reCAPTCHA.
- Dedicated pages for each service; responsive navigation for phones.

## 05 · AISmart Holidays

Travel agency website with domestic and international tour packages. **Live:** [aismartholidays.com](https://aismartholidays.com)

**Stack:** HTML/CSS/JS, Swiper 11, jQuery, PHP, PHPMailer, reCAPTCHA.

<p><img src="img/aismart-hero.jpg" width="620"> <img src="img/aismart-m.jpg" width="150"></p>

- Package catalogue with pricing and minimum group size; touch-friendly Swiper carousels.
- Booking enquiries emailed via PHPMailer with reCAPTCHA; about, packages and blog pages.
