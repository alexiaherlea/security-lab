# Cross-site scripting (XSS): search field

**Date:** 2026-12-25 | **Target:** OWASP Juice Shop (my own lab) | **Severity:** High

**Attack:** Entered `<iframe src="javascript:alert('xss')">` into the search box.
The page executed it instead of displaying it as text, and a popup appeared.

![XSS popup from search](../evidence/02-xss-search.png)

**Why it worked:** The search term is inserted straight into the page's HTML
without escaping. The browser cannot tell the injected `<iframe>` apart from the
site's own markup, so it runs it as code rather than showing it as text.

**Impact:** An attacker could craft a link or stored value that runs code in a
victim's browser, stealing their session token or performing actions as them.
The victim only has to view the page.

**Fix:** Escape user input before inserting it into HTML, so `<` and `>` become
`&lt;` and `&gt;` and are displayed as text, never executed. Modern frameworks
(React, Angular) escape output by default; the vulnerability is reintroduced
when that protection is bypassed.

**Learned:** XSS targets other users' browsers, not the server. Any value that
ends up on a page — search terms, usernames, reviews — is a potential injection
point if it isn't escaped on output.