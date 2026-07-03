# Movva Home Web Page — PRD

## Original Problem Statement
> Create my home web page using this https://www.google.com/maps/place/16°34'17.3"N+80°56'34.6"E/@16.5715081,80.9223484,14z

Owner: **Movva Sri Venkata Balaji**  
Location: **Movva Village, Krishna District, Andhra Pradesh, India** (16.571468° N, 80.942948° E)  
Contact: **+91 89858 21512** · **movvarevanth8@gmail.com**

## User Choices
- Personal home / portfolio page centered on home location on a map.
- Sections: name/greeting, about/bio, photo gallery of home, address + Google Maps embed, contact form + contact details.
- Design: Dark & premium, "surprise me" → **Luxury editorial (Archetype 5)**.

## Architecture
- **Frontend**: React 19 + Tailwind + Shadcn/UI + Sonner + Framer Motion available.
- **Backend**: FastAPI + Motor (MongoDB) — routes under `/api`.
- **DB**: MongoDB via `MONGO_URL`, database `test_database`, collections: `status_checks`, `contact_messages`.

## What's Implemented (2026-12)
- Hero (cinematic overlay with name, tagline, coordinates, CTA).
- About (asymmetric 12-col split with bio + fields image + region metrics).
- Gallery (Tetris/bento grid of 3 curated home images + editorial pull-quote).
- Location (glassmorphic Google Maps iframe centered on 16.571468, 80.942948, address, lat/lng, "Open in Google Maps" link).
- Contact (editorial form → POST `/api/contact`, phone `tel:` link, email `mailto:` link, postal block; success/error toasts via Sonner).
- Navbar with smooth scroll + mobile menu.
- Footer.
- Backend `POST /api/contact` (validates via `EmailStr` + min_length; stores in `contact_messages`) and `GET /api/contact` (list).

## Testing
- iteration_1.json: 100% pass across backend + frontend.

## Prioritized Backlog
- **P1**: Email notification to `movvarevanth8@gmail.com` when a contact form is submitted (integration: Resend or SendGrid).
- **P2**: Add a private "Visitor Log" admin page listing all `contact_messages` (with auth).
- **P2**: Add more gallery photos (real photos of the actual home) — currently uses curated Unsplash placeholders.
- **P3**: SEO/OG tags + favicon customization; multilingual (English + Telugu).
- **P3**: RSVP / "Book a visit" calendar with date picker.

## Personas
- **Family & friends**: quickly find location and reach out.
- **Visitors / guests**: get directions via the map, send a message before arriving.
- **Owner (Balaji)**: showcase the home and receive messages.
