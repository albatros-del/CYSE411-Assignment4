# Assignment 4 Writeup

## SQL Injection

The login and search features were vulnerable to SQL injection because user input was directly concatenated into SQL queries. An attacker could manipulate the query to bypass authentication or retrieve data from the database.

I fixed the vulnerability by replacing string concatenation with parameterized queries using prepared statements. This ensures user input is treated as data instead of executable SQL.

## Stored XSS

The comment functionality was vulnerable to stored cross-site scripting because comments were rendered without escaping. An attacker could submit JavaScript that would run in another user's browser.

I fixed the issue by escaping comment output with the existing `esc()` helper. I also added a Content-Security-Policy (CSP) header and marked the session cookie as `HttpOnly` to provide additional protection.

## CSRF

The wallet transfer feature was vulnerable to CSRF because requests were authenticated only by the session cookie. A malicious website could submit a transfer request on behalf of a logged-in user.

I fixed the vulnerability by implementing a CSRF token that is generated per session, included in the transfer form, and validated on the server. I also set the session cookie to `SameSite=Strict`.