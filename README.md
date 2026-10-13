# Bespoke Website

Website build for **Bespoke Contracting LLC** — custom decks and outdoor living, Kansas City metro.
Contact: Tyler Coffey, tyler@bespokecontractingllc.com, 913-708-4765.
Built by TrustFlow AI. Private repo: internal planning and client notes.

Read, in order: [`STATUS.md`](STATUS.md) · [`TASKS.md`](TASKS.md) · [`docs/01-BUILD-PLAN.md`](docs/01-BUILD-PLAN.md) · [`docs/decisions.md`](docs/decisions.md)

| | |
|---|---|
| Domain | `bespokecontractingllc.com` — Squarespace Domains, DNS on Google Cloud DNS, parked "Coming Soon" |
| Email | Google Workspace (MX smtp.google.com) — must survive the DNS cutover untouched |
| Target stack | Astro + Tailwind 4, static, Cloudflare Pages, Resend contact form (cloned from AMC Tile) |
| Pages | Home, Services, Projects (+4 project pages), About, Contact |

Layout: `docs/` planning and truth · `site/` the Astro project (created at go) · `assets/` logos and source photos (gitignored originals).
