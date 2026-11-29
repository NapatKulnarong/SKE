
**Course:** 01219325 Software Development Security  
**Source:** `After Midterm/References/Lec 13 Security Testing.pdf`  
*Title slide in the PDF says “Lec 12”; the file name is Lec 13 — kept as on the deck.*

## Outline

1. Big picture — five different questions
2. Normal software testing + careful test data
3. SAST — risky code without running it
4. SCA — what’s inside the dependencies
5. DAST — attack the running app from outside
6. IAST — sensor inside the running app
7. Pen test — authorized human attack
8. Vulnerability assessment vs DAST vs pen test
9. Where each fits in the SDLC
10. Guides and tools named in the deck

---

## 1. Big picture — five different questions

Security testing is not one tool. Each approach answers a different question:

| Approach                                        | Question                                                          | Typical target                | You mainly get                            |
| ----------------------------------------------- | ----------------------------------------------------------------- | ----------------------------- | ----------------------------------------- |
| **SAST** — Static Application Security Testing  | What’s risky **in our code**?                                     | Source / binaries             | Code-level findings (file, line, rule)    |
| **SCA** — Software Composition Analysis         | Are our **libraries / packages** vulnerable or license-risky?     | Packages / lockfiles / images | Vulnerable components, SBOM, license risk |
| **DAST** — Dynamic Application Security Testing | How does the **running** app respond to attack-like probes?       | Running web app / API         | Runtime alerts on exposed behavior        |
| **VA** — Vulnerability Assessment               | What weaknesses exist across systems — and **which matter most**? | Apps + infra + config         | Prioritized vulnerability inventory       |
achieve?             | Agreed live target            | Validated attack paths + impact evidence  |

> [!tip] How to remember
> - SAST / SCA → before or while you build (look at code & ingredients)
> - DAST / VA → against something that runs (or scanners over assets)
> - Pen test → humans prove real impact under rules
> - None of them replaces the others

---

## 2. Normal software testing (context) + test data

Security testing sits on top of ordinary testing ideas from the outline:

![[13/testing_kinds_and_levels.svg|566]]

| Kind               | Means                                                           |
| ------------------ | --------------------------------------------------------------- |
| **Functional**     | Does the feature do the right thing? (login works, order saves) |
| **Non-functional** | How well / how safe? (performance, reliability, **security**)   |

| Level | What you test |
| --- | --- |
| **Unit** | One small piece (function / class) in isolation |
| **Integration** | Pieces wired together (e.g. API + DB) |
| **System** | Whole app as one system |
| **UAT** | User Acceptance Testing — real users / business check it before go-live |

Security testing is mostly a **non-functional** concern, run at several of those levels (unit-ish SAST rules → system/API DAST → full pen test).

> [!warning] Test data — don’t casually use production
> - **Temptation**: real prod data so tests feel “real”
> - **Risk**: prod data on dev/test → breach / privacy failure
> - **Better**:
> 	1. Generate random data
> 	2. Alter production data (if you must start from real shape)

### Characteristics of useful test data

After you fake/mask data, it should still behave like a real DB:

| Need                          | Plain meaning                                                                                |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| **Referential integrity**     | Related rows still match — e.g. an order’s `customer_id` still points at a real customer row |
| **Statistical quality**       | Counts/patterns still look believable (not 3 users and 1 order if prod has millions)         |
| **Production representative** | Includes the weird real cases (empty carts, long names, rare statuses)                       |

### Altering production data

**Obfuscation/Masking**:
- Hide the real value but keep the field
- ex. replace citizen id with x

**Tokenization**:
- Swap for a unique stand-in that still represents the original
- ex. unique value that represents original value

**Sanitization**:
- Remove the sensitive field completely
- ex. delete entire citizen id

**Anonymization**:
- Strip info that can identify a person (PII)
- ex. remove any PII

---

## 3. SAST — Static Application Security Testing

### What it is

- Analyzes **source, bytecode, or binaries**
- **Does not run** the program
- White-box: can see internals (how data moves through code)
- Think: **automated security code review**

Runs early: IDE, pull request, CI — before deploy.

![[13/sast_scan_pipeline_example.svg|595]] ![[13/sast_ast_example.png|357]]
### How a scan works

1. **Parse** → often an AST (tree of the program)
2. **Data flow** → follow untrusted input through variables / calls
3. **Control flow** → branches / loops that reach dangerous ops
4. **Rules** → match known bad patterns / policies
5. **Report** → location, rule, severity, fix hint

### What it often finds

![[13/sast_common_findings_vulnerabilities.png|688]]

Also: weak crypto use, weak validation — depending on rules / language support.

### Example the deck walks through

```python
# Vulnerable — string concat into SQL
user_id = request.args["id"]
query = "SELECT * FROM users WHERE id = " + user_id
cursor.execute(query)

# Safer — parameterized query (data ≠ SQL text)
user_id = request.args["id"]
query = "SELECT * FROM users WHERE id = ?"
cursor.execute(query, (user_id,))
```

Analyzer story: **source** `request.args["id"]` → **flow** via concat → **sink** `cursor.execute(...)`.

### Strengths / limits

| Strengths ✅                    | Limits ⚠️                             |
| ------------------------------ | ------------------------------------- |
| Finds issues before deploy     | False positives (alert ≠ exploitable) |
| Repeatable in CI / PRs         | False negatives (misses real bugs)    |
| Points at file + line          | No real runtime / env behavior        |
| Helps coding standards / audit | Language & framework coverage varies  |
|                                | Hard on deep business-logic bugs      |

> [!warning] Treat SAST as evidence to investigate — not an automatic verdict.

### Tools used in SAST

![[13/sast_tools_overview.png]]

---

## 4. SCA — Software Composition Analysis

> [!info] Know what your software is made of
> SCA finds third-party / open-source components in your app, then checks their **security** and **license** risks.

### What SCA does (3 jobs)

| Job | Meaning |
| --- | --- |
| **Component inventory** | List libraries, packages, versions in the app |
| **Vulnerability matching** | Match those versions to known advisories / **CVEs** |
| **License & supply chain** | License obligations + (where supported) risky package signals |

Flow: **find packages → look them up in vuln databases → decide if you care**.

### Where SCA finds dependencies

![[13/sca_dependency_sources_manifests_lockfiles.png|704]]

| Source | Examples |
| --- | --- |
| Manifest files | `package.json`, `requirements.txt`, `pom.xml`, `Cargo.toml` |
| Lockfiles | `package-lock.json`, `poetry.lock`, `Pipfile.lock`, `Cargo.lock` |
| Artifacts & images | JAR/WAR, containers, installed packages, generated SBOMs |

> Prefer **resolved** versions (lockfiles / SBOM) over manifests alone.

### What is an SBOM?

**Software Bill of Materials** = structured inventory of components (the ingredient list SCA works from / produces).

| Common fields | Why it helps |
| --- | --- |
| Name, version, supplier | Know what ships |
| Unique IDs (e.g. PURL), dependency links | Find nested (transitive) libs |
| License metadata | Legal / policy checks |

- Formats: **SPDX**, **CycloneDX**
- When a new CVE is published → search the SBOM → check if that vulnerable package/version is in your app

### Understanding CVEs and vulnerability data

- This is the **data SCA matches against** in job 2.  
- Note: **Identification ≠ risk assessment.**

| Term | Full name | Role in SCA |
| --- | --- | --- |
| **CVE** | Common Vulnerabilities and Exposures | Public ID for a disclosed vuln (ex. CVE-2021-44228) |
| **CVSS** | Common Vulnerability Scoring System | Severity score — high score alone ≠ exploitable in *your* app |
| **Advisories** | OSV, NVD, GitHub, maintainer notices | Context + fixes SCA/tools pull from |

After SCA flags a CVE, still ask:

1. Is the affected **version** present?
2. Is it **exposed** in our app?
3. Is a **fix** available?

### SCA pipeline

![[13/sca_pipeline.png|770]]

### Case study: Log4Shell (CVE-2021-44228)

Why dependency visibility (SCA) matters:

![[13/sca_log4j_lesson.png|784]]

A component can be present without every app being equally exploitable.

### Examples of SCA tools

| Tool | Focus |
| --- | --- |
| OWASP Dependency-Check | Deps + publicly disclosed vulns |
| OSV-Scanner | Lockfiles / SBOMs / artifacts vs OSV data |
| OWASP Dependency-Track | Continuous SBOM-based analysis |
| Trivy | Deps, filesystems, container images |
| Snyk Open Source | Dep vulns + license analysis |
| GitHub Dependabot | Alerts + update PRs |

> [!tip] SCA takeaways
> - **Direct** dep = you list it yourself (`pom.xml` / `requirements.txt`)
> - **Transitive** dep = a library *you* use pulls in *another* library (you didn’t list it, but it still ships)
> - Both can be vulnerable — SCA must find nested ones too (Log4j was often transitive)
> - SBOMs make “are we affected?” answerable
> - Don’t rank only by CVSS score — also ask: is our version affected? is it reachable/exposed? is a fix available?
> - Continuous SCA complements SAST and DAST

---

## 5. DAST — Dynamic Application Security Testing

### What it is

- App is **running**
- Tool talks to it like a client (pages / APIs)
- **No source required** → black-box / outside view
- Sends normal + crafted requests; watches responses

### Scan workflow

![[13/dast_scan_pipeline_color_per_step.svg|632]]
### Discovery matters (coverage)

![[13/dast_discovery_methods.png|828]]

| Style | Idea |
| --- | --- |
| HTML crawler | Follows links/forms — weak on JS-heavy SPAs |
| Modern / browser spider | Sees JS navigation + API calls — needs real workflows & test data |
| API import | OpenAPI routes/params — needs auth + correct scope |

No discovery → no test of that surface.

### Passive vs active

| | Passive | Active |
| --- | --- | --- |
| Does | Watches traffic | Sends attack-like requests |
| Finds e.g. | Missing headers, cookie flags, info leaks | Injection, path traversal, bad input handling |
| Risk to target | Lower | Can change data / hurt availability → needs auth + safe scope |

### What it often finds

![[13/dast_common_findings.png]]

Many of these need **logged-in** scans and human confirmation.

### Example: reflected input

![[13/dast_reflected_xss_example.png]]

```http
GET /search?q=<script>alert(1)</script>
```

### Authenticated DAST

| Without login                          | With test accounts                 |
| -------------------------------------- | ---------------------------------- |
| Mostly public pages                    | Dashboards, account actions, admin |
| Looks “clean” but coverage is fake-low | Can test role boundaries           |

Use dedicated accounts; keep the scanner logged in; try anonymous / user / admin where it fits.

### Strengths / limits

| Strengths ✅                       | Limits ⚠️                                                 |
| --------------------------------- | --------------------------------------------------------- |
| Sees real deploy/config behavior  | Misses code paths it never hits                           |
| No source needed                  | Complex auth / workflows → blind spots                    |
| Good recurring scans on test envs | Business logic often needs humans                         |
| Feeds pen testing                 | False +/− ; active scans can break things if scoped badly |

### Tools named

![[13/dast_tools_overview.png|964]]

### ZAP (Zed Attack Proxy)

![[13/owasp_zap_proxy_flow.png|413]]

- Open-source web app security scanner / pen-test tool
- Was a major **OWASP** project; now with **Checkmarx**
- Also a **man-in-the-middle (MITM) proxy**

How the proxy works:

```text
Browser  →  ZAP  →  Web application
```

- All HTTP(S) traffic between your browser and the app goes **through ZAP**
- ZAP can **intercept** and **inspect** requests/responses
- You can **modify** a message, then forward it to the destination
- That’s how you manually probe for vulns (and how automated DAST spider/scan rides the same path)

### SAST vs DAST (deck point)

- Different bugs, different SDLC moments  
- SAST → early (code)  
- DAST → later (running system)  
- You want **both** for coverage

---

## 6. IAST — Interactive Application Security Testing

Hybrid idea:

| Like DAST | Like SAST |
| --- | --- |
| Watches a **running** app under real/test traffic | Sees **inside** the process (instrumented agent) |

- Agent/sensor in the app server  
- Observes requests + code execution + data flows  
- e.g. untrusted input reaching a SQL call → finding with **runtime context + code location**  
- Deck: integrate into **CI/CD**

---

## 7. Pen test — Penetration Testing

### What it is

**Authorized** simulated attack (“ethical hacking”) to:
- Find **weaknesses**  
- Check whether controls actually stop attacks  
- Recommend fixes  

Not “run a scanner and leave.” Humans form hypotheses, chain issues, judge business impact.

### Rules of Engagement (RoE) — before anything

| Area | Agree on |
| --- | --- |
| Permission & scope | Written auth; assets; dates; test accounts; exclusions |
| Safety | Rate limits; banned techniques; stop conditions; who to call |
| Data | Minimize sensitive access; protect evidence; delete test junk |

Scope / techniques / objectives — e.g. which hosts, which methods, how far to exploit.

### Pen test methodologies

| Style | Meaning | Example from the deck |
| --- | --- | --- |
| **Black-box** | No prior knowledge of the system | Has no login information |
| **White-box** | Full visibility into system details | Full login info including user and admin |
| **Grey-box** | Partial knowledge (balanced approach) | Only know user login |

### Who runs it

| Internal                   | External             | Both             |
| -------------------------- | -------------------- | ---------------- |
| Own team; can repeat often | 3rd party; less bias | Broader coverage |

### Process (deck)

1. **Pre-engagement** — scope, goals, targets  
2. **Reconnaissance** — gather info (assets, routes, roles, auth flows, headers/config)  
3. **Exploitation** — prove vulns  
4. **Post-exploitation** — how bad is impact  
5. **Report** — findings + remediation  

### A useful finding always has

| Part         | Content                                        |
| ------------ | ---------------------------------------------- |
| **Evidence**     | Asset, conditions, req/res, screenshots        |
| **Risk**         | Root cause, exploitability, impact             |
| **Fix & verify** | Concrete fix, owner, deadline, retest criteria |

### Tool families named

| Tool       | Role                     |
| ---------- | ------------------------ |
| **Nmap**       | Network scan             |
| **Wireshark**  | Protocol analysis        |
| **Metasploit** | Build/run exploits       |
| **Burp / ZAP** | Web vuln testing / proxy |

### DAST ≠ pen test

| DAST                                                    | Pen test                                                         |
| ------------------------------------------------------- | ---------------------------------------------------------------- |
| Automated probes during / after build, like other tests | Think like an attacker; usually when the system is “done enough” |
| App-focused scanner view                                | Needs broader system sense (network, OS, infra)                  |
| Overlap: modern DAST may “confirm” some exploits        | Still not full human chaining + business context + agreed impact |

> Running DAST alone ≠ a comprehensive pen test.

---

## 8. Vulnerability assessment (VA) vs the others

### What VA is

- Systematic **identify → analyze → prioritize** weaknesses  
- Routine discovery of potential issues  
- Uses scanners (often similar tooling to DAST) but **purpose differs**: inventory + ranking, not only “app probe”

| Step       | Do                                                     |
| ---------- | ------------------------------------------------------ |
| **Discover**   | Assets, services, versions, config, exposed interfaces |
| **Identify**   | Approved scanners, config review, manual checks        |
| **Prioritize** | Validate, exposure, business impact, urgency           |

### How they nest (deck diagram idea)

![[13/va_vs_pentest_security_assessment.png|752]]

### Same restaurant API, three lenses

![[13/dast_va_pentest_restaurant_api.png|753]]

| Method | Example on `/api/restaurants?id=…` | Output |
| --- | --- | --- |
| **DAST** | Probe `id`; response looks like SQLi | Potential app vuln alert |
| **VA** | App + deps + server + TLS findings ranked | Prioritized vuln report |
| **Pen test** | Safely prove injection → unauthorized access (synthetic data) | Evidence of exploitability + impact |

---

## 9. Across the SDLC (shift-left, don’t stop)

| Phase | Security activity |
| --- | --- |
| Design | Threat modeling |
| Code | Secure coding + SAST |
| Build | SAST + SCA in CI |
| Test | DAST + VA |
| Release | Pen test / release gates |
| Operate | Continuous VA |

- Find many issues **early** (shift-left)  
- Still test **deployed** behavior  
- Keep testing **after** release  
- DevSecOps: developers + security + ops share the risk work

---

## 10. Guides / frameworks + deck resources

| Guide | Link (from deck) |
| --- | --- |
| OSSTMM | https://www.isecom.org/research.html |
| PTES | http://www.pentest-standard.org/index.php/PTES_Technical_Guidelines |
| NIST SP 800-115 | https://csrc.nist.gov/publications/detail/sp/800-115/final |
| OWASP Web Security Testing Guide | https://owasp.org/www-project-web-security-testing-guide/ |
| OWASP Mobile Security Testing Guide | https://owasp.org/www-project-mobile-security-testing-guide/ |
| Mobile checklist (MASTG) | https://github.com/OWASP/mastg |

**SAST resources on the last slides:** CodeQL (+ GitHub secret scanning), SonarQube (standalone / IDE).

**DAST / practice:** [ZAP](https://www.zaproxy.org/) · practice app [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)

---

## Takeaways

- Pick the method by the **question** you need answered — not by which acronym sounds cooler.
- **Test data** is a security decision; prod dumps on shared test envs are a breach waiting to happen.
- **SAST** = code paths without running; **SCA** = ingredients + CVEs; **DAST** = outside probes on a live app; **IAST** = agent seeing both; **pen test** = authorized humans proving impact; **VA** = find and **rank** weaknesses.
- Scanner output ≠ exploit proof. Prioritize with exposure + business impact; retest after fixes.
- Use several layers across the SDLC; one scan never closes the topic.
)
