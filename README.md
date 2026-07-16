# gr-portal — client link viewer

Static viewer for auto-service work-order links. A customer receives a link from
their garage, opens it, and sees the estimate, the vehicle inspection report and
the service history for **their own** work order — then can approve the estimate.

## Why this exists

The page itself is rendered by a Supabase Edge Function. Supabase serves function
responses from the shared `*.supabase.co` domain as `Content-Type: text/plain`
with a `sandbox` CSP — an anti-phishing measure protecting *their* shared domain.
A real HTML page therefore cannot render there. The documented alternatives are a
custom function domain (paid) or **static hosting on your own domain** — this repo
is the latter.

This viewer is intentionally **thin**: it fetches the already-rendered HTML from
the function and displays it. All rendering (localisation, inspection statuses,
signed photo URLs, escaping) stays in the function, so there is exactly one
source of truth and no second copy to drift.

## Security notes

- **No secrets here.** The function URL is public by design; access is granted by
  the per-work-order token (a random uuid) in `?t=`, which the garage issues and
  can revoke at any time.
- The function only returns customer-facing fields — never cost, markup or margin,
  and no personal data of the customer.
- The viewer's origin must be allow-listed for CORS in the function.

## Usage

```
https://survivaldimon.github.io/gr-portal/?t=<token>[&lang=ru]
```

Default language is Czech; `?lang=ru` switches to Russian.

## Source

Maintained in the private application repository under `web/client-portal/`,
alongside the `client-share` function it talks to. This repo is the deploy target
only — edit it there, not here.
