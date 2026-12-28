# Cedarline Dental — demo build

A single-file demo website for a fictional two-chair dental practice in South Lamar, Austin, TX. Built as a design sample for small-business web design work.

**Live:** https://kareemqam226.github.io/cedarline-dental/

> Demo build. Cedarline Dental is not a real practice: the address, phone number, staff, prices and reviews on the page are invented for this design sample.

## What a typical dental site gets wrong, and what this one does instead

| The usual site | This one |
| --- | --- |
| "Welcome to our practice" and a stock photo of a smiling model | Names the two chairs, the street, the dentist, and the one thing patients actually want: same-day slots for pain |
| Prices hidden behind "call for a quote" | A published cash price table — new patient exam, cleaning, crown, implant, whitening — plus what insurance does and does not cover |
| One phone number, no hours visible | Hours strip at the top, today highlighted in the hours table, a fixed call/book bar on mobile |
| A 12-field contact form that goes nowhere | Four fields, inline validation, and the next three open slots shown before the form |
| Stock team photos with no credentials | Three named people with school, years, and what each one actually does |
| Reviews as anonymous stars | Three real-sounding testimonials with treatment, neighbourhood and review source |

## Build notes

- One self-contained `index.html` (~46 KB). No framework, no build step, no image files: the whole page is HTML, CSS and about 40 lines of JavaScript.
- Fraunces and Inter loaded from Google Fonts with system-font fallbacks, so the page still reads correctly if the font CDN is slow.
- Mobile-first: verified at 390 px, 768 px and 1440 px with no horizontal overflow.
- `noindex` meta tag, and the footer states plainly that this is a demo, so the page can never be mistaken for a real practice.
- Accessibility basics: skip link, visible focus states, labelled form fields, `aria-expanded` on the FAQ accordion, reduced-motion support.

Built by Kareem Qamhawi as a portfolio piece for small-business web design.
