# Advisory — SN-002

**Title:** SupaNext CMS (drylikov/CMS): authenticated user can delete any other user's document — deleteDocument server action omits ownership check

**Affected product:** SupaNext CMS (GitHub: drylikov/CMS)
**Affected versions:** main @ 74170af31eee24700232de9bc67ca5b6a398abb5 (no tagged releases)
**Severity:** Moderate (provisional)
**CWE:** CWE-862, CWE-639

**Description:**
In utils/actions/articles/delete-document.ts, the deleteDocument server action
checks only that a Clerk user is signed in, then deletes from the documents
table filtered solely by document_id. All sibling actions (getDocumentById,
storeDocument, deleteBlog, updateArticle) additionally filter by the caller's
user_id; deleteDocument does not. Any self-registered authenticated user who
knows another user's document_id (a UUID, present in document URLs) can
permanently delete that user's document.

**Proof of concept (executed):**
A harness (harness_idor.mjs) runs the verbatim Supabase queries from the source
files using the project's own @supabase/supabase-js version against a live
Postgres + PostgREST deployment seeded with victim and attacker accounts.
Controls: the attacker's getDocumentById and storeDocument queries against the
victim's document affect 0 rows. Attack: the deleteDocument query deletes the
victim's document (row returned by the delete), and an independent re-read
confirms it is gone. 4/4 checks passed.

**Vendor communication:** The repository has no SECURITY.md, no security
policy, and no private vulnerability reporting channel. This disclosure is
the first contact.

**Remediation:** Add .eq("user_id", userId) to the delete query, consistent with
the sibling actions.
