# SQL injection: logging in as admin

**Date:** 2026-12-25 | **Target:** OWASP Juice Shop (my own lab) | **Severity:** Critical

**Attack:** On the login page, I entered `' OR 1=1--` as the email and any
text as the password. I was logged in as `admin@juice-sh.op`, the
administrator account.

![Logged in as admin](../evidence/01-admin-login.png)

**Why it worked:** The app puts user input directly into the SQL query.
`OR 1=1` matches every user, and `--` removes the password check, so the app
logs in the first user, which is the admin.

**Impact:** An attacker could take over the admin account without a password,
view registered users' email addresses, and delete customer feedback.

**Fix:** Use parameterized queries, so input is never run as SQL:

```js
db.query('SELECT * FROM Users WHERE email = ? AND password = ?', [email, passwordHash])
```

**Learned:** A login form is only as safe as the query behind it. A strong
admin password makes no difference if user input can change the SQL.
