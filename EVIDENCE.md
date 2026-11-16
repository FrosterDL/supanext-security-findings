# SupaNext CMS — live reproduction evidence
Date: 2026-11-17 (Asia/Riyadh) · Tester: automated hunt, local VM only · Nothing filed externally.

## Target identification
- "SupaNext CMS" = **drylikov/CMS** — README title "SupaNext: Opensource Blog CMS",
  "A blog cms built using Nextjs, Supabase & TipTap." https://github.com/drylikov/CMS
- A different commercial product also named "SupaNext" (supanext.com, paid Next.js/
  Supabase SaaS boilerplate by CodeSwish) is NOT a CMS repo and has no public source;
  it was excluded. The CMS in the hunt list matches drylikov/CMS.
- Version: no tags, no releases, 5 commits total. HEAD `74170af31eee24700232de9bc67ca5b6a398abb5` (2024-09-07).
- Stack per repo: Next.js 14.1.4, Clerk auth (@clerk/nextjs 5), Supabase
  (@supabase/supabase-js 2.42, @supabase/ssr), UploadThing, Prisma schema (Postgres).

## Duplicate baseline (checked first)
- NVD API keyword "SupaNext": **0 results**.
- GitHub Advisory DB / repo security advisories for drylikov/CMS: **none** (API list empty).
- Web search for SupaNext CMS CVEs returns unrelated products (SourceCodester SUP,
  n8n's Supabase node) — no prior CVE/GHSA/VulDB entry for this project.
- Repo security posture: **no SECURITY.md** ("No security policy detected" on
  github.com/drylikov/CMS/security). Private vulnerability reporting could not be
  confirmed enabled (no policy; advisory list empty) — treat as **no private GHSA
  route verified**; per submission routing the fallback is VulDB. Parent to confirm
  in a logged-in browser before filing.

## Deployment (what was built locally)
No Docker. Native reconstruction of the app's exact architecture:
- PostgreSQL 16 (system service) with Supabase-style roles (anon / authenticated /
  service_role / authenticator) and self-signed Supabase-format JWTs (anon + service keys).
- **PostgREST 12.2.3** binary on :3001 (the REST engine Supabase exposes) +
  a 20-line local proxy on :3002 mapping `/rest/v1/*` → PostgREST (the routing
  Supabase's gateway performs), used as `NEXT_PUBLIC_SUPABASE_URL`.
- Tables created from `prisma/schema.prisma` **plus** the `blog.published` /
  `blog.shareable` columns the code queries but the shipped schema omits, and
  FK relations blog→author/category that the code's embedded selects require
  (the shipped schema cannot serve the app's own queries as-is — noted as a
  repo defect, not a finding). **RLS was left disabled and no policies created,
  exactly as the repo ships (zero migrations/RLS SQL in the project).**
- The real Next.js app from `src/` ran on :3100 (`next dev`, deps installed with
  `npm install --legacy-peer-deps`) with format-valid **dummy** Clerk keys and
  dummy UploadThing secret. Clerk/UploadThing are external SaaS; no real or
  personal accounts were created or used. Consequences: pages render and all
  Supabase data flows work; Clerk backend API calls (the `/api/blog/*` routes)
  and UploadThing uploads cannot complete locally (documented per test below).
- Seeded two users: `user_victim`, `user_attacker` (Clerk-ID-style strings, as the
  app stores them), with blog posts (published + unpublished draft), private
  documents, authors, categories.
- Payload sources: PayloadsAllTheThings (cloned to
  ~/workspace/multi-cms-hunt/PayloadsAllTheThings) + targeted payloads in
  ~/workspace/supanext-cve-hunt/payloads/.

## SN-001 — anon-key full CRUD (CONFIRMED, harness 6/6)
Direct curl with only the public anon key (no account):
- T1 read all blog rows incl. victim's unpublished draft — HTTP 200, draft body returned.
- T2 read all documents incl. "VICTIM SECRET DRAFT" — returned.
- T3 read `user` table incl. emails — returned.
- T4 PATCH victim draft → `published=true, shareable=true`, title/content replaced — returned updated row.
- T5 POST blog with `user_id=user_victim` (impersonation) — created (id 4).
- T6 DELETE victim's document by document_id — deleted row returned.
- T7 PATCH victim's `user` row email → `pwned@example.com` — applied.
- Independent `psql` re-read confirmed every change persisted.
- `harness_anon_access.mjs` re-executes the attack set: **6/6 PASS**.
- Control note: PostgREST also answers with no JWT (anon role is the default role);
  the anon key is public (`NEXT_PUBLIC_`), so "no key" vs "anon key" is not a
  meaningful boundary for this app. The meaningful control is the app's intended
  filtered view (own + published only), which the attack bypasses entirely.
- SQLi probes: classic `' OR '1'='1` string returned [] (PostgREST parameterises —
  no SQLi claimed). PostgREST `or=(published.eq.true,published.eq.false)` returns
  all rows, but that is documented filter syntax compounding SN-001, not a separate finding.

## SN-002 — deleteDocument IDOR (CONFIRMED, harness 4/4)
`harness_idor.mjs` (repo's @supabase/supabase-js 2.42.0, anon key, verbatim queries
from source): control getDocumentById as attacker → 0 rows; control storeDocument
as attacker → 0 rows; attack deleteDocument query (document_id only) → victim's
document deleted; persisted on re-read. **4/4 PASS.**

## SN-003 — stored XSS in blog_html (CONFIRMED, harness 5/5)
Payload planted in a published+shareable blog row (planted unauthenticated via
SN-001; an author can plant the same via storeArticles). Real app,
`GET /article/public/<id>` unauthenticated → HTTP 200:
- `<a href="javascript:alert(11)">` verbatim in served HTML.
- `<iframe srcdoc="<script>alert(12)</script>">` delivered (rendered as
  `srcDoc="&lt;script&gt;…"`; browsers entity-decode srcdoc before loading → script executes).
- `onerror`/`onload`/`ontoggle`/`onbegin` payloads: stripped from static SSR HTML
  by React, but present verbatim in the embedded RSC/Flight element tree
  (`{"src":"x","onerror":"globalThis.__xss=1;alert(document.domain)"}`).
- Benign control article: no payload. `harness_xss.mjs`: **5/5 PASS** (includes cleanup).

## Checked, no finding (controls / parked)
- **Clerk webhook** `POST /api/auth/webhook`: svix signature verification is
  implemented in code (wh.verify before any processing). Local run with dummy
  secret and no svix headers returned HTTP 500 instead of the coded 400 (dummy
  env artefact); no bypass demonstrated → not a finding.
- **`/api/blog/*` routes**: require a valid Clerk user ID in `X-Auth-Key`
  (verified against Clerk's backend API server-side); with an invalid key the
  handler errors → 404 by design. Not executable end-to-end locally (Clerk is an
  external SaaS; the call hangs against the dummy tenant) → code-verified control, not a finding.
- **`/cms/*` middleware**: clerkMiddleware protects /cms(.*) in code. Local
  unauthenticated GET /cms returned 404 under dummy Clerk keys (tenant artefact);
  not claimed either way.
- **UploadThing `imageUploader`** (`app/api/uploadthing/core.ts`): **no
  `.middleware()` auth at all** and no file-type restriction beyond image/4MB —
  code-observed unauthenticated-upload lead (incl. SVG). A completed upload could
  not be executed locally (UploadThing is an external SaaS; initiation request
  with dummy secret timed out, HTTP 000) → **PARKED, not confirmed, not filed.**
  Re-test requires a real UploadThing account (do not use personal accounts without instruction).
- **Clerk sign-up openness**: any self-registered Clerk user reaches /cms (no
  role system exists in the app — single-role design). By-design for this
  single-author CMS; only relevant as the (low) bar for SN-002's "authenticated" prerequisite.
- **Prisma schema drift** (missing published/shareable, unusable relations):
  correctness defect, not a security finding.

## Environment leftovers
Local services (Postgres db `supanext`, PostgREST :3001, proxy :3002, Next :3100)
were run only inside this VM for the tests above. `src/.env.local` contains only
dummy/local values. No external submission, no public repo, no vendor contact made.

## Final verification run (2026-11-17)
All three harnesses re-executed end-to-end after making SN-001 self-seeding:
SN-001 6/6 (twice consecutively), SN-002 4/4, SN-003 5/5. Local test services
were stopped afterwards. (An intermediate re-run scored lower only because the
first, non-self-seeding harness version had consumed its own fixtures and the
:3002 proxy was down; both causes were diagnosed and fixed — no product
behaviour changed.)
