# Bespoke Website — project rules

Website build for **Bespoke Contracting LLC** (Tyler Coffey, Kansas City metro). Built by TrustFlow AI.
Read `STATUS.md`, `TASKS.md`, `docs/decisions.md` tail first. Plan: `docs/01-BUILD-PLAN.md`.

## Facts you must not get wrong
1. **Say "insured", never "licensed."** Tyler has no GC license yet. No license number anywhere.
2. **Email is Google Workspace on the apex MX.** Any DNS change must keep MX, SPF, DKIM, DMARC intact. Snapshot before touching DNS. Never enable Cloudflare Email Routing.
3. **Home-based business.** Never publish the Grandview street address. Schema uses locality/region only; GBP runs as a service-area business.
4. **Decks and outdoor living only.** No bathrooms, flooring, drywall, cleaning, or handyman copy.
5. **Deploy from `site/`, never the repo root** (Wrangler resolves `functions/` from the working directory). A correct deploy prints `Uploading Functions bundle`; an empty `POST /api/contact` must return 400.
6. **No secrets in the repo.** Resend and Turnstile keys live only in the Cloudflare Pages dashboard.

## Conventions
- Business facts live once in `site/src/data/site.ts`, mirrored from `docs/00-FACT-SHEET.md` (written at go).
- Every unconfirmed claim is tagged `[CONFIRM]` in copy. Nothing tagged ships.
- Originals in `assets/photos-src/` are gitignored; only processed images in `site/src/assets/` are committed.
- Client-facing copy: short sentences, plain trade language, Tyler's own words where he gave them.
