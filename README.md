# SupaNext CMS — security findings

Findings in **SupaNext CMS** (GitHub: [drylikov/CMS](https://github.com/drylikov/CMS),
"SupaNext: Opensource Blog CMS", Next.js 14.1.4 + Supabase), at commit
`74170af31eee24700232de9bc67ca5b6a398abb5` (no tagged releases).

Each finding was reproduced against a local deployment of the real code
(PostgreSQL + PostgREST matching Supabase's architecture, plus the real
Next.js application). Full methodology, controls and results:
[EVIDENCE.md](EVIDENCE.md).

Finder: FrosterDL

## Findings

1. **SN-001 — Unauthenticated full database read/write via the public
   Supabase anon key; no Row Level Security shipped or enforced** (High)
   [SN-001-advisory.md](SN-001-advisory.md) ·
   harness: [harness_anon_access.mjs](harness_anon_access.mjs) (6/6)

2. **SN-002 — Authenticated user can delete any other user's document;
   `deleteDocument` omits the ownership check** (Moderate)
   [SN-002-advisory.md](SN-002-advisory.md) ·
   harness: [harness_idor.mjs](harness_idor.mjs) (4/4)

3. **SN-003 — Stored cross-site scripting via unsanitised `blog_html`
   rendered on the public article page** (Moderate)
   [SN-003-advisory.md](SN-003-advisory.md) ·
   harness: [harness_xss.mjs](harness_xss.mjs) (5/5)

The upstream repository publishes no security policy and offers no private
vulnerability reporting channel; these findings are disclosed here and
submitted to VulDB with CVE requests.
