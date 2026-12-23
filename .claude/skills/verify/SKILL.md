---
name: verify
description: Use after any change to the car detailing site, before saying it works or committing.
---

# Verify a change in carwash

Show the output of every command. Do not just claim success.

## 1. Copy, install, build
npm on /mnt/c is slow, so work in a temp copy. Env files are left out on purpose.

~~~bash
rm -rf /tmp/verify-carwash && mkdir -p /tmp/verify-carwash
tar --exclude=node_modules --exclude=.next --exclude=.git --exclude=.env --exclude='.env*.local' -cf - . | tar -xf - -C /tmp/verify-carwash
cd /tmp/verify-carwash
npm ci
npx tsc --noEmit
npm run build
~~~

There is no lint step: ESLint is not set up. The build fetches Google Fonts, so it needs network.

## 2. Run it
~~~bash
npx next start -p 3313
curl -s -o /dev/null -w '%{http_code}' http://localhost:3313/
~~~

Submit the booking form empty and filled. It should show field errors, then the success panel. Nothing is sent anywhere.

## 3. Look at the changed pages
- Screenshots at phone width (390px) and desktop width (1440px).
- Tab through: every control reachable, focus ring visible.
- Contrast: text at least 4.5:1, large text 3:1. Measure new colour pairs.
- Turn on reduced motion and reload. Content must still show.
- No console errors. No sideways scroll on phone.

## Last checked (2026-12-23)
- Ran: npm ci, tsc, build (pass), home page 200. npm run lint fails at an interactive prompt.
- Not run: form in a browser, screenshots, keyboard and contrast checks.
