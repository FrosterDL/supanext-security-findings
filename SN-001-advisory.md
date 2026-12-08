# Advisory — SN-001 
# Co-authors: RafuCyberSec (Muhammad Rafay Ali) and NoirOmen (Muhammad Ayaan Azeem)

**Title:** SupaNext CMS (drylikov/CMS): unauthenticated full database read/write via public Supabase anon key — no Row Level Security shipped or enforced

**Affected product:** SupaNext CMS (GitHub: drylikov/CMS)
**Affected versions:** main @ 74170af31eee24700232de9bc67ca5b6a398abb5 (no tagged releases; all deployments built from this repository)
**Severity:** High (provisional)
**CWE:** CWE-862, CWE-863, CWE-200

**Description:**
All database access in SupaNext CMS is performed with the Supabase anon key
(NEXT_PUBLIC_SUPABASE_ANON_KEY), which is public by design and shipped to every
visitor. Isolation between users is implemented only as application-level
.eq("user_id", ...) filters in Next.js server actions. The project ships no SQL
migrations and no Row Level Security policies, and its setup instructions never
enable RLS. An unauthenticated attacker can extract the anon key and project URL
from any deployment and query the Supabase REST API directly, bypassing Clerk
authentication and all application filters.

**Proof of concept (executed against a local deployment of the real code and a
Postgres + PostgREST stack matching Supabase's architecture):**
Using only the anon key and no account, the tester: read all blog rows including
another user's unpublished draft; read another user's private documents; read
the user table including email addresses; updated another user's post and
published their draft with attacker content; inserted a post impersonating
another user's user_id; deleted another user's document; and changed another
user's email. All changes were verified persisted by an independent database
read. An executable harness (harness_anon_access.mjs, 6/6 checks) accompanies
this report.

**Vendor communication:** The repository has no SECURITY.md, no security
policy, and no private vulnerability reporting channel. This disclosure is
the first contact.

**Remediation:** Enable RLS with per-user policies on all tables; perform
server-side data access with the service-role key only after server-side
authentication checks; never rely on the anon key plus client-side filters for
isolation.
