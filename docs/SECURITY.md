# Security: short threat model

## Assets
- Site content and the business contact details.
- Any customer details collected by a future booking service.

## Trust boundaries
- Visitor's browser to the site.
- The site to third-party image hosting.

## What we care about
- No secrets or customer data in this repository.
- Validate and limit all input on the server when a backend is added.
- Keep dependencies current.

## What we accept
- A static marketing site with no accounts and no stored data.
