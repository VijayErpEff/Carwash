# Mobile car detailing marketing site

One-page marketing site with a booking form (front-end demo).

## Stack
Next.js 14 (App Router), React 18, Framer Motion, CSS Modules, TypeScript.

## Layout
- `app/`: layout, page, `globals.css` tokens, icons, web manifest, iOS startup image
- `components/`: one component and CSS module per page section
- `lib/site.ts`: all copy, services, prices, areas, FAQs
- `lib/images.ts`: photo URLs and alt text
- `lib/brandArt.ts`: logo art for generated icons

## Commands
- `npm ci`, `npm run dev`, `npm run build`, `npm start`, `npx tsc --noEmit`
- `npm run lint` does not work yet: no ESLint setup, so it stops at a prompt.

## Conventions
- Colours are named OKLCH tokens in `app/globals.css`. No raw hex in components.
- Edit text in `lib/site.ts`, not in components.
- Content must be visible without JavaScript and with reduced motion.

## Goals
- Show the services and get a booking request.
## Non-goals
- To confirm: booking backend, payments, app.

## Gotchas
- The booking form sends nothing. It waits, then shows success (`components/BookCta.tsx`). Wire it up before real use.
- To confirm: phone number, review count, testimonials and stats are real before launch.
- README is out of date on colours, display font and next steps. The code uses a light blue theme and Archivo.

## More
- `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`, `REVIEW.md`
- Verify changes with `.claude/skills/verify/SKILL.md`
