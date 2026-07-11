# Security: audit as if already deployed with real users and an active attacker

The mindset that finds real bugs: assume the app is live, holds real user data, and someone
is actively trying to read data that isn't theirs, act as another user, or break in. Every
check below answers a concrete attacker question, not a checklist item.

Scope the runbook to what the app actually has — skip sections for absent surfaces, but say
in the report that you skipped them and why.

## 1. AuthN & AuthZ — "can I act as someone I'm not?"

- Every non-public endpoint checks authentication server-side. A hidden UI button is not
  access control; the endpoint behind it must enforce.
- **Authorization is per-object, not just per-route.** The classic breach (IDOR): does
  `GET /api/orders/123` verify order 123 belongs to the caller, or just that the caller is
  logged in? Test by fetching another user's resource id. This is the #1 real-world leak.
- Session tokens: httpOnly + Secure + SameSite cookies, or short-lived JWTs with refresh.
  Logout and password-change invalidate sessions. No tokens in localStorage if XSS is
  reachable (it usually is).
- Password reset, email change, and role change re-verify identity; reset tokens are
  single-use and expire.
- No privilege escalation: a normal user can't set `role: admin` in a request body the
  server trusts.

## 2. Data leakage — "what comes back that shouldn't?"

- API responses return only fields the client needs. `SELECT *` serialized to JSON leaks
  password hashes, internal flags, other users' PII. Use explicit field selection / DTOs.
- Error responses don't leak stack traces, SQL, file paths, or dependency versions in prod.
- No secrets, internal URLs, or debug data in client bundles — grep the built frontend for
  `secret`, `api_key`, `password`, private hostnames.
- Logs don't record passwords, tokens, full card numbers, or PII in plaintext.
- **If the stack uses Postgres/Supabase/Firebase: row-level security must be ON and
  policied.** An anon/public key with permissive RLS is a full database export waiting to
  happen. Verify every table has RLS enabled and policies scoped to the owner.
- CORS is an allow-list of known origins, not `*` with credentials.

## 3. Injection & input — "what happens if input is hostile?"

- SQL/NoSQL: parameterized queries / ORM bindings only. Never string-concatenated queries.
- XSS: output is escaped by default; audit every `dangerouslySetInnerHTML` /
  `v-html` / `innerHTML` / template `| safe`. User content rendered as HTML must be
  sanitized (allow-list).
- Command/path: no user input reaches shell exec or file paths without validation; block
  `../` traversal.
- SSRF: if the server fetches user-supplied URLs, block internal ranges and metadata IPs
  (169.254.169.254).
- Uploads: validate type by content not extension, cap size, store outside webroot, never
  execute.
- Validate on the server against a schema (zod/pydantic/etc.). Client validation is UX, not
  security.

## 4. Transport, headers & config — "is the front door hardened?"

- HTTPS enforced (HSTS); no mixed content.
- Security headers present: `Content-Security-Policy` (real policy, not `unsafe-inline`
  everywhere), `X-Content-Type-Options: nosniff`, `X-Frame-Options`/frame-ancestors,
  `Referrer-Policy`.
- State-changing requests are CSRF-protected (token or SameSite cookies + origin check).
- Rate limiting on auth, password reset, and expensive/public endpoints — else credential
  stuffing and scraping are free.
- Security-relevant config (debug mode, verbose errors, default admin creds, open
  management ports) is off in production.

## 5. Secrets & dependencies — "what's already leaking?"

- No secrets committed: scan history and working tree for API keys, tokens, `.env` files,
  private keys, connection strings. Check `.gitignore` covers `.env*`.
- Secrets come from environment/secret manager, not source. Rotate anything ever committed.
- `npm audit` / `pip-audit` / equivalent: triage criticals/highs on exploitable paths.
- Third-party scripts loaded with SRI where possible; minimize what runs on sensitive pages.

## How to run it

1. **Map first.** List entry points (routes/endpoints), trust boundaries (where unauth
   becomes auth, user becomes admin), and every place user data enters or exits. The map
   tells you which sections above apply.
2. **Grep the cheap wins first** — hardcoded secrets, `dangerouslySetInnerHTML`,
   `SELECT *`, `cors: *`, `DEBUG = True`, raw query concatenation. Fast, high-signal.
3. **Trace the two highest-value flows** end to end: authentication, and one that reads
   user-specific data (test the IDOR case for real).
4. **For deep or repo-wide audits**, fan out per-category subagents (auth / data / injection
   / config) using the brief template in `routing.md`, then dedupe and rank findings.
5. **Verify each finding is real** before reporting — an adversarial reviewer that tries to
   *refute* the finding kills false positives. Report a proof-of-concept request or the
   exact code path, not a vague category.

## Reporting

Rank by real-world severity (exploitability × impact), each finding with: location
(`file:line` or endpoint), the concrete attack, and the specific fix. Separate "confirmed
exploitable" from "hardening recommendation." **Never report "the app is secure"** — report
"these checks passed, these did not, these were out of scope." Absence of found bugs is not
proof of security, and saying otherwise gives false confidence about real user data.
