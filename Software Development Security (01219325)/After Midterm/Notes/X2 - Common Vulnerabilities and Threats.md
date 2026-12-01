> [!abstract] Why this note exists
> Prof announcement: review common **vulnerabilities and threats** — e.g. injection, XSS, CSRF, SSRF, MITM, rainbow-table attacks, spoofing — so later controls make sense.
>
> **“Such as” ⇒ this list is not closed.** Below expands to other high-frequency web/API threats you will meet in L8–14, Labs, and OWASP-style exams.
>
> Style matches [[X1 - Complete Lecture Summary (Restructured)]]. Each item answers: **what it is → how it works (intuition) → what later lecture mitigates it**.

🔑 **Meta-rule:** a **threat** is what can go wrong; a **vulnerability** is a weakness that enables it; a **control** reduces likelihood or impact. Naming the attack is useless unless you can point to the **layer** that stops it ([[X1 - Complete Lecture Summary (Restructured)#0. The One Diagram|X1 §0]]).

---

## 📑 Index

- **[[#0. Threat vs vulnerability vs attack|§0 — Vocabulary]]**
- **[[#1. Injection family|§1 — Injection family]]**
- **[[#2. Browser & session attacks|§2 — Browser & session]]** (XSS, CSRF, clickjacking, open redirect)
- **[[#3. Server-side request & parsing abuse|§3 — SSRF, XXE, path traversal]]**
- **[[#4. Channel & identity deception|§4 — MITM, spoofing, replay]]**
- **[[#5. Password & credential attacks|§5 — Rainbow tables, brute force, stuffing]]**
- **[[#6. Access-control & API logic flaws|§6 — BAC, IDOR, mass assignment]]**
- **[[#7. Config, supply chain, data at rest|§7 — Misconfig, CVE components, exposure]]**
- **[[#8. Map — threat → later course control|§8 — Mitigation map]]**
- **[[#9. Exam kit|§9 — Exam kit]]**

---

## 0. Threat vs vulnerability vs attack
![[threat_vuln_attack_control_chain.svg|700]]

| Term                 | Meaning                                   | Example                                   |
| -------------------- | ----------------------------------------- | ----------------------------------------- |
| **Threat**           | Something bad that can happen to an asset | Attacker reads other users’ orders        |
| **Vulnerability**    | Weakness that makes the threat feasible   | Missing AuthZ check on `GET /orders/{id}` |
| **Attack / exploit** | Concrete way to use the weakness          | Guess IDs `1…999` (IDOR)                  |
| **Control**          | Design/code/ops measure that reduces risk | Ownership check + tests (L10)             |
>**IDOR = Insecure Direct Object Reference**
>You change an object id in the request (`/orders/42` → `/orders/43`) and the app returns/updates someone else’s data because it never checks ownership / AuthZ.

> [!tip] STRIDE reminder (midterm)
> Useful **prompts**, not a closed catalog. Many items below span more than one letter.
>
> - **S**poofing — pretend to be someone/something else (fake identity, IP, email, or site)
> - **T**ampering — unauthorized change of data or code (edit request, cookie, file, or message in transit)
> - **R**epudiation — deny having done an action (“I never placed that order” with weak logs/proof)
> - **I**nfo disclosure — read data you shouldn’t (PII, tokens, errors, internals)
> - **D**oS — deny service / exhaust resources (flood, crash, lock out legitimate use)
> - **E**levation of privilege — gain more rights than allowed (user → admin, or cross tenant)

---

## 1. Injection family

Prof named **injection**. Expand: anything where **untrusted data is interpreted as code/commands**.

### 1.1 SQL / NoSQL / ORM injection

- **What:** attacker-controlled input alters a query’s structure.
- **How:** string concat / unsafe dynamic queries (`"… WHERE id=" + id`).
- **Later controls:** parameterized queries / bind variables · input validation (L10) · least-privilege DB user · WAF as backstop · SAST/DAST (L13).

>**WAF = Web Application Firewall** — a filter in front of the app that inspects HTTP traffic and can block common attack patterns (SQLi, XSS payloads, etc.).

> [!warning] Validation alone ≠ enough
> Length/type checks help, but **safe API + bind** is the real fix. Concat after “validation” still injects.

### 1.2 OS command injection

- **What:** input reaches a shell (`Runtime.exec`, `ProcessBuilder` with user strings).
- **How:** `; rm -rf`, `|`, backticks.
- **Controls:** avoid shell; fixed argv arrays; allow-list; never pass raw user strings to a shell.

### 1.3 LDAP / XPath / template / expression injection

- Same pattern: query/template language + untrusted string.
- **Controls:** safe APIs, escaping for that language, sandbox templates, no `eval` of user data.

### 1.4 Host-header / log / CRLF injection (bonus)

- Crafted headers or newlines change routing, cache keys, or log integrity.
- **Controls:** validate Host allow-list; encode logs; reject CR/LF in sensitive fields.

![[injection_data_vs_code_boundary.svg|700]]

---

## 2. Browser & session attacks

### 2.1 XSS — Cross-Site Scripting

Prof named **XSS**. Same idea for all three: **attacker script runs in your site’s origin**. They differ by **where the evil input waits** and **who turns it into HTML/JS**.

| Type                                  | One-sentence story                                                                           | Where the payload lives                                           | Who builds the dangerous page?                                   | Simple example                                                     |
| ------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Reflected**                         | Victim opens a **malicious link**; the server **echoes** the payload once in the response    | Only in **that request** (URL/query/header) — **not** saved in DB | **Server** HTML response                                         | Search `?q=<script>…</script>` and the results page prints `q` raw |
| **Stored** (persistent)               | Attacker **saves** the payload; **later visitors** get hit automatically                     | In **DB / file / cache** (comment, bio, message)                  | **Server** HTML when it renders that stored content              | Evil comment `<script>…</script>` shown to every reader            |
| **DOM-based** (Document Object Model) | Page’s **own JavaScript** takes data from the URL/page and writes it unsafely in the browser | Often in URL/hash/fragment; never needs a bad server echo         | **Browser JS** (`innerHTML`, `document.write`, bad jQuery, etc.) | Front-end reads `location.hash` and does `el.innerHTML = hash`     |

🔑 **How to tell them apart on an exam**

1. **Saved in the app for others?** → **Stored**  
2. **Only when you open a crafted link / request, server reflects it?** → **Reflected**  
3. **Server HTML looks fine, but client JS assigns untrusted data into the DOM?** → **DOM-based**

- **Impact:** steal cookies (if not HttpOnly), tokens in JS storage, keylog, deface, act as the user in-page.
- **Later controls:** output encoding / contextual escaping · CSP (L12.3) · HttpOnly cookies (L12.2) · never put JWTs in `localStorage` (Lab 8) · sanitize rich HTML carefully · nosniff.

>**CSP = Content Security Policy**
>HTTP response header that allow-lists where the page may load scripts, styles, images, etc. Browser blocks the rest — a backstop against XSS (with server-side encoding still required).

>**`HttpOnly`** 
>cookie flag that means JavaScript cannot read that cookie (`document.cookie` won’t see it).

> [!danger] HttpOnly stops **theft of the cookie value via JS**
> It does **not** stop the browser from **sending** the cookie. XSS can still act as the user in-page.

### 2.2 CSRF — Cross-Site Request Forgery

Prof named **CSRF**.

- **What:** victim’s browser auto-attaches cookies to a forged request from another site.
- **Needs:** cookie-based session + state-changing request + predictable endpoint.
- **Later controls:** CSRF tokens (synchronizer / double-submit) · `SameSite=Lax/Strict` (L12.2) · prefer non-cookie bearer for pure APIs (but then XSS matters more) · re-auth for sensitive actions · `Origin`/`Referer` checks as defense-in-depth.
![[csrf_vs_xss_contrast.svg|700]]
### 2.3 Clickjacking (UI redress)

- Transparent iframe overlays a real button; user thinks they click something else.
- **Controls:** `frame-ancestors` in CSP · `X-Frame-Options` (legacy) · UX confirmations for sensitive actions.

> [!tip] `frame-ancestors` — what value?
> CSP directive: **who may embed this page** in a `<frame>` / `<iframe>` / `<object>`.
>
> - **`'none'`** — nobody may embed (usual anti-clickjacking default)  
>   `Content-Security-Policy: frame-ancestors 'none'`
> - **`'self'`** — only same origin may embed  
>   `Content-Security-Policy: frame-ancestors 'self'`
> - **Specific origins** — only listed sites  
>   `Content-Security-Policy: frame-ancestors https://trusted.example.com`
>
> Prefer CSP `frame-ancestors` over legacy `X-Frame-Options` (`DENY` ≈ `'none'`, `SAMEORIGIN` ≈ `'self'`). — _L12.3_

### 2.4 Open redirect

- App redirects to attacker-controlled URL after login (`?next=https://evil`).
- **Controls:** allow-list relative paths / known hosts; never bounce raw user URLs.

### 2.5 Session fixation / session hijack

- Fixation: force victim to use attacker-known session id.
- Hijack: steal id (XSS, network, logs).
- **Controls:** rotate session id on login · Secure/HttpOnly/SameSite · short idle timeout · TLS (L14.2).

---

## 3. Server-side request & parsing abuse

### 3.1 SSRF — Server-Side Request Forgery

Prof named **SSRF**.

- **What:** attacker makes **your server** fetch a URL they choose.
- **Why bad:** reach internal metadata (`169.254.169.254`), intranet admin panels, cloud IMDS, port-scan from inside.
- **Controls:** allow-list schemes/hosts; block link-local/private ranges; no raw user URLs to HTTP clients; network egress controls; don’t reflect response bodies blindly.
![[ssrf_trust_boundary.svg|700]]
### 3.2 XXE — XML External Entity

- Malicious XML makes parser load external entities / files / SSRF-like fetches.
- **Controls:** disable external entities/DTDs; prefer JSON; hardened XML parser config.

### 3.3 Path traversal / LFI

- `../../etc/passwd` escapes intended directory.
- **Controls:** resolve canonical path + allow-list root; never concat user paths; object storage keys instead of filesystem when possible.

### 3.4 Insecure deserialization

- Attacker-controlled serialized object triggers code on deserialize.
- **Controls:** don’t deserialize untrusted data; integrity (MAC/sign); safe formats (JSON with schema); keep libs patched (L13 SCA).

---

## 4. Channel & identity deception

### 4.1 MITM — Man-in-the-Middle

Prof named **MITM**.

- **What:** attacker sits on the channel, reads/modifies traffic.
- **How:** rogue Wi-Fi, compromised proxy, ARP spoofing on LAN, stripped TLS.
- **Later controls:** TLS 1.2+/1.3 · certificate validation · HSTS (L12.3) · AEAD (L14.2) · pin where appropriate · never ship apps that ignore cert errors.

> [!warning] TLS ≠ application security
> MITM protection does **not** stop XSS, CSRF, IDOR, or bad AuthZ. Different layer ([[X1 - Complete Lecture Summary (Restructured)#0. The One Diagram|X1]]).

![[mitm_with_and_without_tls.svg|700]]

### 4.2 Spoofing

Prof named **spoofing**. Broad family (STRIDE **S**):

| Flavor | Fake what? | Typical mitigation |
| --- | --- | --- |
| **IP spoofing** | Source address | Network filters, not a web-app AuthN substitute |
| **Email spoofing** | From: header | SPF/DKIM/DMARC |
| **DNS spoofing / cache poison** | Name→IP mapping | DNSSEC, DoH/DoT where apt, short TTLs ops |
| **ARP spoofing** | LAN MAC↔IP | Managed switches, 802.1X |
| **UI / site spoofing (phishing)** | Lookalike site | User education + brand protections; TLS alone ≠ anti-phish |
| **Auth spoofing** | Fake identity / token | Strong AuthN, signed JWTs, OIDC `aud`/`iss` checks (L9, L14.1) |

🔑 **Spoofing is not one bug.** Ask: *which identity signal was trusted without verification?*

### 4.3 Replay attacks

- Capture a valid request/token and resend it.
- **Controls:** nonces · short-lived tokens · TLS · idempotency keys for payments · `jti` / one-time codes.

### 4.4 Downgrade / stripping attacks

- Force HTTP or weak ciphers.
- **Controls:** HSTS · TLS config hardening · disable legacy protocols.

---

## 5. Password & credential attacks

### 5.1 Rainbow-table attacks

Prof named **rainbow-table attacks**.

- **What:** precomputed hash→password lookups for **unsalted** (or weakly salted) fast hashes.
- **Why salt wins:** each password gets a unique salt ⇒ precomputation doesn’t transfer across users.
- **Later controls:** **per-password salt** + **slow** KDF (Argon2id / bcrypt / scrypt) (L9.1) · never MD5/SHA-1 “password storage” · unique salts stored with the hash.
![[rainbow_table_vs_salted_hash.svg|700]]
### 5.2 Online brute force / password spraying

- Spraying: few common passwords across many accounts (avoids per-account lockout).
- **Controls:** rate limits · lockout/backoff · MFA · breached-password checks · monitoring (L10/L13 ops).

### 5.3 Credential stuffing

- Reuse leaked username/password pairs from other breaches.
- **Controls:** MFA · detect anomalous login · force reset on known dumps · encourage password managers.

### 5.4 Offline DB dump cracking

- Attacker steals hash table; cracks offline.
- **Controls:** strong KDF + salt (L9.1) · column encryption for sensitive fields (L11) · least privilege backups.

---

## 6. Access-control & API logic flaws

Prof didn’t name these, but course L10 lives here.

### 6.1 Broken Access Control / IDOR

- Change `userId` / `orderId` and read/write others’ data.
- **Controls:** AuthZ on every object · server-side ownership checks · deny by default (L10).

### 6.2 Privilege escalation / mass assignment

- Client sends `role=admin` or extra fields bound into entities.
- **Controls:** DTOs · allow-list fields · never trust client for AuthZ attributes (L9.1 DTO, L10).

### 6.3 JWT / token misuse (course-flavored)

- `alg=none`, weak secret, accepting access token as ID token, skipping `aud`/`iss`.
- **Controls:** verify signature with real keys · correct token type (L14.1) · short TTL · store secrets in env (L9.1).

### 6.4 CORS misconfiguration (not AuthZ!)

- `Access-Control-Allow-Origin: *` with credentials, or reflect any Origin.
- **Controls:** strict origin allow-list (L12.1); remember CORS ≠ AuthZ.

---

## 7. Config, supply chain, data at rest

### 7.1 Security misconfiguration

- Default creds, open admin, directory listing, verbose errors, debug on prod.
- **Controls:** hardened baselines · least privilege · safe error messages (L10) · headers (L12.3).

### 7.2 Vulnerable & outdated components

- Log4Shell-class issues via dependencies.
- **Controls:** SCA · SBOM · patch cadence (L13).

>**SBOM = Software Bill of Materials**
>A list of what’s in your app — dependencies, versions, licenses — so you can track CVEs and patch (pairs with **SCA** in L13).

### 7.3 Sensitive data exposure

- Secrets in repos, PII in logs, plaintext columns, backup leaks.
- **Controls:** env secrets (L9.1) · TDE vs column encryption (L11) · redacted logs · TLS in transit (L14.2).

### 7.4 Insufficient logging & monitoring

- Can’t detect stuffing, IDOR sweeps, admin abuse.
- **Controls:** structured security logs · alerts · retain enough for forensics (Lab 5 themes).

### 7.5 DoS / resource exhaustion (bonus)

- Flood, expensive queries, zip bombs, regex DoS.
- **Controls:** rate limits · timeouts · pagination (Lab 6) · quotas · WAF/CDN.

---

## 8. Map — threat → later course control

| Threat / vuln (examples) | Primary later control(s) | Lecture / lab |
| --- | --- | --- |
| SQL / command injection | Bind parameters, avoid shell, validation | L10, L13 |
| XSS | Encoding, CSP, HttpOnly, no token in JS storage | L12.2, L12.3, Lab 8 |
| CSRF | CSRF token, SameSite, careful cookie auth | L12.2, Lab 8/9 |
| SSRF | URL allow-list, block private ranges | design + L10 validation |
| XXE | Disable external entities | parser config |
| Path traversal | Canonicalize + root jail | L10 |
| MITM | TLS, cert validation, HSTS, AEAD | L14.2, L12.3 |
| Spoofing (identity) | AuthN, signed tokens, OIDC checks | L9, L14.1 |
| Replay | Short TTL, nonce, TLS | L9, L14.1, L14.2 |
| Rainbow tables | Salt + slow hash (Argon2id) | L9.1 |
| Stuffing / spraying | MFA, rate limit, monitoring | L9–10 |
| IDOR / BAC | Object-level AuthZ | L10 |
| Mass assignment | DTO allow-list | L9.1, L10 |
| Misconfig / bad headers | Hardening + security headers | L12.3 |
| Known CVEs in libs | SCA / SBOM / patch | L13 |
| Data at rest leak | TDE / column encrypt | L11 |
| Clickjacking | CSP `frame-ancestors` | L12.3 |
| Open redirect | Allow-list redirect targets | L10 / app design |
![[threats_on_request_layers.svg|700]]

---

## 9. Exam kit

### 9.1 High-yield confusions

| Don’t confuse | Because |
| --- | --- |
| XSS vs CSRF | XSS runs **in** origin; CSRF forges request **with** cookies from outside |
| SSRF vs XSS | SSRF abuses **server** HTTP client; XSS abuses **browser** |
| MITM vs XSS | Channel attacker vs script in page |
| Rainbow table vs online brute force | Offline precomputed hashes vs live login attempts |
| Spoofing vs MITM | Fake identity/source vs actively proxying the channel (can combine) |
| CORS vs CSRF token | CORS is browser read policy; CSRF needs anti-forge for cookie sessions |
| Hash password vs encrypt column | Hash is one-way AuthN verify; encrypt is reversible confidentiality (L9 vs L11) |
| HttpOnly vs SameSite | Theft-via-JS vs cross-site **send** |

### 9.2 One-line recalls

- **Injection** — untrusted data becomes **syntax**.
- **XSS** — attacker script in **victim’s origin**.
- **CSRF** — browser **auto-sends** cookies to a forged request.
- **SSRF** — **server** fetches attacker-chosen URL.
- **MITM** — attacker on the **wire**; TLS + real cert checks.
- **Rainbow table** — precomputed hashes; killed by **unique salt + slow KDF**.
- **Spoofing** — trust a **fake identity signal** without verification.
- **IDOR** — change an id, skip **ownership** check.
- **“Such as”** on the announcement — expect **more than the seven named**.

### 9.3 Short drill

1. Cookie session API has no CSRF token and `SameSite=None`. What attack returns, and what does XSS still uniquely enable?
2. App fetches `?url=` and returns the body. Name the threat and one private target cloud metadata IP.
3. Password column is unsalted SHA-256. Which attack becomes cheap after a DB leak?
4. TLS is perfect. Can IDOR still succeed? Why?
5. User has no beef—wait, wrong course. Here: list three injection kinds beyond SQL.

<details>
<summary>Answers</summary>

1. **CSRF** returns with cookie auth; **XSS** can still run in-origin (read non-HttpOnly storage, act in page, bypass some SameSite cases via same-site gadgets).
2. **SSRF**; e.g. `169.254.169.254` (cloud IMDS).
3. **Rainbow-table / offline cracking** (fast unsalted hash).
4. **Yes** — TLS ≠ AuthZ; IDOR is application logic.
5. e.g. OS command, LDAP, template/SSTI, NoSQL, XPath (any three).

</details>

---

## 📍 Diagram prompt checklist (generate later as SVG)

| Prompt id | Put under |
| --- | --- |
| `threat_vuln_attack_control_chain` | §0 |
| `injection_data_vs_code_boundary` | §1 |
| `csrf_vs_xss_contrast` | §2 |
| `ssrf_trust_boundary` | §3 |
| `mitm_with_and_without_tls` | §4 |
| `rainbow_table_vs_salted_hash` | §5 |
| `threats_on_request_layers` | §8 |

> [!todo] Assets folder
> When drawn, save under `After Midterm/Assets/X2/<prompt_id>.svg` and replace each `svg-prompt` fence with `![[X2/<file>.svg|…]]`.

---

## 🎯 Revision order

1. §0 vocabulary + §8 map (connect to X1 spine)
2. Prof’s seven: injection · XSS · CSRF · SSRF · MITM · rainbow · spoofing
3. Course-critical extras: IDOR · mass assignment · JWT mistakes · CORS misconfig · CVE deps · clickjacking
4. Drill §9 with X1 layers open beside you
