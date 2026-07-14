# Transformation Zone — Website Design Spec

**Date:** 2026-07-13
**Goal:** Clone the gymfito.vercel.app layout/structure, rebranded for **Transformation Zone** (Lucknow gym) using the TZ brand guidelines, logo, real gym info, and provided stock imagery.

## Decisions (approved)
- **Content:** Real gym info throughout (no lorem ipsum). Real reviews used as testimonials.
- **Theme:** Dark charcoal base + **gold `#F9CC11`** accent (not gymfito orange). Matches reference layout and the dark-background TZ logo PNG.
- **Tech:** Hand-written custom CSS with design tokens + vanilla JS. Multi-page static HTML. No framework.
- **Responsive:** Full desktop + mobile.
- **Fonts:** Headings = Oswald/Anton (condensed, all-caps). Body = Inter. Google Fonts.

## Design tokens
| Token | Value |
|-------|-------|
| `--color-bg` | `#17171A` |
| `--color-surface` | `#201F24` |
| `--color-surface-2` | `#2A2A30` |
| `--color-charcoal` | `#3F3F43` |
| `--color-gold` | `#F9CC11` |
| `--color-text` | `#E9E9E7` |
| `--color-muted` | `#9A9A9C` |
| `--color-heading` | `#FFFFFF` |
| `--color-border` | `rgba(255,255,255,0.09)` |

## Pages & sections
- **Global header:** topbar (email + socials) · TZ logo · nav (Home/About/Services/Contact) · hamburger (mobile). Sticky.
- **index.html:** hero slider → gold marquee → intro strip (LIVE UP / TRAIN HARD) → animated stat counters → why-choose-us features (4) → services preview → SCHEDULE (hours table) → footer.
- **about.html:** ABOUT US banner → image collage + experience badge → 4 features → stats → testimonials (real reviews) → partner strip → footer.
- **services.html:** SERVICES banner → numbered service cards (Personal Training, Group Fitness Classes, Strength & Conditioning, Cardio Zone) → footer.
- **contact.html:** CONTACT US banner → Google map (Lucknow) → contact form + info cards → footer.
- **Global footer:** Location & Contact · Quick Links · Social · brand blurb + phone · copyright.

## Real content
- **Name:** Transformation Zone · **Rating:** 4.8 (329 reviews)
- **Address:** VIP Rd, Geetapalli, Ramprasad Bismil Nagar, Alambagh, Lucknow, UP 226005
- **Phone:** 087073 38529 · **Email:** transformationzone.lko@gmail.com (placeholder — no real email supplied)
- **Hours:** Mon–Sat 6:00 AM – 10:30 PM · Sunday Closed
- **Testimonials:** Kishan Verma, Akash Gupta, Abhishek Malhotra, Saurabh Singh (from reviews)

## Asset mapping
- Hero: `hero_slider_bg_4.png`, `strong-man-training-gym`, `low-angle...barbell`
- Intro/features: `deadlift.jpg`, battle-ropes shots
- About collage: `about_1.jpg`, `about_2.jpg`
- Services: `classes_2/3/4.jpg`, `woman-working-out-gym-floor`
- Testimonial: `testimonial.jpg`
- Logo: `tz logo.png`
