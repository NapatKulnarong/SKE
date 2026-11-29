
**Course:** 01219325 Software Development Security  
**Source:** `After Midterm/References/Lec 10 Authorization, Input Valiation, Error Handling.pdf`  
*(filename keeps the deck typo “Valiation”)*  
**Labs:** [[Lab 3 - Authorization (Restaurant API)]] · [[Lab 4 - Input Validation and Error Handling (Restaurant API)]]

## Outline

1. Authentication vs authorization
2. Why it matters — OWASP Broken Access Control
3. Subjects, objects, permissions, ACLs
4. Access control models (MAC, DAC, RBAC, Rule-BAC, hybrid)
5. Roles, scopes, tokens
6. Input validation (OWASP Injection + ASVS)
7. Error handling (misconfiguration + ASVS) and HTTP status codes

---

## 1. Authentication vs authorization

| | **Authentication** | **Authorization** |
| --- | --- | --- |
| Question | Who are you? | Are you allowed to access this resource? |
| Note | Need to know who you are | May not always “know” you personally — you must **show something** the server can verify (token, role, ticket, …) |

You already did authentication in [[9.1 -  Authentication, Env Variables, UUID, DTO|Lec 9.1]] / [[9.2 - Spring Security|Lec 9.2]] (JWT login). This lecture is **what happens after** the server knows who you are (or what credential you presented).

---

## 2. OWASP — Broken Access Control

**OWASP Top 10 A01 Broken Access Control** (deck labels it A1; 2025 list: **A01**).

Access control enforces policy so users cannot act outside their intended permissions. Failures → unauthorized disclosure, modification, destruction, or business actions outside limits.

Common failures called out on the deck:

| Failure | Meaning |
| --- | --- |
| **Least privilege / deny by default violated** | Access should be granted only for particular capabilities, roles, or users — but is open to anyone |
| **Bypassing checks** | URL/parameter tampering, force browsing, changing app state/HTML, or tooling that rewrites API requests |
| **IDOR** — Insecure Direct Object Reference | View/edit someone else’s object by guessing its id |
| **Missing controls on HTTP methods** | API allows **POST / PUT / DELETE** without proper access checks |
| **Elevation of privilege** | Act as another user, or gain more rights than expected (e.g. become admin) |

> [!info] Lab 3 mapping
> - Jenny (`ROLE_USER`) can **GET** restaurants; Boss (`ROLE_ADMIN`) can **GET / POST / PUT / DELETE**
> - Missing DELETE rule for `/api/restaurants/{id}` → any logged-in user could delete = classic “missing access control on DELETE”
> - Letting a client set their own `role` on signup = elevation of privilege (blocked by DTO in Lab 2)

---

## 3. Overview — subjects, objects, permissions

Authorization = who may do what on which resource.

| Term | Meaning | Lab example |
| --- | --- | --- |
| **Subject** | Who asks for access (user, app, process) | Jenny, Boss |
| **Object** | What is accessed (data, API, file) | Restaurant records / endpoints |
| **Permission** | One allowed action (e.g. read, write) | GET vs POST |
| **Rights / privileges** | Broader allowed actions / combined scope | Admin can create + delete |
| **ACL** — Access Control List | Entries: which subject may perform which action on which object | Spring Security rules are one way to encode that |

---

## 4. Access control models

An access control model is the **rulebook** for who can do what. Models differ in **who writes the rules** and how strict they are.

| | **MAC** (Mandatory) | **DAC** (Discretionary) | **RBAC** (Role-Based) | **Rule-BAC** (Rule-Based) |
| --- | --- | --- | --- | --- |
| **Who decides** | Central authority; users cannot override | Owner of the data | Org defines roles; admin assigns them | Predefined rules/conditions at access time |
| **How** | Security **labels** (confidential / secret / top secret) vs subject **clearance** (e.g. Bell–LaPadula: access at or below clearance) | Owners share and change permissions | Permissions attach to a **role**, not a person | Attributes: time, device, IP/location, … |
| **Used in** | Government, military | Corporate file sharing (Drive, folders) | Large orgs (AD groups, DB roles) | Context limits, often on top of RBAC |
| **Strength** | Very strict | Flexible, user autonomy | Easy to manage at scale | Precise, context-aware |
| **Weakness** | Inflexible | Oversharing / unintended exposure | Roles ignore context | More rules to maintain |
| **Restaurant API** | Not used | Not used | **Lab 3:** `ROLE_USER` vs `ROLE_ADMIN` | Not in lab (e.g. “admins POST only from office IP”) |

### Short summaries

- **MAC:** system decides strictly via labels/clearance  
- **DAC:** owner decides by sharing  
- **RBAC:** your **job-like role** decides — Lab 3  
- **Rule-BAC:** the **situation** decides (time, place, device)

### Hybrid (layered) models

Real systems often combine models:

| Setting | Example mix |
| --- | --- |
| Government | **MAC** for classified data + **RBAC** inside a level (analyst, supervisor) |
| Company | **DAC** for general sharing + **Rule-BAC** (block sensitive data outside work hours) |

---

## 5. Roles, scopes, tokens

| Term | Meaning |
| --- | --- |
| **Scope** | Smallest permission unit (e.g. `read:message`) |
| **Role** | Collection of scopes/permissions (e.g. admin, manager, user) — can be assigned to a user or nested in another role |
| **Token** | Carries the scopes/permissions for an authenticated user; apps use it to check endpoint access |

Source cited on deck: MindSphere roles/scopes concept.

> [!info] How Lab 3 actually wires this (Spring)
> 1. Signup always saves `ROLE_USER` (client cannot pick role — DTO)
> 2. Login JWT carries **username** (`sub`), not the full permission list
> 3. On each request, `JwtAuthFilter` + `UserDetailsService` reload the user (including **role**) from the DB → authority
> 4. `SecurityConfig` rules compare that authority to what the endpoint needs
>
> Changing a role in the DB takes effect on the **next** request (even with an old token), because the role is re-read per request.
>
> - Rules checked **top to bottom**; first match wins  
> - `hasAuthority("ROLE_ADMIN")` matches the DB string exactly; `hasRole("ADMIN")` adds `ROLE_` for you  
> - Catch-all `anyRequest().authenticated()` = deny-by-default safety net for anything you forgot

---

## 6. Input validation

### Why — OWASP Injection

**OWASP Top 10 A05 Injection** (deck; 2025 numbering).

Injection: untrusted user input reaches an **interpreter** (DB, browser, OS command, …) and is executed as commands/data the attacker chose.

A core condition: **user-supplied data is not validated, filtered, or sanitized**.

Also risky: dynamic/non-parameterized queries, unsafe ORM use, concatenating hostile data into SQL/commands.

### ASVS V2.2 — Input Validation

Effective validation enforces **business/functional expectations**, improves data quality, and **reduces attack surface**.

It does **not** replace correct **encoding**, **parameterization**, or **sanitization** for other components/output. (Lab: Spring Data JPA already uses parameterized queries.)

**“Input”** = anything from outside: HTML forms, REST bodies, URL params, headers, cookies, files, DBs, external APIs.

| # | Requirement (deck) | Level |
| --- | --- | --- |
| **2.2.1** | Validate against expectations — prefer **positive validation** (allow list of values, patterns, ranges) or expected structure/limits. L1: inputs that drive business/security decisions; L2+: all input | 1 |
| **2.2.2** | Enforce validation at a **trusted service layer**. Client-side validation is UX only — **not** a security control | 1 |
| **2.2.3** | Combinations of related fields must be reasonable under predefined rules | 2 |

Example from ASVS text: a number that controls loop count — unbounded input → excessive work / **DoS**.

> [!info] Lab 4 — how this shows up in Spring
> - Annotate **DTOs** (`@NotBlank`, `@Size`, `@Min`/`@Max`, `@Pattern`, …) and use `@Valid` on controllers
> - Failures → `MethodArgumentNotValidException` → **400** with field → message map (`@ControllerAdvice`)
> - **Positive validation** examples: rating 1–5; name letters-only pattern; password `@Size(min=8)` from ASVS 6.2.1
> - Security (AuthZ) runs **before** validation on protected routes — use an allowed role’s token when testing validation

| Annotation | Meaning |
| --- | --- |
| `@NotNull` | Not `null` (`""` still OK) |
| `@NotEmpty` | Not `null` and not `""` (`" "` still OK) |
| `@NotBlank` | Not `null` and has a non-space character — best for text |
| `@Size` / `@Min` / `@Max` | Length or numeric bounds |
| `@Pattern` | Must match regex (**allow list**) |

---

## 7. Error handling

### Why — Security Misconfiguration

**OWASP Top 10 A02 Security Misconfiguration** (deck; Lab notes older slides may say A05 for the same idea).

Highlighted failure: **error handling reveals stack traces or overly informative messages** to users (plus missing central handling of excessive errors).

Also in that category: defaults left on, unnecessary features, insecure framework settings (Spring called out), missing security headers, …

### ASVS V16.5 — Error Handling

Goal: fail **gracefully and securely** without leaking internals.

| # | Requirement (deck) | Level |
| --- | --- | --- |
| **16.5.1** | On unexpected/security-sensitive errors, return a **generic** message — no stack traces, queries, keys, tokens | 2 |
| **16.5.2** | Keep operating securely if external resources fail (e.g. circuit breaker, graceful degradation) | 2 |
| **16.5.3** | Fail securely — **no fail-open** (e.g. do not process a transaction after validation errors) | 2 |
| **16.5.4** | Define a **last-resort** handler for unhandled exceptions — log details, keep the process up (availability) | 3 |

Note on deck: some languages lack exceptions; use a framework-friendly equivalent pattern.

> [!info] Lab 4 — safe API errors
> - Wrong status is a bug: e.g. “username taken” as **200 OK** → should be **4xx**
> - Login failures: **generic** message — do not say “bad username” vs “bad password” (user enumeration)
> - Missing resource → **404** (not 500 from empty `Optional.get()`)
> - `@ControllerAdvice` centralizes handlers; a catch-all supports ASVS 16.5.4 (watch that it doesn’t turn every problem into 500)

---

## 8. HTTP status codes — choose appropriately

First digit = class:

| Class | Meaning |
| --- | --- |
| **1xx** | Informational — received, continuing |
| **2xx** | Successful — accepted |
| **3xx** | Redirection — more steps needed |
| **4xx** | Client error — request is wrong |
| **5xx** | Server error — server failed |

Deck: **Choose status codes appropriately.**

| Code | When (labs + lecture) |
| --- | --- |
| **400** | Bad input / validation failed / business conflict handled as client error |
| **401** | Not authenticated (no/bad token) or bad credentials |
| **403** | Authenticated but **not allowed** (Jenny POSTing as user) |
| **404** | Resource does not exist |
| **409** | Often used for “already exists” (Lab notes 400 vs 409 — be consistent) |
| **500** | Unexpected server failure — message must stay generic to the client |

> [!warning] 401 vs 403
> - **401** = server doesn’t know who you are  
> - **403** = server knows who you are, but you may not do this  
> - Lab 3: Spring Boot can turn a real **403** into a visible **401** via the `/error` page if that path isn’t `permitAll()` — optional fix in the lab notes

---

## Takeaways

- **AuthN ≠ AuthZ** — knowing who you are is not enough; still check what you’re allowed to do  
- Top risk: **Broken Access Control** — least privilege, no missing method controls, no privilege elevation, careful with IDORs  
- Know the models: **MAC / DAC / RBAC / Rule-BAC** (and hybrids); Restaurant API uses **RBAC**  
- Roles/scopes often ride with tokens; Lab reloads **role from DB** each request  
- Validate with **allow lists** on a **trusted server layer**; validation ≠ parameterization alone  
- Errors: **generic** client messages, **fail closed**, central handlers, correct **HTTP status**
