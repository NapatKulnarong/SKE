> [!important] Final exam scope (closed book)
> **In scope:** Lectures **9–14** (9.1, 9.2 concepts, 10, 11, 12.1–12.3, 13, 14.1, 14.2).  
> **Out of scope:** **Java Spring Boot** / L8 DI–Spring wiring / Spring annotation drills (`@Bean`, `@Component`, Boot starters, …).  
> Keep **security ideas** from L9 (password hashing, JWT, DTO, AuthN/AuthZ filter *concepts*) — skip framework setup code.  
> Threat vocabulary bonus: [[X2 - Common Vulnerabilities and Threats|X2]].

> [!abstract] How this is organized
> **Not by lecture.** Topics cross-cut: cookies ↔ CORS ↔ CSRF ↔ SameSite; TLS ↔ certificates ↔ OAuth JWTs; SAST/SCA/DAST ↔ every defense you claim. Each idea is stated **once, where the decision is made**, tagged with its source lectures.
> **Order follows a request's journey:** authenticate the API caller → authorize + validate → protect data at rest → secure the channel → delegated identity (OAuth/OIDC) → keep the session → control what other origins may read → harden the browser → prove it.
>
> **Exam coverage:** Lectures **9.1–14.2** (see callout above). §§1–3 and Spring-only wiring are kept below as **optional background** only.
>
> Style matches [[X1 - Midterm Complete Lecture Summary (Restructured)]]. Cross-links to midterm crypto/PKI (**X1 §17**) and verification (**X1 §18**) instead of re-teaching them.

🔑 **The meta-instruction:** every layer answers a **different question**, and **none replaces another**. When revising ask **"what would I DO?"** and **"why this one, not the other?"**

---

## 📑 Index — Units & Topics

> [!tip] How to use this index
> Click any unit or § link to jump. Fold for a one-screen map, or use Obsidian's **Outline pane** (⌘⇧O).
> **🔑** = highest-value idea, **⚠️** = classic confusion, images live under `After Midterm/Assets/<lec>/`

- **[[#0. The One Diagram|UNIT 0 — THE SPINE]]**
  - **[[#0. The One Diagram|§0 — One Diagram]]** — a request through the layers
  - 🔑 Three laws of this half
- **[[#UNIT I — HOW THE APP IS ASSEMBLED — _from L8_|UNIT I — ASSEMBLED (L8)]]** — ⛔ **not on final**
  - §1–§3 DI / Spring / onion — skip for exam
- **[[#UNIT II — AUTHENTICATE YOUR API — _from L9.1–9.2_|UNIT II — AUTHENTICATE YOUR API]]** — _L9.1–9.2_ ✅
  - **[[#4. Password storage — hash, salt, work factor — _L9.1_|§4 — Password storage]]** (hash, salt, work factor, Argon2id)
  - **[[#5. JWT, secrets, UUID, DTO — _L9.1_|§5 — JWT, env secrets, UUID, DTO]]**
  - **[[#6. Spring Security wiring — _L9.2_|§6 — Auth filter / JWT API concepts]]** (ideas ✅ · Spring Boot code ⛔)
- **[[#UNIT III — AUTHORIZE, VALIDATE, FAIL SAFE — _from L10_|UNIT III — AUTHORIZE, VALIDATE, FAIL SAFE]]** — _L10_
  - **[[#7. AuthN vs AuthZ & access-control models — _L10_|§7 — AuthN vs AuthZ & access-control models]]**
  - **[[#8. Validation, errors, status codes — _L10_|§8 — Validation, errors, HTTP status codes]]**
- **[[#UNIT IV — DATA AT REST — _from L11_|UNIT IV — DATA AT REST]]** — _L11_
  - **[[#9. Database encryption — TDE vs column — _L11_|§9 — TDE vs column encryption]]** (hash ≠ encrypt)
- **[[#UNIT V — SECURE THE CHANNEL — _from L14.2_|UNIT V — SECURE THE CHANNEL]]** — _L14.2_
  - **[[#10. Transit threats & what TLS is — _L14.2 §1–2_|§10 — Transit threats & what TLS is (and is not)]]**
  - **[[#11. Handshake vs record, asymmetric vs symmetric — _L14.2 §3–4_|§11 — Handshake vs record, asymmetric vs symmetric]]**
  - **[[#12. Cipher suite — four components — _L14.2 §5_|§12 — Cipher suite (four components)]]**
  - **[[#13. Integrity — bit-flipping, AE, AEAD — _L14.2 §6_|§13 — Integrity: bit-flipping, AE, AEAD, nonce]]**
  - **[[#14. PKI, certificates, revocation — _L14.2 §8–10_|§14 — PKI, certificates, revocation, browser checklist]]**
- **[[#UNIT VI — DELEGATED IDENTITY (OAuth / OIDC) — _from L14.1_|UNIT VI — DELEGATED IDENTITY]]** — _L14.1_
  - **[[#15. OAuth 2.0 — purpose & actors — _L14.1 §1–3_|§15 — OAuth 2.0 purpose & four actors]]**
  - **[[#16. Grant types — _L14.1 §4_|§16 — Grant types: Code, Implicit, Code+PKCE]]**
  - **[[#17. Tokens & scopes — _L14.1 §5_|§17 — Tokens & scopes]]**
  - **[[#18. OpenID Connect — _L14.1 §6–7_|§18 — OpenID Connect]]**
  - **[[#19. Access vs ID, mistakes, redirect attack, checklist — _L14.1 §8–9_|§19 — Access vs ID token, mistakes, redirect attack, checklist]]**
- **[[#UNIT VII — THE BROWSER BOUNDARY — _from L12.1–12.3_|UNIT VII — THE BROWSER BOUNDARY]]** — _L12.1–12.3_
  - **[[#20. Session cookies — _L12.2_|§20 — Cookies, flags, SameSite, prefixes, ASVS V3.3]]**
  - **[[#21. Same-Origin Policy & origin — _L12.1 §1–2_|§21 — Same-Origin Policy & origin]]**
  - **[[#22. CORS — _L12.1 §3–8_|§22 — CORS: headers, preflight, anti-patterns]]**
  - **[[#23. HTTP security headers — _L12.3_|§23 — Security headers: HSTS, Cache-Control, nosniff, CSP]]**
- **[[#UNIT VIII — HOW YOU PROVE IT — _from L13_|UNIT VIII — HOW YOU PROVE IT]]** — _L13_
  - **[[#24. Five questions + test data — _L13 §1–2_|§24 — Five questions + test data]]**
  - **[[#25. SAST — _L13 §3_|§25 — SAST]]**
  - **[[#26. SCA — _L13 §4_|§26 — SCA, SBOM, CVE, Log4Shell]]**
  - **[[#27. DAST, ZAP, IAST — _L13 §5–6_|§27 — DAST, ZAP, IAST]]**
  - **[[#28. Pen test & VA — _L13 §7–8_|§28 — Pen test, VA, and how they nest]]**
  - **[[#29. SDLC placement — _L13 §9–10_|§29 — SDLC placement (shift-left, DevSecOps)]]**
- **[[#UNIT IX — CHOOSING THE RIGHT TOOL|UNIT IX — CHOOSING THE RIGHT TOOL]]**
  - **[[#30. Selection Guide|§30 — Selection Guide]]**
- **[[#UNIT X — EXAM KIT|UNIT X — EXAM KIT]]**
  - **[[#31. High-Yield Confusions|§31 — High-Yield Confusions]]**
  - **[[#32. Numbers & Names|§32 — Numbers & Names]]**
  - **[[#33. Short-Answer Drill|§33 — Short-Answer Drill]]**
  - **[[#34. One-Line Recalls|§34 — One-Line Recalls]]**
  - **[[#📍 Reverse Index — lecture → section|📍 Reverse Index]]**, **[[#🎯 Revision Order|🎯 Revision Order]]**

---
## 0. The One Diagram

Everything after midterm is a **layer on a request**. If you can place a question on this chain, you can answer it.

![[web_security_layers_with_source.svg|680]]

🔑 **Three laws of this half**

1. **Each layer answers a different question — and none replaces another.** AuthN ≠ AuthZ, CORS ≠ AuthZ, Headers ≠ server checks, TLS ≠ XSS/API logic / at-rest encryption, OAuth ≠ first-party login by itself, TDE ≠ column encryption, a scanner finding ≠ a risk decision.
2. **Browser-enforced ≠ server-enforced.** Cookies, CORS, CSP, HSTS are policies the **server declares** and the **browser applies**. `curl`, scripts, and attackers ignore them — so always enforce on the server too.
3. **A finding is evidence, not proof.** SAST/DAST severity is input to triage (midterm **X1 §18**); only review and security tests can prove _your_ requirement.

Explicit "does not replace" lines from the decks:
- CORS never replaces server-side AuthZ; Headers do not replace server-side checks; CSP is a backstop, not a sanitizer; TLS ≠ AuthZ / XSS / bad API logic / at-rest protection; TDE ≠ hiding data from DBAs; UUID ≠ AuthZ; hash ≠ encrypt; PKCE alone still needs TLS; None of SAST/SCA/DAST/VA/pen replaces the others; You need **first-party AuthN (9.x)**, **AuthZ (10)**, **at-rest (11)**, **delegated identity (14.1)**, and **transport (14.2)** as separate answers.

---

# UNIT I — HOW THE APP IS ASSEMBLED — _from L8_

> [!warning] ⛔ Out of final exam scope
> Prof: **no Java Spring Boot** questions; content is **L9–14**. Skip §§1–3 when revising for the closed-book final. Kept here only as lab/background context.

_You cannot secure what you cannot wire. DI is how security-critical services become swappable and testable._

## 1. Dependency Injection & IoC — _L8.1_

**DI** = design principle for **loosely coupled** code: compose objects and their dependencies.

**The rule**
- A class does **not** `new` its dependencies.
- It receives them via **constructor** or **setter** ("injection").
- All object creation ends up in **one place**.

**IoC (Inversion of Control):** 
- Normally, the object creates its dependencies.
- With DI, **other code** creates and hands them in, so you can **substitute** one implementation for another.

![[8/dependency_injection_before_after.svg|624]]

### ATM running example

Chain: `AtmUI → ATM → Bank → DataSourceDB` and `Bank → Customer → BankAccount`.

![[8/atm_uml_class_diagram.png|862]]

| Without DI | With DI |
| --- | --- |
| `new` scattered; hard-wired concrete types | Creation in `Main` (bottom-up) |
| Can't test `ATM` with a fake `Bank` | Inject test doubles |
| Change of storage edits the class that holds `new` | Change the object you pass in |

> [!TIP] **What should be injected?** 
> Only dependencies that **may differ between runs**.

| Class type  | Examples                                                                                                                                                                                                                                                                                              | Lifetime               | DI?                    |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------- |
| **Data**    | `Customer`, `BankAccount`                                                                                                                                                                                                                                                                             | Created when needed    | **No** (stay POJOs)    |
| **Service** | - **DB access** — swap DB / file / fake without editing callers  <br>- **`Bank`** — inject the data source so bank logic stays testable/swappable  <br>- **`ATM`** — inject `Bank` so ATM flows aren’t glued to one bank  <br>- **Controllers** — inject services so the entry point isn’t hard-wired | Persistent for the run | **Yes** → become beans |

### What DI fixed — and what it didn't

- **Fixed:** you can pass in different helpers (e.g. a test bank), and all the `new`s live in one place (`Main`)
- **Still broken:** `Bank` still types the helper as concrete `DataSourceDB` — switching to a file means editing **both** `Bank` and `Main`

```java
// Bank still hard-names the concrete class
public Bank(String name, DataSourceDB dataSource) { ... }

// Want a file instead? Change Bank's type...
public Bank(String name, DataSourceFile dataSource) { ... }

// ...and change Main too
DataSourceFile dataSource = new DataSourceFile();
Bank bank = new Bank("MyBank", dataSource);
```

### Layer of indirection (DI + interface)

![[8/bank_datasource_db_direct_dependency.png|189]]![[8/bank_datasource_interface_indirection.png|497]]

```java
public interface DataSource {
    Map<Integer, Customer> readCustomers();
}
```

Only `Main` changes when you swap `DataSourceDB` ↔ `DataSourceFile`. Domain stays stable; design becomes **testable**.

| Stage | The class… | You can swap… |
| --- | --- | --- |
| No DI | creates its dependencies | nothing |
| DI | receives via ctor/setter | the **object** |
| DI + interface | receives the **interface** | the **implementation** without editing the class |

>🔑 **DI + interfaces** is what makes security **unit tests possible** (fake auth, fake crypto) and keeps AuthZ / logging / encryption services in one wired place (§6–§9).

---

## 2. Spring — framework does DI for you — _L8.2–8.3_

🔑 **"Spring is DI done automatically by the framework."**

![[8/spring_framework_modules.png|478]]

### Core Container

| Module | Role |
| --- | --- |
| `spring-core` | Utilities; bean lifecycle |
| `spring-beans` | DI / IoC — removes hand-written singletons |
| `spring-context` | Resource loading, i18n (`ApplicationContext`) |
| **SpEL** | `#{…}` expressions, e.g. `@Value("#{2 * 10}")` |

**Spring projects**
- **Framework** — IoC, DI, core modules  
- **Boot** — standalone apps, embedded Tomcat, starter POMs  
- Also named: Data, Session, Security, Cloud

### Bean vs POJO

**POJO** = Plain Old Java Object (a normal class you `new` yourself).

![[8/pojo_vs_bean_spring.svg|529]]

| | Bean | POJO |
| --- | --- | --- |
| Created by | **Spring** | You (`new`) |
| Who | Service / manager classes | Domain (`Customer`, …) |
![[8/domain_pojo_vs_service_spring_awareness.svg|541]]

Keep Spring **lightweight**: domain stays POJO; only services know about Spring.


> [!NOTE] **Quick test**
> “Is this a thing I’m modeling (a customer), or a tool that works with those things (the bank service)?”  
> - **Thing** → domain POJO
> - **Tool** → Spring bean

### IoC container — three jobs

![[8/spring_ioc_container_three_jobs.svg|658]]
1. **Create** beans from your specification  
2. **Compose** them (inject dependencies)  
3. **Provide** an interface to retrieve them  

>**Container** separates **object creation** from **object execution**.

### Two wiring styles

| Style | Mechanism | Use when |
| --- | --- | --- |
| **Code-based** | `@Configuration` + `@Bean` methods | **Library** classes you can't annotate |
| **Annotation-based** | `@Component` + `@ComponentScan` + `@Autowired` on **constructor** | Classes **you wrote** |

Usually **mix both**. ⚠️ **Field injection is not recommended** — prefer constructor injection (matched **by type**; interface → implementation).

| Annotation | Goes on | Meaning |
| --- | --- | --- |
| `@Configuration` | config class | Holds Spring config |
| `@Bean` | method in config | Returned object is a bean |
| `@Component` | your class | Spring creates a bean from it |
| `@Autowired` | constructor (preferred) | Spring injects dependencies |
| `@ComponentScan` | config class | Packages to search for `@Component` |

**Progression:** No DI → DI (`Main` wires by hand) → Spring IoC (container wires; `Main` only asks for the top-level bean).

---

## 3. Clean / onion architecture — _L8 slide 21_

Requests enter from the outside and move **inward**. Each layer is **beans wired by DI**.

![[8/onion_architecture_layers.png|486]]

| Layer (outside → in)           | Role                       | Example                                                       |
| ------------------------------ | -------------------------- | ------------------------------------------------------------- |
| Controllers / request handling | Receives external requests | Customer hits `POST /withdraw` → controller reads the request |
| Services / business logic      | Application rules          | `ATM`/`Bank` checks PIN, balance, then allows the withdraw    |
| Repositories / data access     | Talks to the DB            | Repository updates the account row in the database            |

Onion placement for later lectures:

| Concern | Layer | Section |
| --- | --- | --- |
| AuthN filters / JWT | Controllers edge (filter chain) | §6 |
| AuthZ rules + `@Valid` DTOs | Controller → service | §7–§8 |
| Column encryption (`@Convert`) | Entity / repository boundary | §9 |
| TDE / file cipher | Infrastructure / DBMS | §9 |

Labs **2–4, 7** practice this same stack.

---

# UNIT II — AUTHENTICATE YOUR API — _from L9.1–9.2_

_First-party AuthN: prove who is calling **your** API. OAuth/OIDC (Unit VI) is delegated access to **someone else's** data._

## 4. Password storage — hash, salt, work factor — _L9.1_

| Mechanism | Idea |
| --- | --- |
| Password | Something you know |
| Token-based | Prove identity with a token after login (APIs) |
| SSO / MFA / biometric | Log in once / combine factors / fingerprint etc. |

**ASVS V6.2 (L1) password rules (deck):** ≥ **8** chars (prefer ≥ 15); allow change with current+new; denylist top **3000**; **no** forced composition; `type=password`.

**ASVS V11.4:** no MD5 for crypto; store passwords with an approved **computationally intensive KDF**.

|      | Store                       | Login                                |
| ---- | --------------------------- | ------------------------------------ |
| Rule | Hash only — never plaintext | Compare `hash(input)` to stored hash |

| Function | What it is | OK for **password storage**? | Why (exam) | What you see stored |
| --- | --- | --- | --- | --- |
| **MD5 / SHA-1** | Fast general-purpose hashes | ==🔴**No**== | Too fast + **collisions** → cheap cracking / rainbow tables | (don’t) |
| **SHA-256** (alone) | Fast crypto hash | ==🔴**No**== (as sole password hash) | Still too fast without stretching — use a **KDF** | (don’t alone) |
| **PBKDF2** | Password **KDF** | ==🟢Yes== | **Salt** + many **HMAC** rounds = **key stretching** (slow on purpose) | salt + iterations + hash |
| **bcrypt** | Password **KDF** | ==🟢Yes== | Built-in **salt** + tunable **cost** (work factor) | `$2a$10$salt…hash…` (`10` = cost) |
| **scrypt** | Password **KDF** | ==🟢Yes== | **Memory-hard** → harder for GPU/ASIC farms | params + salt + hash |
| **Argon2id** | Password **KDF** | ==🟢Yes — prefer== | OWASP **#1**; winner of PHC; lab: `$argon2id$…` | `$argon2id$…` |

🔑 **One rule:** passwords need a **slow, salted KDF** (PBKDF2 / bcrypt / scrypt / Argon2id) — **not** a bare fast hash (MD5 / SHA-1 / plain SHA-256).

>**HMAC = Hash-based Message Authentication Code**
>Hash(message + secret key) so the receiver can check integrity and that it came from someone who knows the key (not a plain hash anyone can recompute). Used in AE / TLS-style integrity; AEAD often replaces “encrypt-then-HMAC” with one combined mode (e.g. AES-GCM).

>**Salt** = random extra input → same password ≠ same hash; breaks rainbow tables. Store salt with the hash; login reloads salt then rehashes.

> **Tunable cost** (bcrypt work factor) = how **slow** one hash is on purpose. Raise it as hardware gets faster. In `$2a$10$…`, **`10`** is the cost.

---

## 5. JWT, secrets, UUID, DTO — _L9.1_

### :LiCoins: Tokens / JWT

Stateless APIs: login once → get a **token** → later calls send the token (not the password again).

>**JWT** — JSON Web Token (RFC 7519). One string with **three parts** joined by `.`:

```text
header.payload.signature

Example:

header   = eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
           → {"alg":"HS256","typ":"JWT"}

payload  = eyJzdWIiOiJqZW5ueSIsImlhdCI6MTcxMDAwMDAwMCwiZXhwIjoxNzEwMDAzNjAwfQ
           → {"sub":"jenny","iat":1710000000,"exp":1710003600}

signature = dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
            (HMAC-SHA256 of header.payload with the server secret)
```

| Part          | What it holds                                                  | Secret?                                   |
| ------------- | -------------------------------------------------------------- | ----------------------------------------- |
| **Header**    | Metadata (e.g. algorithm `HS256`)                              | No — Base64url, anyone can decode         |
| **Payload**   | **Claims** (statements about the user/token) — see table below | No — also readable; encoding ≠ encryption |
| **Signature** | Proof the header+payload were not changed                      | Made with the server’s **secret**         |

How the signature works (lab / HS256):
1. Take `base64(header) + "." + base64(payload)`
2. Run **HMAC-SHA256** on that string with the **secret**
3. That output is the third part

>**HMAC-SHA256** **= Hash-based Message Authentication Code using SHA-256.**
>It hashes a message with a secret key, so the receiver can check:
>**Integrity**: not altered, **Authenticity**: key holder made it

>**JWT (HS256)**: `HMAC-SHA256(base64(header) + "." + base64(payload), secret)` → the signature. Secret should be at least 256 bits.

Server later recomputes step 2–3. If anything in header/payload was edited, the signature **won’t match** → **tampering detected**. It does **not** hide the payload.

**What the payload contains?**

| Claim     | Full name  | Meaning                                                                   |
| --------- | ---------- | ------------------------------------------------------------------------- |
| **`sub`** | Subject    | Who the token is about; **username** (or user id)                         |
| **`iat`** | Issued at  | When the token was created (timestamp)                                    |
| **`exp`** | Expiration | When the token **stops being valid** — after this, server returns **401** |
>⚠️ Never put passwords or other secrets in the payload. 

Same lecture (9.1) also hardens the API around AuthN. Three extra controls:

### :LiEarth: Environment variable
- JWT signing needs a **secret**.
- Put it in `.env` (git-ignored), e.g. `jwt.secret=${JWT_SECRET}`
- HS256: secret ≥ **256 bits** → e.g. `openssl rand -hex 32`

```properties
# application.properties
jwt.secret=${JWT_SECRET}
jwt.expiration=3600000

# .env (git-ignored)
JWT_SECRET=a34ece4e6bf181fdedf4c545bc7c138ad2d96ac39781f87a166a038c34893068
```

### :LiLink: UUID — safer **ids in URLs**

- After login, clients call resources like `/restaurants/{id}`. 
- Sequential ids (`1`, `2`, `3`) are easy to guess (**IDOR** — Insecure Direct Object Reference: open someone else’s object by changing the id).
- **Solution**: Use a **UUID** (128-bit) instead → hard to guess the next id
- **Note**: UUID only hides the id, it does **not** check permission

### :LiNetwork: DTO (**Data Transfer Object**) — limit what signup / APIs **accept** (mass assignment)

AuthN alone does not stop a client from sending extra fields. Binding the request straight to the **entity** lets them set `role`, `id`, …

- Use a **DTO** (request/response object with only allowed fields) as `@RequestBody`
- Service copies those fields into the entity
- Signup DTO has **no `role`** → server sets `ROLE_USER` → client cannot self-promote to admin

| :LiBadgeX: Without DTO         | :LiBadgeCheck: With DTO |
| ------------------------------ | ----------------------- |
| Client can set `id`, `role`, … | Extra fields ignored    |
| Privilege elevation risk       | Server controls `role`  |

---

## 6. Auth filter / JWT API concepts — _L9.2_

> [!warning] ⛔ Spring Boot / annotation wiring out of exam
> Know the **security behavior** below. Do **not** grind `@Bean` / Boot starter / filter-chain Java config for the final.

**Ideas that stay in scope**

| Idea                                                              | Why it matters                                                                                                           |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| :LiFilter: **Filter / gate before controllers**                   | AuthN runs before business logic                                                                                         |
| :LiPersonStanding: **Principal**                                  | The authenticated identity (e.g. Jenny) set after AuthN succeeds — **“who is this request?”**                            |
| :LiBadgeCheck: **Role / authority**                               | Feeds AuthZ (L10)                                                                                                        |
| :LiMonitorOff: **CSRF off when Bearer header (not cookie)**       | Browser auto-sends cookies → evil.com can trigger CSRF. JS must set `Authorization` → evil.com can’t forge it cross-site |
| :LiActivitySquare: **Stateless JWT API**                          | No server session store — each request proves itself with the token (easy to scale; no sticky sessions)                  |
| :LiLogIn: **Public login/signup; everything else authenticated**  | Only `/login` + `/signup` open; all other routes need a valid principal (deny by default)                                |
| :LiFileWarning: **Unauthenticated API → 401 JSON**                | Missing/invalid token → `401`, not a browser redirect to an HTML login page                                              |
| :LiVerified: **Validate Bearer (sig/exp) before trusting claims** | Tamper / expiry                                                                                                          |
>**CSRF = Cross-Site Request Forgery**

### Who makes the JWT vs who trusts it?

:LiShieldUser: **Monolith (lab)** — one app does both:

1. Login hits the Restaurant API → that API **creates** the JWT
2. Later requests hit the **same** API → it **checks** the JWT

:LiShieldUser: **Microservice** — login is a separate service:

1. Login hits an **auth service** (yours, or Auth0 / Cognito / Firebase) → **creates** the JWT
2. Business APIs (orders, restaurants, …) only **check** the JWT — they do not run login

| | Creates JWT | Checks JWT |
| --- | --- | --- |
| **Monolith** | Same API | Same API |
| **Microservice** | Auth service only | Each business API |

---

# UNIT III — AUTHORIZE, VALIDATE, FAIL SAFE — _from L10_
![[authz_validation_response.svg|700]]
## 7. AuthN vs AuthZ & access-control models — _L10_

| | **Authentication** | **Authorization** |
| --- | --- | --- |
| Question | Who are you? | Are you allowed this resource/action? |

**OWASP A01 Broken Access Control** 
![[10/owasp_a01_actions.svg|700]]

>**IDOR** = **Insecure Direct Object Reference** 
>change an id in the URL/body (e.g. `/restaurants/1` → `/restaurants/2`) and reach an object you’re not allowed to see.

**What stops IDOR?** AuthZ checks that **this principal** may access **this** object. UUID only makes ids harder to guess — it is not a permission check (`UUID ≠ AuthZ`).

| Control                              | Role                |
| ------------------------------------ | ------------------- |
| UUID (Universally Unique Identifier) | Harder enumeration  |
| AuthZ                                | Actual IDOR defense |

### Access-control models

>**ACL** = **Access Control List** — a list of “who may do what to which resource.”  
>AuthZ answers that question; an ACL is one way to **store** the answers (e.g. Spring Security rules, file share permissions).

![[10/access_control_models.svg|917]]

| Model | Who writes the rules | Rule idea | Typical use |
| --- | --- | --- | --- |
| **MAC** — **Mandatory** Access Control | Central authority — users **cannot** override | Data has a **label** (secret / top secret); user needs matching **clearance** | Government / military |
| **DAC** — **Discretionary** Access Control | The **owner** of the data | Owner **shares** (Drive folder, file permissions) | Corporate file sharing |
| **RBAC** — **Role-Based** Access Control | Org defines **roles**; admin assigns people to roles | Permissions hang on the **role**, not the person | Large orgs; **Lab 3** |
| **Rule-BAC** — **Rule-Based** Access Control | Predefined **conditions** checked at access time | Context: time, IP, device, location… | Often layered on RBAC |

---

## 8. Validation, errors, status codes — _L10_

### :LiFormInput: Input validation (OWASP Injection / ASVS V2.2)

- Validate **all** external input on the **server** (client checks = UX only)
- Prefer **positive / allow-list** rules (type, length, format)
- Lab: `@Valid` + DTO (`@NotBlank`, `@Size`, `@Min`/`@Max`, `@Pattern`) → **400**

**Comparison**:

| Control | Job |
| --- | --- |
| **Input validation** | Reject bad shape before use |
| **Parameterized query** | Stop SQLi (bind values — not concat) |
| **Encoding / escaping** | Stop XSS / injection in output context |

>⚠️ Validation does **not** replace parameterization or encoding — use them together.

### :LiAlertCircle: Error handling (OWASP Misconfiguration / ASVS V16.5)

- Generic messages to the client — no stack traces, keys, or tokens
- Fail **closed** (do not continue after a security/validation failure)
- Last-resort handler: log details server-side, keep the process up
- **Login**: same message for bad user and bad password (no user enumeration)

### :LiMessageCircleCode: Status codes

| Code    | Meaning                                         |
| ------- | ----------------------------------------------- |
| **401** | Not authenticated (no/bad token or credentials) |
| **403** | Authenticated but **not allowed**               |
| **400** | Bad input / validation                          |
| **404** | Missing resource                                |
| **500** | Unexpected — keep message generic               |

⚠️ **401 ≠ 403.** CORS ≠ AuthZ (browser origin vs user permission).

---

# UNIT IV — DATA AT REST — _from L11_

_TLS protects the wire. This protects stored bytes. Neither replaces AuthZ._

## 9. Database encryption — TDE vs column — _L11_

| Where          | Threat                         | Control       |
| -------------- | ------------------------------ | ------------- |
| **In transit** | Eavesdrop / MITM               | TLS (Unit V)  |
| **At rest**    | Stolen disk / DB file / backup | DB encryption |

>**Keys**: prefer **vault/KMS**; don't store key with the data; **split knowledge** for highly sensitive keys. Lab: `db.secret` / `DB_SECRET` in `.env`.

>**Eavesdrop** = secretly listen in on traffic (read data on the wire without the parties knowing).

### **TDE** = **Transparent Data Encryption**

- The **DBMS** encrypts database **files on disk**. Apps usually need no code change (“transparent”). 
- Stops someone who steals the file/disk/backup. 
- Does **not** hide data from anyone who can query through the DBMS (it decrypts for them).

|              | **TDE / file-level**           | **Column-level**                  |
| ------------ | ------------------------------ | --------------------------------- |
| Protects     | Offline file/disk/backup theft | DBA / SQLi **queries** seeing PII |
| Who decrypts | **DBMS**                       | **App**                           |
| App code     | Config only                    | `@Convert` / encryptor            |
| Search/sort  | Normal                         | Hard on ciphertext                |

### TDE Examples (Lab 7 / Lec 11)

**H2 file cipher** — encrypt the DB **file**; app code unchanged:

```properties
spring.datasource.url=jdbc:h2:file:./data/restaurant;CIPHER=AES
spring.datasource.password=filepwd userpwd
```

- Steal `restaurant.mv.db` without the file password → gibberish
- Open H2 console with both passwords → rows look **normal** (DBMS already decrypted)
- Lab’s `jdbc:h2:mem;CIPHER=AES` only shows the **syntax** — mem has no file on disk

**MySQL table encryption:**

```sql
CREATE TABLE t1 (c1 INT) ENCRYPTION = 'Y';
```

**AWS RDS:** check **Enable encryption** (key in **KMS**).

### Column-level encryption example

**Note**: Hash ≠ Encrypt 

![[column_encrypt_vs_password_hash.png|1050]]

| Column                  | What you see      | Why                                                                             |
| ----------------------- | ----------------- | ------------------------------------------------------------------------------- |
| **`name`**              | Base64 ciphertext | **Column-level encryption (AES via `@Convert`)** — app can decrypt with the key |
| **`password`**          | `$argon2id$…`     | **Hashed** — one-way; never recover the password                                |
| **`username` / `role`** | Plain text        | Needed for lookup / AuthZ; left readable in the lab                             |

Best practice when you can: **both** TDE and column encryption.

---

# UNIT V — SECURE THE CHANNEL — _from L14.2_

## 10. Transit threats & what TLS is — _L14.2 §1–2_

![[14.2/tls_transit_threats.png|1050]]

| Threat | Meaning |
| --- | --- |
| **Eavesdropping** | Secretly **reads** data in transit |
| **Tampering** | **Changes** messages (inject / modify / drop) |
| **Impersonation** | Pretends to be the real server (or client) |
| **MITM** | Sits between both ends; can read, alter, forge |

- **TLS** = cryptographic protocol for secured communication; relies on exchanging the server's **digital certificate**; **replaces SSL**. 
- **Asymmetric + Symmetric**.
- ⚠️ **TLS does NOT fix:** application AuthZ, XSS, unsafe endpoint logic.
- **Used in:** HTTPS = HTTP+TLS, SMTPS = SMTP+TLS, FTPS = FTP+TLS
- In today world, we use **TLS 1.2** (2008 - present) and **TLS 1.3** (2018 - present)

---

## 11. Handshake vs record, asymmetric vs symmetric — _L14.2 §3–4_

![[14.2/how_tls_works_handshake_and_record.svg|640]]

| | Symmetric | Asymmetric |
| --- | --- | --- |
| Keys | One shared secret | Public + private pair |
| Encrypt | Same key both ways | Encrypt with **public**, decrypt with **private** |
| Sign / prove | MAC with shared key | Sign with **private**, verify with **public** |
| Speed | **Fast** (bulk) | Slow |
| Hard part | Sharing the secret safely | Trusting the public key is real |

**Roles in TLS**
- **Asymmetric** → key exchange + signatures = **digital identity / trust setup**
- **Symmetric** → fast encryption of the data stream = **record**

🔑 **Handshake = asymmetric** (authenticate + establish shared secret). **Record = symmetric** (bulk + integrity).

---

## 12. Cipher suite — four components — _L14.2 §5_

> TLS is **not** one algorithm; it is a **framework**.

| #   | Component           | Job                                                        | Asym / Sym? | Examples        |
| --- | ------------------- | ---------------------------------------------------------- | ----------- | --------------- |
| 1   | **Key exchange**    | Agree a shared secret without sending it clear             | **Asym**    | RSA, DH, ECDH   |
| 2   | **Authentication**  | Prove identity (signatures on handshake)                   | **Asym**    | RSA, DSA, ECDSA |
| 3   | **Bulk encryption** | Encrypt the data stream                                    | **Sym**     | AES, 3DES       |
| 4   | **Hash**            | Integrity fingerprint; often → **MAC** with the shared key | -           | SHA             |

> Handshake uses **asym** (1–2). Record uses **sym** bulk (3) + integrity via hash/MAC (4).
![[14.2/symmetric_bulk_encryption_flow.svg|625]]

⚠️ **RSA appears in two roles** (key exchange _and_ authentication) — classic trick question. Midterm detail lives in **X1 §17**.

---

## 13. Integrity — bit-flipping, AE, AEAD — _L14.2 §6_

Without integrity, **bit-flipping** changes ciphertext bits so plaintext meaning changes.

![[14.2/tls_bit_flipping_attack.png|616]]

>**AE = Authenticated Encryption** — encrypt and protect integrity (usually encrypt + MAC), so ciphertext can’t be secretly flipped.

**Solution 1 — AE with hash-based MAC** (**Message Authentication Code**) 
— *not* Mandatory Access Control: send a MAC with the encrypted data.

![[14.2/authenticated_encryption_with_mac.svg|623]]

**Solution 2 — AEAD (TLS 1.3):** Authenticated Encryption with Associated Data — also authenticates metadata.

![[14.2/aead_authenticated_encryption.svg|620]]

| Aspect | AE (with MAC) | AEAD |
| --- | --- | --- |
| Encrypts plaintext | ✅ | ✅ |
| MAC inputs | key, nonce, ciphertext | + **associated data** |
| Associated data | — | addresses, ports, protocol version, **sequence number** |
| Tampered headers / **replay with new seq** | Not detected | **Detected** (tag fails) |
| Ciphers / MAC | AES-256-GCM, ChaCha20, GMAC, Poly1305 | same |

> **Replay with new seq:** attacker resends an old ciphertext but with a **different sequence number**. AEAD authenticates the seq as associated data → tag fails. Plain AE does not bind seq/headers.


> [!NOTE] **Nonce / IV** ("number used once")
> - Unique per message under the same key → identical plaintexts → different ciphertexts
> - **Not secret** (sent in the clear)
> - Counter or random; **AES-GCM uses 96 bits**
> - Used in both encryption and MAC

### Decryption
![[14.2/decryption_and_verification_flow_complete.svg|684]]

**TLS benefits** (note: **not** classic CIA — Availability is replaced by Authentication)

| Benefit | Provided by |
| --- | --- |
| **Authentication** | Asymmetric |
| **Confidentiality** | Symmetric |
| **Integrity** | MAC / AEAD |

---

## 14. PKI, certificates, revocation — _L14.2 §8–10_

**Problem:** how do you know a public key **really belongs** to that server?

| Term | Meaning |
| --- | --- |
| **PKI** | Manages certificates + public-key encryption |
| **Digital certificate** | "**Endorsed copy of a public key**" |
| **CA** | Trusted party that **signs** certificates |

**Analogy**: certificate ↔ passport, CA ↔ passport authority. Provides **authentication** + **integrity** of signed docs.
    
>**PKI = Public Key Infrastructure**
>System that issues and manages certificates so you can trust someone’s public key (CA → cert → browser check).

### Signing (CSR)

![[14.2/certificate_signing_flow.svg|727]]

1. Applicant generates **key pair** + **CSR** (public key + identity: domain, org, …)
2. CA verifies → builds certificate → **signs with CA's private key** → returns it

🔑 **Private key stays on the server.** Only the public key goes into the certificate.

### Verification & revocation

![[14.2/certificate_sharing_flow.svg|763]]

1. Check **CA signature** with CA's public key (browser trusts that CA)
2. Check **validity period**
3. Check **not revoked**
   - **CRL** — Certificate Revocation List (serials + time)
   - **OCSP** — Online Certificate Status Protocol (real-time)

Revoked when: compromised, issued in error, details changed.

**Browser checklist:** DNS hostname match, chain to trusted root, validity + acceptable algorithms, usage/CA constraints, revocation (varies by platform).

---

# UNIT VI — DELEGATED IDENTITY (OAuth / OIDC) — _from L14.1_

How this differs from first-party JWT (§4–§6):

| | **First-party JWT (lab)** | **OAuth / OIDC** |
| --- | --- | --- |
| Who logs you in | **Your** Restaurant API | An **IdP** (Google, Auth0, …) |
| Password | Stored/checked in **your** DB | Never shared with your app |
| Token purpose | Prove “this user logged into **our** API” | OAuth: what the app may **access**; OIDC: **who** logged in at the IdP |
| Typical use | Your own signup/login | “Login with Google” / call someone else’s API |

## 15. OAuth 2.0 — purpose & actors — _L14.1 §1–3_

| | **OAuth 2.0** | **OIDC** (**OpenID Connect**) |
| --- | --- | --- |
| Question | What may an application **access**? | Who **authenticated**? |
| Job | Delegated **authorization** | **Authentication** + identity |
| Artifacts | Access tokens + **scopes** | **ID token** + claims |

**OAuth’s goal**: let an app use **your data on another site** **without giving that app your password**.
- **Example**: printing app needs your Google photos → you log in at **Google** → printing app gets an **access token** → never learns your Google password.

**How OIDC extends OAuth** (same flows/actors, extra identity layer):

| OAuth alone                                            | + OIDC                                                                      |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| “This app may call that API” (access token + scopes)   | Also “this **user** logged in; here is who they are”                        |
| No standard proof of **login identity** for the client | Adds **ID token** (JWT with identity claims)                                |
| Scopes like `photos.read`                              | Also identity scopes (`openid`, `profile`, `email`) + optional **UserInfo** |
| 🤔 ***Are u allowed for this?***                       | 💀 ***Also btw, who tf are u?***                                            |

![[14.1/oauth_roles_resource_owner_client_servers.png|855]]

| Actor | Role | Photo example |
| --- | --- | --- |
| **Resource owner** | Controls protected data | You |
| **Client** | App requesting delegated access | Printing app |
| **Authorization server** | Authenticates user, **issues tokens** | Google identity |
| **Resource server** | **Validates tokens**, serves data | Photo API |

Access token may be **opaque** or a **JWT**.

---

## 16. Grant types — _L14.1 §4_

| Grant                         | Verdict                                                                      |
| ----------------------------- | ---------------------------------------------------------------------------- |
| **Authorization Code**        | Widely used; needs **client secret** → **not** for SPA / native mobile alone |
| **Implicit**                  | **Legacy — not recommended, not secure**                                     |
| **Authorization Code + PKCE** | **Recommended** for modern browser & mobile (suitable for **all** apps)      |
### Grant Type 1: Authorization Code flow

![[authorization_code_flow.svg|689]]

- Classic Code flow: login → auth request → consent → **code** → exchange code + **client_id** + **client_secret** → tokens → call API.
- ⚠️ Secrets in browser/mobile apps can be **extracted**.

### Grant Type 2: Implicit

![[implicit_flow.svg|699]]

Implicit: no client secret; access token via **front channel** → token exposure.

### Grant Type 3: Authorization Code + PKCE

![[authorization_code_flow_pkce.svg|698]]
 
 **Simpler diagram**
 
![[14.1/pkce_flow_lock_and_key.svg|700]]

| Element | Meaning |
| --- | --- |
| **Code verifier** | Cryptographically random; new per request; ties auth request to token request |
| **Code challenge** | Derived from verifier; sent in **authorization** request |
| **Code challenge method** | How derived (e.g. **SHA-256**) |

>**Flow**: generate verifier+challenge → send challenge → receive code → send code + **verifier** → server checks against stored challenge → tokens.

| | Code + PKCE | Implicit |
| --- | --- | --- |
| Use today? | **Recommended** | Avoid |
| Token arrives | Via **token endpoint** after code exchange | Via **front channel** |
| Risk mitigated | **Code interception** | — (exposes token) |

🔑 Even if the code is stolen, the thief still needs the **code verifier**, which never left the real client.

---

## 17. Tokens & scopes — _L14.1 §5_

Grant type = the **recipe**. Tokens/scopes = what you **receive and use**.

| Token             | Job                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------- |
| **Access token**  | Call protected resources (opaque or JWT)                                                |
| **Refresh token** | Optional; get a new access token; needs strong storage + **rotation / replay defenses** |

**Scope** (e.g. `read:profile`) is chosen in the auth request and **limits** what the token may do. Scope is **not** proof of who the user is.

---

## 18. OpenID Connect — _L14.1 §6–7_

Identity layer on OAuth 2.0 — standardized authentication + identity claims. Often used for **SSO**.

| Era | Meaning |
| --- | --- |
| **OpenID (2005)** | SSO / decentralized auth; didn't specify secure user-info exchange → **deprecated** |
| **OpenID Connect (2014)** | Built on OAuth 2.0 |

| Actor | Meaning |
| --- | --- |
| **IdP / OP** | Verifies identity, provides identity info |
| **RP** (Relying Party) | Client that **relies** on the IdP for login |
| **End-user** | Person being authenticated |

| Term | Meaning |
| --- | --- |
| **ID token** | JWT from IdP after login — **main OIDC addition** |
| **Claims** | User attributes |
| Issuer / Subject / Audience / Expiration | Who issued, unique user id, intended target, when it dies |
### OIDC Authorization Code Flow

![[quarkus_oidc_code_flow.svg|655]]

**Six steps:** 
![[oidc_six_steps.svg|659]]

Auth request params: **scopes**, **response type** (usually `code`), **`state`** (CSRF defense — IdP echoes it).

---

## 19. Access vs ID, mistakes, redirect attack, checklist — _L14.1 §8–9_

| | Access token | ID token |
| --- | --- | --- |
| Read by | Resource server / **API** | Relying party / **client** |
| Conveys | Delegated **authorization** | **Authentication** claims |
| Format | Opaque or JWT | Usually signed JWT |
| Do **not** | Treat as proof of login | **Send it to an API** |
| Validate | Per API / deployment | Issuer, audience, expiry, signature, **nonce** when used |

![[incorrect_vs_correct.svg|639]]


**Attack: `redirect_uri` manipulation,** attacker changes redirect to an unregistered endpoint → if AS accepts it, **code leaks**. 
**Mitigate**: **exact** redirect matching, PKCE, secure client config.

**Checklist:** HTTPS, PKCE, exact registered redirects, CSRF (`state`), minimize scopes, short-lived, audience-restricted access tokens, store securely, **never put access tokens in URLs or logs**, validate issuer, refresh-token rotation / sender-constrained tokens where applicable.

⚠️ **PKCE alone is not enough — still need TLS.**

---

# UNIT VII — THE BROWSER BOUNDARY — _from L12.1–12.3_

_Server declares, browser enforces. Always also enforce on the server._

## 20. Session cookies — _L12.2_

HTTP has **no memory**. Cookies = small browser-stored data sent back to identify the session.

```http
Set-Cookie: session_id=xyz123; Secure; HttpOnly; SameSite=Strict
            └──── payload ────┘  └────────── flags ──────────┘
```

| Part in the header | Example                             | Role                                                             |     |
| ------------------ | ----------------------------------- | ---------------------------------------------------------------- | --- |
| **Payload**        | `session_id=xyz123`                 | Key–value the **app** uses (who is this session?)                |     |
| **Flags**          | `Secure; HttpOnly; SameSite=Strict` | Rules the **browser** enforces (when/how the cookie may be used) |     |

**Threat model:** attacker either **copies** the cookie or **tricks the browser into sending** it.

![[12.2/cookie_flags_defense_layers.svg|622]]

| Flag | Job | Without it |
| --- | --- | --- |
| **`Secure`** | HTTPS only | Sniffable over `http://` |
| **`HttpOnly`** | JS can't read (`document.cookie`) | **XSS** steals `session_id` |
| **`SameSite`** | Controls cross-site sending | evil.com → bank.com = **CSRF** |

### SameSite spectrum (loosest → strictest)

| Value | Behavior | Use |
| --- | --- | --- |
| **`None`** | Always sent cross-site | Embeds/widgets; **must** pair with `Secure` |
| **`Lax`** | **Modern default**; sent on top-level navigations; **blocked** on cross-site POSTs / image loads | General first-party |
| **`Strict`** | Never cross-site; arriving from external link looks **logged out** | Maximum security |

>🔑 Pick the **weakest** value that still matches purpose. First-party session → `Lax` or `Strict`.

### Prefixes (browser-enforced contracts)

| Prefix | Requirements | Example |
| --- | --- | --- |
| **`__Secure-`** | `Secure` + set over **HTTPS** (`Domain=` still allowed) | `Set-Cookie: __Secure-sid=abc; Secure; Domain=example.com` |
| **`__Host-`** | `Secure` + **`Path=/`** + **no `Domain=`** (locked to one host) | `Set-Cookie: __Host-sid=abc; Secure; Path=/` |

Usual choice for a session cookie on a single API host: **`__Host-`**.

### OWASP ASVS V3.3

| # | Requirement | Level |
| --- | --- | --- |
| **3.3.1** | `Secure`; if not `__Host-`, must use `__Secure-` | **1** |
| **3.3.2** | `SameSite` matches purpose (CSRF / UI redress) | 2 |
| **3.3.3** | Prefer `__Host-` unless shared with other hosts | 2 |
| **3.3.4** | Session token: `HttpOnly`, only via `Set-Cookie` | 2 |
| **3.3.5** | Name + value ≤ **4096** bytes | **3** |

---

## 21. Same-Origin Policy & origin — _L12.1 §1–2_
![[12.1/same_origin_policy_blocking_cross_origin_read.svg|625]]
SOP = **fundamental security boundary of the web**. Browser stops JS on one page from **reading** another origin's data. Enforced **by the browser**.

🔑 **Origin = scheme + host + port.** Any one differs → cross-origin.
- `https://frontend.com:3000` vs `https://api.frontend.com:443` → host differs  
- `http://app.local:8080` vs `:8090` → port differs  

Why SPAs need CORS: React `:3000` → Spring `:8090` is already cross-origin.

---

## 22. CORS (**Cross-Origin Resource Sharing**) — _L12.1 §3–8_

Controlled, selective **relaxation** of SOP. Server tells the browser which origins may **read** its resources.
![[12.1/cors_request_response_sequence.svg|653]]

>🔑 CORS is permission the server grants to the **browser**. It is **not** AuthN/AuthZ.

- Request: `Origin: …` — browser sets it; **JS cannot forge it**
- Response: `Access-Control-Allow-Origin: …` — missing/mismatch → browser **withholds** the body from JS even on HTTP 200

> [!info] Preflight
> - For “non-simple” cross-origin requests (`PUT`/`DELETE`, `application/json`, custom headers, …)
> - Browser first sends **`OPTIONS`**: “may I send this method/headers?”
> - Server must allow it; **only then** does the real request go out
> - If preflight fails, the actual call never happens

![[12.1/simple_vs_preflighted_cors_pipeline.svg|721]]

|              | Simple                                         | Preflighted                          |
| ------------ | ---------------------------------------------- | ------------------------------------ |
| Methods      | `GET`, `HEAD`, `POST`                          | e.g. `PUT`, `DELETE`, `PATCH`        |
| Body/headers | Basic content types                            | Custom headers or `application/json` |
| Browser      | Sends immediately; checks CORS on **response** | Sends **`OPTIONS`** first            |

Preflight: `OPTIONS` + `Access-Control-Request-Method` → allow-list in response → then real request. If step 2 fails, step 3 never happens.

⚠️ CORS is **not** protection against attacks. A bad policy → **data exfiltration**.

![[12.1/cors_dangerous_anti_patterns.svg|665]]

| Anti-pattern                                             | Why bad                                                     |
| -------------------------------------------------------- | ----------------------------------------------------------- |
| **Origin reflection** (`Allow-Origin: {request Origin}`) | Effectively allows everyone                                 |
| **Wildcard + credentials**                               | Credentialed requests from anywhere                         |
| **`null` origin trust**                                  | Attackers can produce `null` (`file://`, sandboxed iframes) |

**Defense in depth:** 
- strict hardcoded allow-lists (no regex), no credentials without exact origin
- limit methods/headers, 
- **don't rely on CORS for AuthZ** — validate session/JWT server-side.

>**CORS**: "may this **browser origin** read?"
>**AuthZ**: "may this **user** act?" — you need both.

> [!warning] Inference (flagged)
> In the **simple** case the request still **reaches the server**; only the **read** is blocked. CORS does not stop state-changing simple POSTs — that's why CSRF needs SameSite / anti-CSRF tokens.

---

## 23. HTTP security headers — _L12.3_

![[12.3/security_headers_example_response.svg|613]]
Server injects policies into the **response**; browser activates client-side defenses. Headers **do not** replace server-side checks.

| Header                       | Job                                                                               | Key value / notes                                                |
| ---------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **HSTS**                     | Stop downgrade / SSL stripping; remember host as HTTPS                            | `Strict-Transport-Security: max-age=31536000; includeSubDomains` |
| **`Cache-Control`**          | Sensitive pages not written to disk / shared caches                               | `no-store, max-age=0`                                            |
| **`X-Content-Type-Options`** | Honor declared `Content-Type`                                                     | `nosniff` (blocks mislabeled upload-as-script)                   |
| **CSP** (**Content-Security-Policy**) | Allow-list of sources; main target **XSS** (+ clickjacking via `frame-ancestors`) | e.g. `default-src 'self'; img-src 'self' example.com` |
### CSP essentials

- **Not** a fix for bad sanitizing — a **backstop**
- Delivery: response header (preferred) or `<meta>` (static SPA)
- Reading: `;` separates directives, spaces add sources, `'self'` needs quotes, hosts don't
- Inline JS blocked when `default-src` / `script-src` set → use external files, **nonce**, or **hash** — ❌ `'unsafe-inline'` undoes CSP for XSS
- **`upgrade-insecure-requests`** fixes http **assets on the page**; HSTS remembers the whole **host** — use **both**

| Threat                       | Stop using                                         | Use instead                    |
| ---------------------------- | -------------------------------------------------- | ------------------------------ |
| Clickjacking                 | `X-Frame-Options`                                  | CSP `frame-ancestors 'none'`   |
| Reflected-XSS "magic" filter | `X-XSS-Protection` (deprecated, sometimes harmful) | Strong CSP + server sanitizing |

**Cheatsheet:** HSTS `max-age=31536000; includeSubDomains`, `Cache-Control: no-store, max-age=0`, `X-Content-Type-Options: nosniff`, CSP `default-src 'self'; …`

---

# UNIT VIII — HOW YOU PROVE IT — _from L13_

_Five different questions. None replaces another. A severity is evidence, not a decision._

## 24. Five questions + test data — _L13 §1–2_

| Approach | Question | Target | You mainly get |
| --- | --- | --- | --- |
| **SAST** (**Static Application Security Testing**) | What's risky **in our code**? | Source / binaries | File, line, rule |
| **SCA** (**Software Composition Analysis**) | Are our **libraries** vulnerable / license-risky? | Packages, lockfiles, images | Vuln components, SBOM, license |
| **DAST** (**Dynamic Application Security Testing**) | How does the **running** app respond to probes? | Running web/API | Runtime alerts |
| **VA** (**Vulnerability Assessment**) | What weaknesses exist — and **which matter most**? | Apps + infra + config | **Prioritized** inventory |
| **Pen test** | What can an authorized attacker actually **achieve**? | Agreed live target | Validated attack paths + impact |

![[13/testing_kinds_and_levels.svg|737]]

Security testing is mostly **non-functional**, at unit / integration / system / UAT levels.

⚠️ **Don't use production data** raw in test — privacy / breach risk. Prefer generate new data, or alter a copy.

**PII** = **Personally Identifiable Information** — data that can identify a person (name, email, citizen ID, phone, …).

| Technique                 | What it does                                                 | Example                                                          |
| ------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------- |
| **Obfuscation / masking** | Keep the field; hide the real value                          | Citizen ID `1100…` → `xxxx-xxxx-xxxx`                            |
| **Tokenization**          | Replace with a unique stand-in that still maps to “that row” | Real ID → `TOK-17A3` (lookup table elsewhere)                    |
| **Sanitization**          | Delete the sensitive field entirely                          | Drop the citizen-ID column from the test DB                      |
| **Anonymization**         | Strip anything that can identify a person (**PII**)          | Remove name, email, phone, IDs so a row can’t be tied to someone |

Good test data: **referential integrity**, statistical quality, production-like edge cases. (Midterm **X1 §5.5**.)

---

## 25. SAST — _L13 §3_

Analyzes source/bytecode/binaries **without running** the program — white-box "automated security code review". IDE / PR / CI.

![[13/sast_scan_pipeline_example.svg|533]] ![[13/sast_ast_example.png|492]]

**Steps:** Parse (AST) → data flow → control flow → rules → report.

![[13/sast_common_findings_vulnerabilities.png|702]]

**Story the analyzer tells:** **source** (`request.args["id"]`) → **flow** (concat) → **sink** (`cursor.execute`). Fix: parameterized query (`?` + bound param).

⚠️ Treat SAST as **evidence to investigate**, not an automatic verdict. False +/−, no runtime/env, weak on deep business logic.

![[13/sast_tools_overview.png|703]]

---

## 26. SCA — _L13 §4_

**Three jobs:** (1) component inventory, (2) vulnerability matching to CVEs, (3) license & supply chain.

![[13/sca_dependency_sources_manifests_lockfiles.png|704]]

🔑 Prefer **resolved** versions (**lockfiles** / SBOM) over manifests alone.

**SBOM:** name, version, supplier, **PURL**, dependency links, licenses. Formats: **SPDX**, **CycloneDX**. When a new CVE drops → search the SBOM.

| Term | Role |
| --- | --- |
| **CVE** | Public ID (e.g. **CVE-2021-44228**) |
| **CVSS** | Severity score — high ≠ exploitable **in your** app |
| Advisories | OSV, NVD, GitHub, maintainers |
>**CVE** = Common Vulnerabilities and Exposures — public ID for a known vuln (e.g. `CVE-2021-44228`).
					
>**CVSS** = Common Vulnerability Scoring System — severity score (0–10). High ≠ automatically exploitable in _your_ app.

🔑 **Identification ≠ risk assessment.** Ask: version present? exposed? fix available?

![[13/sca_pipeline.png|770]]

![[13/sca_log4j_lesson.png|784]]

**Log4Shell:** often a **transitive** dependency — inventory both **direct** and **transitive**. Tools: Dependency-Check, OSV-Scanner, Dependency-Track, Trivy, Snyk, Dependabot.

---

## 27. DAST, ZAP, IAST — _L13 §5–6_

App **running**; tool acts as client; **no source** (black-box).

![[13/dast_scan_pipeline_color_per_step.svg|632]]

🔑 **Discovery = coverage.** No discovery → that surface is never tested.

![[13/dast_discovery_methods.png|828]]

| Style | Idea |
| --- | --- |
| HTML crawler | Links/forms — weak on SPAs |
| Browser spider | JS nav + API calls — needs workflows + test data |
| API import | OpenAPI — needs auth + scope |

| | Passive | Active |
| --- | --- | --- |
| Does | Watches | Attack-like requests |
| Finds | **Missing headers, cookie flags**, leaks | Injection, traversal, bad input |
| Risk | Lower | Can break things — scope carefully |

![[13/dast_common_findings.png|767]]

![[13/dast_reflected_xss_example.png|769]]

**Authenticated DAST:** without login, coverage is fake-low. Use dedicated accounts; try anonymous / user / admin.

![[13/dast_tools_overview.png|773]]

**ZAP:** open-source scanner / MITM proxy (Browser → ZAP → app); formerly OWASP, now Checkmarx.

![[13/owasp_zap_proxy_flow.png|413]]

**IAST:** hybrid — watches running app **and** sees inside via agent → findings with **runtime context + code location**. Fits CI/CD.

**SAST vs DAST:** different bugs, different SDLC moments — you want **both**.

---

## 28. Pen test & VA — _L13 §7–8_

**Pen test** = authorized simulated attack. Humans form hypotheses, **chain** issues, judge business impact — not "run a scanner and leave."

**Rules of Engagement (before anything):** written permission & scope, safety (rate limits, banned techniques, stop conditions), data handling.

| Box | Meaning | Deck example |
| --- | --- | --- |
| Black | No prior knowledge | No login |
| White | Full visibility | User **and** admin |
| Grey | Partial | User only |

**Process:** pre-engagement → reconnaissance → exploitation → post-exploitation → report.

A useful finding has: **evidence**, **risk** (root cause, exploitability, impact), **fix & verify** (owner, deadline, retest).

Tools named: Nmap, Wireshark, Metasploit, Burp / ZAP.

⚠️ **DAST ≠ pen test.** Running DAST alone ≠ a comprehensive pen test.

**VA:** identify → analyze → **prioritize** across app + infra + config. Similar scanners to DAST; **purpose** differs (inventory + ranking).

![[security_assessment_cards.svg|658]]

![[dast_va_pentest_cards.svg|661]]

---

## 29. SDLC placement — _L13 §9–10_

| Phase | Activity |
| --- | --- |
| Design | Threat modeling |
| Code | Secure coding + **SAST** |
| Build | **SAST + SCA** in CI |
| Test | **DAST + VA** |
| Release | **Pen test** / release gates |
| Operate | Continuous **VA** |

Shift left — but keep testing deployed behavior and after release. **DevSecOps** = shared risk work.

Guides: OSSTMM, PTES, **NIST SP 800-115**, OWASP WSTG, MASTG. Practice: ZAP, Juice Shop.

---

# UNIT IX — CHOOSING THE RIGHT TOOL

## 30. Selection Guide

> [!important] Read every row as **"if the goal is X, use Y, because Z."** The _because_ is what earns short-answer marks.

### 30.1 Cookie configuration

| Goal | Use | Why |
| --- | --- | --- |
| Session on one API host | `__Host-…; Secure; HttpOnly; Path=/; SameSite=Lax/Strict` | ASVS 3.3.1 / 3.3.3 / 3.3.4 |
| Share with sibling subdomains | `__Secure-` + `Domain=` | `__Host-` forbids Domain |
| Third-party widget / iframe | `SameSite=None; Secure` | `None` requires `Secure` |
| Max CSRF resistance | `SameSite=Strict` | UX: looks logged out from external links |
| Stop XSS theft of session | `HttpOnly` via `Set-Cookie` only | ASVS 3.3.4 |
| Stop Wi-Fi sniffing | `Secure` (+ HSTS) | HTTPS only |

### 30.2 CORS policy

| Situation | Do | Avoid |
| --- | --- | --- |
| SPA `:3000` → API `:8090` | Exact `Allow-Origin` | Reflecting `Origin` |
| Credentialed requests | Exact origin + `Allow-Credentials: true` | Wildcard + credentials |
| `PUT`/`DELETE`/JSON | Minimal preflight allow-lists | Allowing all methods/headers |
| Many origins | Hardcoded allow-list | Regex; trusting `null` |
| Protect user data | Server-side session/JWT AuthZ | Relying on CORS |

### 30.3 Security header ↔ threat

| Threat | Header / value |
| --- | --- |
| SSL stripping | HSTS `max-age=31536000; includeSubDomains` |
| Mixed-content assets | CSP `upgrade-insecure-requests` |
| Cached sensitive page | `Cache-Control: no-store, max-age=0` |
| Mislabeled upload executed | `X-Content-Type-Options: nosniff` |
| XSS / untrusted script hosts | CSP `default-src 'self'; script-src …` (+ nonce/hash) |
| Clickjacking | CSP `frame-ancestors 'none'` (not `X-Frame-Options`) |
| Reflected XSS | Strong CSP + sanitizing (not `X-XSS-Protection`) |

### 30.4 OAuth / OIDC flow

| Client / need | Use |
| --- | --- |
| Server app that can keep a secret | Auth Code (PKCE still advisable) |
| SPA / browser / native mobile | **Auth Code + PKCE** |
| Considering Implicit | **Don't** |
| Prove who logged in | OIDC **ID token** (validate iss/aud/exp/sig/nonce) |
| Call an API | **Access token**, minimal scope, short-lived, audience-restricted |
| More profile data | UserInfo with access token as bearer |
| Stop code theft via redirect | Exact redirect matching + PKCE + TLS |
| Stop login CSRF | `state` |

### 30.5 TLS / crypto component

| Need | Component | Examples |
| --- | --- | --- |
| Agree a secret publicly | Key exchange | RSA, DH, ECDH |
| Prove the server is real | Auth + certificate | RSA/DSA/ECDSA; CA chain |
| Encrypt bulk data fast | Symmetric bulk | AES, ChaCha20 |
| Detect tampering | Hash/MAC → AEAD | SHA; GMAC, Poly1305 |
| Protect metadata / stop seq replay | **AEAD (TLS 1.3)** | Associated data includes seq # |
| Bind public key to a domain | Certificate via CSR | CA signature |
| Kill a compromised cert | Revocation | CRL / OCSP |

### 30.6 Security testing method

| Question | Use |
| --- | --- |
| Risky patterns in our code, early | **SAST** |
| Vulnerable / licensed libraries; new CVE X? | **SCA** + **SBOM** |
| Missing headers / cookie flags on deploy | **Passive DAST** |
| Injection on a running test env | **Active DAST** (authenticated, scoped) |
| Runtime context + code location | **IAST** |
| Rank across app + infra + TLS | **VA** |
| Prove real impact / chains before release | **Pen test** under RoE |
| Manually intercept / modify | ZAP / Burp |
| Safe realistic test data | Generate, or mask / tokenize / sanitize / anonymize |

### 30.7 Pen-test box

| Goal | Box |
| --- | --- |
| Realistic outsider | Black |
| Maximum depth | White (user + admin) |
| Balanced | Grey (user only) |

### 30.8 Spring wiring — ⛔ skip for final

_Background only (L8 / Boot labs). Not exam content._

### 30.9 First-party AuthN (password / JWT) ✅

| Goal | Use | Why |
| --- | --- | --- |
| Store passwords | **Argon2id** (or bcrypt/scrypt/PBKDF2) + salt | Slow KDF; never plaintext / plain SHA |
| Stateless API login | JWT + `Authorization: Bearer` | Signature detects tamper; payload not secret |
| Keep signing secret out of git | Env / `.env` / vault; ≥ 256-bit HS256 secret | Source leak ≠ key leak |
| Harder-to-guess resource ids | UUID in URLs | Enumeration harder — still need AuthZ |
| Stop mass assignment / self-admin | Request **DTO** + server-set role | Client cannot set `role` / `id` |

### 30.10 AuthZ / validation / errors

| Goal | Use | Why |
| --- | --- | --- |
| Method-level access by job | **RBAC** (`ROLE_USER` / `ROLE_ADMIN`) | Lab 3 model |
| Deny-by-default API | Specific matchers + `anyRequest().authenticated()` | Missing DELETE rule = BAC |
| Stop injection / bad data | Positive validation on **server** DTOs | Client checks ≠ security |
| Safe failures | Generic messages, fail closed, right status | 401 vs 403; no stack traces |

### 30.11 Data at rest

| Goal | Use | Why |
| --- | --- | --- |
| Stolen disk / backup | **TDE** / file cipher / RDS encryption | DBMS decrypts for legitimate queries |
| Hide PII from DBA / SQLi | **Column encryption** in app | Ciphertext in table; key with app |
| Passwords in DB | **Hash** (not encrypt) | One-way verify only |
| Readable PII later | Encrypt (AES) chosen columns | Two-way with key |

### 30.12 SDLC activity

Design → threat modeling, Code → secure coding + SAST, Build → SAST + SCA, Test → DAST + VA, Release → pen test / gates, Operate → continuous VA.

---

# UNIT X — EXAM KIT

## 31. High-Yield Confusions

| Pair | The distinction |
| --- | --- |
| **SOP vs CORS** | Default block on cross-origin **reads** vs server-granted **relaxation** |
| **CORS vs AuthZ** | May this **origin** read? vs may this **user** act? |
| **Origin vs host** | Scheme + host + **port** — port alone can make it cross-origin |
| **Simple vs preflighted** | GET/HEAD/POST + basic types vs PUT/DELETE/JSON → `OPTIONS` first |
| **`Secure` vs `HttpOnly` vs `SameSite`** | Sniffing vs XSS theft vs CSRF |
| **`Lax` vs `Strict`** | Top-level navigations OK vs never cross-site |
| **`None` requirement** | Must pair with `Secure` |
| **`__Secure-` vs `__Host-`** | Secure+HTTPS (Domain OK) vs +`Path=/` + **no Domain** |
| **HSTS vs `upgrade-insecure-requests`** | Whole **host** remembered HTTPS vs upgrades **assets on a page** |
| **HSTS vs `Secure` flag** | Host policy vs per-cookie transport rule |
| **`nosniff` vs CSP** | Honor Content-Type vs allow-list of load/run sources |
| **`'unsafe-inline'` vs nonce/hash** | Undoes CSP vs per-script opt-in |
| **`X-Frame-Options` vs `frame-ancestors`** | Legacy vs modern clickjacking defense |
| **CSP vs sanitization** | Backstop vs actual fix |
| **OAuth vs OIDC** | Authorization (access) vs authentication (identity) |
| **Access token vs ID token** | For the API vs for the client — never send ID token to an API |
| **Scope vs claim** | Permission requested vs attribute about the user |
| **Auth server vs resource server** | Issues tokens vs validates + serves data |
| **Code vs Code+PKCE** | Client secret (not SPA) vs verifier/challenge (all apps) |
| **Verifier vs challenge** | Sent at **token** request vs at **auth** request |
| **Implicit vs PKCE** | Token via front channel vs code at token endpoint |
| **`state` vs `nonce` (OIDC)** | CSRF on redirect vs ID-token replay |
| **OpenID vs OIDC** | 2005 deprecated vs 2014 on OAuth 2.0 |
| **Handshake vs record** | Asymmetric setup vs symmetric bulk + integrity |
| **Key exchange vs authentication (suite)** | Agree secret vs prove identity — RSA can be both |
| **AE vs AEAD** | MAC over ciphertext vs + associated data (TLS 1.3) |
| **Hash vs MAC (crypto)** | Unkeyed fingerprint vs keyed integrity tag |
| **MAC (crypto) vs MAC (AuthZ)** | **Message Authentication Code** (TLS integrity) vs **Mandatory Access Control** (access-control model) — same letters, different topics |
| **Nonce/IV** | Unique, **not secret**; AES-GCM = 96 bits |
| **CSR vs certificate** | Request vs CA-signed binding |
| **CRL vs OCSP** | Revocation list vs real-time query |
| **TLS benefits vs CIA** | AuthN + C + I — **no Availability** |
| **SAST vs DAST** | White-box, early vs black-box, running |
| **SAST vs SCA** | Your code vs third-party ingredients |
| **DAST vs IAST** | Outside probe vs in-process agent |
| **DAST vs pen test** | Automated scanner vs human chaining + impact |
| **DAST vs VA** | App probe vs inventory + **prioritize** |
| **VA vs pen test** | Find + rank vs **prove** exploitability |
| **Passive vs active DAST** | Watch vs attack (can break things) |
| **CVE vs CVSS** | ID vs score — neither = exploitable here |
| **Direct vs transitive** | You listed it vs pulled in (Log4j) |
| **Manifest vs lockfile** | Declared vs **resolved** (prefer lockfiles) |
| ~~**Bean vs POJO**~~ | ⛔ skip (Spring) |
| ~~**DI / `@Bean` / `@Component`**~~ | ⛔ skip (Spring) |
| **AuthN vs AuthZ** | Who are you? vs are you allowed? |
| **401 vs 403** | Not authenticated vs authenticated-but-forbidden |
| **Hash vs encrypt (passwords vs PII)** | One-way verify vs two-way recover with key |
| **TDE vs column encryption** | Stolen files vs DBA/SQLi reading plaintext |
| **UUID vs AuthZ** | Harder-to-guess id vs permission check |
| **DTO vs entity binding** | Allow-listed fields vs mass assignment |
| **MAC / DAC / RBAC / Rule-BAC** | Who writes the rules (authority / owner / role / conditions) |
| **JWT payload vs signature** | Readable claims vs tamper detection |
| **Monolith vs micro JWT** | Same service issues+validates vs separate auth service |
| **Three "nonces"** | TLS/AEAD uniqueness, CSP script allow, OIDC ID-token replay (+ `state` for CSRF) |

## 32. Numbers & Names

| Fact | Value |
| --- | --- |
| HSTS `max-age` (deck) | **31536000** (1 year) + `includeSubDomains` |
| Cookie name+value max (ASVS 3.3.5) | **4096** bytes |
| ASVS V3.3 levels | 3.3.1 = **L1**, 3.3.2–3.3.4 = **L2**, 3.3.5 = **L3** |
| AES-GCM nonce | **96 bits** |
| OpenID / OIDC | **2005** / **2014** |
| Log4Shell | **CVE-2021-44228** |
| Simple CORS methods | **GET, HEAD, POST** |
| Cipher suite parts | **4** (exchange, auth, bulk, hash) |
| OAuth actors | **4** |
| OIDC flow steps | **6** |
| Pen-test phases | **5** |
| SCA jobs | **3** |
| SAST scan steps | **5** |
| NIST testing guide | **SP 800-115** |
| SBOM formats | **SPDX**, **CycloneDX** |
| Password min (ASVS 6.2.1) | **8** (prefer ≥ **15**) |
| JWT HS256 secret | ≥ **256 bits** |
| UUID size | **128-bit** |
| AES key length (lab) | **16 or 32** chars |
| bcrypt example cost | **10** → \(2^{10}\) rounds |
| Argon2id | OWASP **#1** password KDF |

**Acronyms worth expanding cold:** PKCE, AEAD, CSR, CRL, OCSP, SOP, CSP, HSTS, SAST, SCA, DAST, IAST, VA, SBOM, CVE, CVSS, IdP/OP, RP, ASVS, RoE, MITM, IoC, SpEL, TDE, IDOR, DTO, JWT, KDF, MAC/DAC/RBAC.

## 33. Short-Answer Drill

> [!important] Answer template
> **① Name the concept, ② state the rule in one line, ③ apply it to the scenario, ④ say why the obvious alternative is wrong.**

| # | Prompt | Skeleton |
| --- | --- | --- |
| 1 | OAuth vs OIDC — when do you need each? | OAuth = delegated **authorization** (access token + scopes). OIDC = **authentication** layer (ID token + claims). Calling an API ≠ proving login; you usually need **both**, plus TLS. |
| 2 | Why PKCE for a SPA? Why not Implicit? | SPA can't hold a client secret. PKCE binds code to a verifier that never left the client. Implicit puts the **access token on the front channel** → exposure. |
| 3 | `redirect_uri` attack + two mitigations | Attacker swaps redirect to a malicious URI → code leaks if AS accepts it. Mitigate: **exact** registered matching + **PKCE** (+ HTTPS). |
| 4 | Access token vs ID token — who reads which? | Access → **resource server/API** (permission). ID → **client/RP** (who logged in). Never send ID token to an API; never treat access token as proof of login. |
| 5 | Why TLS doesn't stop XSS or broken AuthZ | TLS protects the **channel** (C/I/AuthN of peers). XSS and AuthZ are **application** flaws above TLS. |
| 6 | Handshake vs record — which crypto where? | Handshake = **asymmetric** (identity + key agreement). Record = **symmetric** bulk + integrity. Asymmetric is too slow for the stream. |
| 7 | Why AEAD over plain AE in TLS 1.3? | AEAD also MACs **associated data** (addrs, ports, version, **seq #**) → detects header tampering and sequence replay that plain AE misses. |
| 8 | How does a browser verify a certificate? | CA signature with trusted CA pubkey, validity period, hostname, constraints, revocation (CRL/OCSP). Private key never leaves the server. |
| 9 | Design a session cookie for one API host | `__Host-sid=…; Secure; HttpOnly; Path=/; SameSite=Lax` (or Strict). Maps to ASVS 3.3.1/3.3.3/3.3.4. |
| 10 | `Secure` vs `HttpOnly` vs `SameSite` — which threat each? | Secure→sniffing, HttpOnly→XSS theft, SameSite→CSRF. All three for a session cookie. |
| 11 | SOP vs CORS in one sentence each | SOP blocks cross-origin **reads** by default. CORS is the server telling the browser which origins may **read** — not AuthZ. |
| 12 | Why is origin reflection dangerous? | Echoing any `Origin` = allow all, and it works **with credentials** → any site can read credentialed responses. |
| 13 | Simple vs preflighted — give one example each | Simple: `GET` with no custom headers. Preflighted: `DELETE` or `Content-Type: application/json` → browser sends `OPTIONS` first. |
| 14 | HSTS vs CSP `upgrade-insecure-requests` | HSTS remembers the **host** as HTTPS (anti-stripping). Upgrade fixes **assets on the page**. Use both; neither replaces the other. |
| 15 | Why `'unsafe-inline'` defeats CSP for XSS | XSS injects inline script/handlers; allowing inline removes the allow-list's teeth. Prefer external JS, **nonce**, or **hash**. |
| 16 | SAST vs SCA vs DAST — one line each | SAST: risky **patterns in your code**. SCA: **ingredients** (CVE/license). DAST: **running** interface from outside. |
| 17 | Why lockfiles over manifests for SCA? | Manifests declare ranges; lockfiles/**SBOM** give **resolved** versions you actually ship — needed for accurate CVE match. |
| 18 | DAST ≠ pen test | DAST = automated app probes. Pen test = humans under RoE who **chain** issues and prove **business impact** across a broader system. |
| 19 | Same restaurant API, three lenses | DAST: alert on SQLi-looking response. VA: ranked inventory incl. deps/TLS. Pen: prove unauthorized access with evidence. |
| 20 | Why DI + interface matters for security testing | You can inject a **fake** `DataSource`/auth service without editing domain classes — unit-level security tests become possible. |
| 21 | AuthN vs AuthZ + 401 vs 403 | AuthN = who; AuthZ = allowed. **401** = no valid identity; **403** = identity known, action forbidden. |
| 22 | Why Argon2id + salt, not SHA-256 alone? | Password KDF is **slow/memory-hard** + unique salt → stolen hashes expensive; plain SHA is too fast and unsalted twins collide. |
| 23 | JWT: what does the signature buy you? | Tamper detection with the server secret. Payload stays **readable** — not confidentiality. |
| 24 | Why DTOs stop privilege elevation on signup | Entity binding lets client set `role`. DTO has no `role` field → server assigns `ROLE_USER`. |
| 25 | TDE vs column — which attacker each stops | TDE → thief of **files/backups**. Column → anyone who **queries** the DB (DBA/SQLi) without the app key. |
| 26 | UUID enough for object AuthZ? | No — hides sequence only. Still enforce the caller may access that id (**IDOR**). |
| 27 | RBAC in one line + lab mapping | Permissions attach to **roles**, not people. Lab: `ROLE_USER` GET vs `ROLE_ADMIN` mutating methods. |
| 28 | Positive validation vs client-side checks | Allow-list on a **trusted server** layer (ASVS 2.2). Browser checks are UX, not a control. |

## 34. One-Line Recalls

1. **Each layer answers a different question — none replaces another.**
2. **AuthN ≠ AuthZ; 401 ≠ 403; CORS ≠ AuthZ.**
3. **Hash passwords (Argon2id + salt); encrypt PII you must read back.**
4. **JWT signature detects tampering; payload is not secret.**
5. **DTOs stop mass assignment; UUID ≠ authorization.**
6. **TDE stops stolen files; column encryption stops curious DB queries — use both when you can.**
7. **Browser-enforced ≠ server-enforced** — always check AuthZ on the server.
8. **Handshake = asymmetric trust; record = symmetric bulk + integrity.**
9. **OAuth authorizes access; OIDC authenticates identity; TLS protects the channel; first-party JWT is your own API login.**
10. **Never send an ID token to an API; never treat an access token as proof of login.**
11. **PKCE binds the code to the real client; Implicit is legacy — don't.**
12. **Session cookie baseline: `__Host-` + Secure + HttpOnly + SameSite=Lax/Strict.**
13. **CORS relaxes SOP reads; SameSite stops CSRF cookie sending.**
14. **CSP is a backstop, not a sanitizer; `'unsafe-inline'` undoes it.**
15. **A scanner finding is evidence — SAST/SCA/DAST/VA/pen answer different questions.**

---

## 📍 Reverse Index — lecture → section

| Lecture | Lands in | Final? |
| --- | --- | --- |
| **L8** DI / Spring / onion | §1–§3 — §30.8 | ⛔ skip |
| **L9.1** Auth / JWT / env / UUID / DTO | §4–§5 — **§30.9** | ✅ |
| **L9.2** Auth filter / JWT API ideas | §6 (concepts) — **§30.9** | ✅ ideas · ⛔ Boot code |
| **L10** AuthZ / validation / errors | §7–§8 — **§30.10** | ✅ |
| **L11** DB encryption | §9 — **§30.11** | ✅ |
| **L12.1** CORS | §21–§22 — **§30.2** | ✅ |
| **L12.2** Session cookies | §20 — **§30.1** | ✅ |
| **L12.3** Security headers | §23 — **§30.3** | ✅ |
| **L13** Security testing | §24–§29 — **§30.6–30.7, 30.12** | ✅ |
| **L14.1** OAuth / OIDC | §15–§19 — **§30.4** | ✅ |
| **L14.2** TLS / certificates | §10–§14 — **§30.5** | ✅ |

_Cross-links to midterm:_ crypto primitives & PKI detail → **X1 §17**, verification triage philosophy → **X1 §18**, privacy of test data → **X1 §5.5**. Threat names → [[X2 - Common Vulnerabilities and Threats|X2]].

## 🎯 Revision Order _(closed-book final: L9–14)_

1. **§0 + §30 Selection Guide** — place every question on a layer, then pick the tool.
2. **§4–§5 + §6 concepts + §7–§8** — AuthN / JWT / AuthZ / validation (no Spring code).
3. **§9** at-rest vs **§10–§14** TLS — two different “encrypt” answers.
4. **§20–§23** browser boundary (cookies, SOP/CORS, headers) + [[X2 - Common Vulnerabilities and Threats|X2]] XSS/CSRF/MITM.
5. **§15–§19** OAuth/OIDC — access vs ID, PKCE vs Implicit, checklist.
6. **§24–§29** testing — five questions + restaurant-API lenses.
7. **§31 Confusions** then **§33 Short-Answer Drill** — write answers, don't only read.
8. Sweep **§32 Numbers** in the last pass.
9. ~~§1–§3 / §30.8 Spring~~ — **skip** unless you still need lab debugging.
