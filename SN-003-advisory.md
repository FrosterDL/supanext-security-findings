# Advisory — SN-003

**Title:** SupaNext CMS (drylikov/CMS): stored cross-site scripting via unsanitised blog_html rendered on the public article page

**Affected product:** SupaNext CMS (GitHub: drylikov/CMS)
**Affected versions:** main @ 74170af31eee24700232de9bc67ca5b6a398abb5 (no tagged releases)
**Severity:** Moderate (provisional)
**CWE:** CWE-79

**Description:**
Article body HTML (blog_html) is stored verbatim by the storeArticles and
updateArticle server actions with no sanitisation, and is rendered on the
unauthenticated public article page (/article/public/[id]) and the CMS preview
page using ReactHtmlParser with a transform that only adds CSS classes. An
author can store arbitrary HTML/JavaScript contexts in a published, shareable
article that execute in visitors' browsers. On deployments where the database
is reachable with the public anon key (see the missing-authorization issue in
this project), the same content can be planted without any account.

**Proof of concept (executed against a local deployment of the real code):**
A published, shareable article was created with blog_html containing
<a href="javascript:alert(11)"> and an iframe srcdoc script payload. Fetching
the public article page without authentication returned HTTP 200 with the
javascript: href rendered verbatim in the page HTML and the srcdoc script
payload delivered in the page; a benign control article contained neither.
An executable harness (harness_xss.mjs, 5/5 checks) accompanies this report.

**Vendor communication:** The repository has no SECURITY.md, no security
policy, and no private vulnerability reporting channel. This disclosure is
the first contact.

**Remediation:** Sanitise blog_html with an allow-list sanitiser before storage
and/or rendering; remove javascript:/data: URLs, srcdoc, form and event-handler
content.
