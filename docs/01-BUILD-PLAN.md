# Bespoke Website — Build Plan (draft 2026-10-13, pre-go)

Project folder on go: `C:/Users/elija/Desktop/TF websites/Bespoke Website/`
Client: Bespoke Contracting LLC — Tyler Coffey — tyler@bespokecontractingllc.com — 913-708-4765
Source thread: Gmail "Website Pre Build" (David Springer ↔ Tyler, 2026-10-08 → 2026-10-13)

## 1. Verified facts (2026-10-13)
- Domain bespokecontractingllc.com. Registrar: Squarespace Domains (ex-Google Domains). Nameservers: ns-cloud-c1..c4.googledomains.com (Google Cloud DNS managed through Squarespace).
- Apex A → 198.185.159.144 (Squarespace parking "Coming Soon"). www CNAME → ext-sq.squarespace.com. No Squarespace site plan.
- MX → smtp.google.com (Google Workspace). SPF: v=spf1 include:_spf.google.com ~all. DKIM/DMARC not yet checked — snapshot before any DNS change.
- Google Business Profile: "Bespoke Contracting", category General contractor, address 12721 Bristol Ave, Grandview MO 64030 (public today; Tyler wants it hidden), hours 9–5, phone 913-708-4765, 0 reviews, 2 photos, no website.
- Photo zip on Drive: Bespoke_Website_Photos.zip, 427 MB, owner Tyler, shared 2026-10-13.
- Tooling: Node 26.7, npm 11.19, gh logged in (elichristo448), Cloudflare account admin@trustflowai.com. Wrangler to be installed in the new project.
- Reuse source: TF websites/AMC tile/site (Astro + Tailwind 4 + Cloudflare Pages + Resend form + Turnstile hook, live since 2026-09-22).

## 2. Stack
Astro (static) + Tailwind 4, self-hosted fonts, Astro Image (AVIF/WebP), Cloudflare Pages, Pages Function /api/contact → Resend, honeypot + Turnstile, sitemap integration, trailingSlash always.
Repo: Trust-Flow-AI/bespoke-website (private). Deploy from site/ (AMC rule: functions bundle must upload).

## 3. Sitemap
- `/` Home
- `/services/` Decks + Outdoor Living (anchors, FAQ)
- `/projects/` Project index (4 featured + supporting work)
- `/projects/baltimore-avenue/` 3-story staircase + 30 ft deck (hero project)
- `/projects/college-avenue/` PVC tear-out & rebuild (before/after)
- `/projects/brickplant-porch/` Porch reconstruction
- `/projects/lowell-avenue/` Cedar-tone PT deck, phase 2 roof = proposed
- `/about/` Tyler, process, warranty, insurance, service area
- `/contact/` Call / text / email / form
- `/thank-you/` (noindex), `/privacy/`, `/404`

## 4. Page specs
HOME: dark hero (Baltimore Ave photo, slogan, "Request a consultation" + tap-to-call) · trust strip (Insured · Free consultation & ballpark · Workmanship warranty · Custom design & CAD) · "What we build" 2 cards (Decks / Outdoor living) · 4 featured projects grid · "Why Bespoke" (solid, detailed, thought-through; CAD renderings) · 3 testimonials · service area band · final CTA.

SERVICES: Decks: new custom, tear-out/rebuild, rehab/resurface, structural repair, stairs, railings (wood/aluminum/mixed), pergolas, covered decks, porches, stain & seal. Materials: PT pine framing, cedar-tone PT, capped/solid composite (Trex, TimberTech), PVC. Outdoor living: patios, walkways, retaining walls, fencing & gates, pavilions, gazebos, screened porches, outdoor kitchens/grill islands, firepit areas, water features, optional murals. Process: consult → design (paid, scoped) → build → protect. FAQ (6–8 Q): composite vs PVC vs wood, cost drivers, timeline, permits, warranty, small repairs, design fee, service area. FAQPage schema.

PROJECTS: index with 4 featured cards + "More work" row (ground deck/firepit, koi pond, Montauk cabin repair + mural, Sheffield stone wall & site prep). Detail pages: 1 hero, story paragraph from Tyler's notes, before/progress/after groups, materials list, matched testimonial (Caleb→Lowell, Dr. Johns→Baltimore, Sharon→Montauk, anonymous→Brickplant). Hadley and misc framing/pergola: HOLD until better photos.

ABOUT: Tyler's story (3 yrs Bespoke, civil engineering pursuit, CAD/SketchUp planning), what "Bespoke" means, insured, warranty summary, service area list, GBP link.

CONTACT: big phone (tel: + sms: links), email, hours (9–5 per GBP, [CONFIRM]), service area. Form: name*, phone*, email, preferred contact (call/text/email), city or ZIP*, project type (select), description*, honeypot, Turnstile. Photo upload: decision pending.

## 5. Copy rules
- "Insured", never "licensed". No license number. GL amount: decision pending.
- Warranty: generic line unless Tyler confirms the 1 yr / 5 yr terms for publication. Terms live in the written agreement.
- Design/drawings are paid, scoped before work begins. Consult + ballpark free.
- Expansion services (kitchens, pavilions, etc.) listed as services with no fake photos.
- Trim long testimonials; keep outdoor-relevant portions. Anonymous porch quote stays unnamed.
- Every unconfirmed claim tagged [CONFIRM] in the copy deck; nothing [CONFIRM] ships.

## 6. Design
Black / gold / white. Dark charcoal (#141414) hero and footer, white content bands, warm gray secondary band, gold (~#B8973A, AA-checked per band) for accents and rules only, never body text. Brown/silver reserved for photo-matching.
Type option A (recommended): refined serif display (Cormorant Garamond or Fraunces) + Inter body. Option B: strong sans (Manrope/Archivo) + Inter.
Logo: Tyler's SVG (black/gold on light, white/gold on dark). Imagery: photos do the talking; no stock.

## 7. SEO / AIO
Keywords: deck builder Kansas City · custom deck builder Overland Park / Leawood / Prairie Village · composite & PVC deck installation Johnson County KS · deck replacement Kansas City MO · outdoor living contractor Kansas City.
Per page: unique title + description, canonical, OG image (gold on black with logo), breadcrumbs.
Schema: GeneralContractor (@id business) with telephone, email, areaServed cities, address = locality/region only (no street), sameAs GBP; WebSite; BreadcrumbList; FAQPage on Services; ImageObject captions on projects.
Files: sitemap-index.xml, robots.txt, llms.txt (facts + notes for summarizers), descriptive alt text.
GBP work (Tyler's account, we guide): primary category Deck builder, secondary General contractor; hide address (service-area business); add website, services, 10+ photos; send review link to the 6 testimonial authors.
Search Console: verify via DNS TXT, submit sitemap.

## 8. Performance & accessibility
Lighthouse mobile ≥ 95 all four. Hero ≤ 200 KB AVIF, srcset, lazy below fold, fonts preloaded woff2 subsets, zero JS except form enhancement + optional 2 KB lightbox. Contrast AA on every band. Skip link, focus styles, 44 px tap targets.

## 9. Form & email
Resend from leads@send.bespokecontractingllc.com (subdomain verified, apex untouched). NOTIFY_TO tyler@ (+ optional second address). Auto-reply to the lead. Empty POST must return 400 after every deploy (functions bundle check).

## 10. Launch & DNS (recommended path: nameservers → Cloudflare)
1. Snapshot every record (NS/MX/TXT/CNAME incl. google._domainkey, _dmarc, any site-verification TXT).
2. Add zone in Cloudflare; audit import vs snapshot; MX/SPF/DKIM/DMARC DNS-only.
3. Pages custom domain apex + www (www 301 → apex). Set NOTIFY_TO, FROM_ADDRESS, RESEND_API_KEY, TURNSTILE_SECRET, PUBLIC_ALLOW_INDEX=1.
4. Tue–Thu morning: change nameservers at Squarespace Domains. Verify mail: send/receive test to tyler@ within 10 min.
5. Resend subdomain records; test form end-to-end; /smoke; submit sitemap; GBP website link.
Rollback: nameservers back to Google Cloud DNS (records untouched there).
Alternative (no Squarespace login): keep Google Cloud DNS, www CNAME → pages.dev, apex needs forwarding at Squarespace. Messier; avoid.

## 11. Timeline (Elijah + Claude, ~15 h)
- Day 1 (5 h): repo + scaffold from AMC, tokens/fonts/logo, Header/Footer, Home, Contact + Function, preview deploy (noindex).
- Day 2 (5 h): download/sort/compress photos, Projects index + 4 detail pages, Services, About, testimonials.
- Day 3 (3 h): SEO pass, schema validation, llms.txt, OG image, mobile QA, Lighthouse, claims audit, send preview to Tyler + David.
- Day 4 (2 h + DNS wait): revisions, DNS snapshot, cutover, smoke, GBP + Search Console.

## 12. Out of scope v1
Blog, city landing pages, self-serve CMS, logo redesign, Hadley gallery, photo shoot, financing, Spanish, ongoing GBP management.

## 13. Open decisions — see chat questions
