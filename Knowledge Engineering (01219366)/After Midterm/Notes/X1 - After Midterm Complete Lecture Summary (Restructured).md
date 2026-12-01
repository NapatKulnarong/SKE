> [!abstract] How this is organized
> **Not by lecture order alone.** After midterm KE is one pipeline: **say facts in FOL → infer with rules → encode OWL/SWRL → let a reasoner classify → validate data with SHACL**.
>
> Midterm ontology craft (classes, properties, Manchester, SPARQL, inferred hierarchy) stays in [[../../Before Midterm/Lectures/Pro Max|Pro Max]]. This **X1** covers **L8–L14** (+ Ex13 reasoning/debugging skills).
>
> Style matches SoftDevSec after-midterm X1: one place per idea, **🔑** high-yield, **⚠️** classic traps, cross-links to detailed notes.

🔑 **Meta-instruction:** every tool answers a **different question**. FOL ≠ OWL syntax; SWRL ≠ class ≡; reasoner classify ≠ SHACL validate; **OWA** means missing ≠ false.

---

## 📑 Index — Units & Topics

- **[[#0. The One Pipeline|UNIT 0 — THE SPINE]]**
- **[[#UNIT I — FIRST-ORDER LOGIC — _L8.1–8.2_|UNIT I — FOL]]** — _L8_
  - [[#1. Why FOL|§1 — Why FOL]]
  - [[#2. Building blocks|§2 — Terms, predicates, quantifiers]]
  - [[#3. NL → FOL & n-ary|§3 — NL → FOL, categories, n-ary]]
- **[[#UNIT II — LOGICAL INFERENCE — _L9_|UNIT II — INFERENCE]]** — _L9_
  - [[#4. Entailment & Horn|§4 — Entailment, Horn, Modus Ponens]]
  - [[#5. Forward vs backward chaining|§5 — Forward / backward chaining]]
  - [[#6. FOL inference extras|§6 — UI, unification, GMP]]
- **[[#UNIT III — SWRL — _L10_|UNIT III — SWRL]]** — _L10_
  - [[#7. Rules on top of OWL|§7 — What SWRL is / is not]]
  - [[#8. Writing & running rules|§8 — Protégé / Pellet habits]]
- **[[#UNIT IV — ONTOLOGY DESIGN PATTERNS — _L11_|UNIT IV — ODPs]]** — _L11_
  - [[#9. ODP families|§9 — Types of ODP]]
  - [[#10. N-ary & content patterns|§10 — N-ary, CPs, reuse]]
- **[[#UNIT V — DESIGN FOR REASONERS — _L12.1_|UNIT V — DESIGN]]** — _L12.1_
  - [[#11. Value partition & covering|§11 — Value partition, covering]]
  - [[#12. Defined classes, complement, role chains|§12 — ≡, complement, chains]]
- **[[#UNIT VI — REASONING & DEBUGGING — _L12.2 + Ex13_|UNIT VI — REASONING]]** — _L12.2 / Ex13_
  - [[#13. What the reasoner does|§13 — Classify, consistency]]
  - [[#14. Inconsistency patterns|§14 — Class vs instance errors]]
  - [[#15. Defined classes & OWA (NoBeef)|§15 — ≡ checks + OWA]]
- **[[#UNIT VII — SHACL — _L14_|UNIT VII — SHACL]]** — _L14_
  - [[#16. Shapes vs ontology|§16 — Validate ≠ classify]]
  - [[#17. Core constraints|§17 — Targets, paths, constraints]]
- **[[#UNIT VIII — EXAM KIT|UNIT VIII — EXAM KIT]]**
  - [[#18. High-yield confusions|§18 — Confusions]]
  - [[#19. One-line recalls|§19 — One-liners]]
  - [[#20. Short drill|§20 — Drill]]
  - [[#📍 Reverse Index|📍 Reverse Index]] · [[#🎯 Revision Order|🎯 Revision Order]]

---

## 0. The One Pipeline

```svg-prompt
TITLE: ke_after_midterm_pipeline
LAYOUT: horizontal 6 stages with arrows
STAGES:
  1 Knowledge in English / domain
  2 FOL (predicates, ∀∃, rules)
  3 OWL ontology (classes, props, ≡/⊑)
  4 SWRL rules (IF body THEN head)
  5 Reasoner (classify + consistency)
  6 SHACL (validate instance data)
CAPTION: each stage fails differently — wrong FOL ≠ inconsistent OWL ≠ SHACL violation
SIZE: ~960x220
```

🔑 **Three laws of this half**

1. **Open World (OWA):** not asserted ≠ proven false. Especially kills naive `not (P some C)` classification (e.g. NoBeef).
2. **Primitive ⊑ vs defined ≡:** only **≡** (necessary **and** sufficient) pulls individuals into a named class by matching fillers.
3. **Reasoner ≠ validator:** OWL/SWRL **infer**; SHACL **checks** shapes and reports violations — it does not “fix” the ontology for you.

Explicit “does not replace” lines:
- FOL vocabulary ≠ Manchester syntax (same ideas, different exam surface)
- SWRL ≠ replacing all class definitions (use ≡ when it’s a definition)
- Property chain ≠ SWRL (chains are OWL axioms; rules are IF–THEN)
- Disjoint ≠ covering (partition needs both)
- Functional ≠ InverseFunctional
- `hasFilling` cheese ≠ `hasCheese` (property identity matters — Ex3)

---

# UNIT I — FIRST-ORDER LOGIC — _L8.1–8.2_

_Detail notes: [[8.1 - First-Order Logic (FOL)|8.1]] · [[8.2 - First-Order Logic II - Natural Language → FOL|8.2]]_

## 1. Why FOL

**Propositional logic** can’t reuse one rule across many individuals (“every human is mortal” once).

**FOL** adds:
- **Constants** — `tom`, `buddy`
- **Variables** — `x`, `y`
- **Functions** — `fatherOf(x)` (term that denotes an object)
- **Predicates** — `Human(x)`, `Loves(x,y)` (true/false)
- **Quantifiers** — `∀`, `∃`

Ontology link (midterm → here): **class ≈ unary predicate**, **property ≈ binary (or n-ary via reification)**.

## 2. Building blocks

| Piece | Role | Example |
| --- | --- | --- |
| Term | Names an **object** | `tom`, `x`, `motherOf(x)` |
| Atomic sentence | Predicate on terms | `Cat(tom)`, `Owns(tom, buddy)` |
| Connectives | Build complex sentences | `∧ ∨ → ¬ ↔` |
| Quantifiers | Talk about **all / some** | `∀x Human(x) → Mortal(x)` |

⚠️ **Argument order matters:** `Loves(tom, mary)` ≠ `Loves(mary, tom)`.

⚠️ **Function ≠ predicate:** `fatherOf(x)` is a **term**; `Father(x,y)` is a **sentence**.

**Model / interpretation:** map symbols → domain objects/relations; a **model** makes the KB true.

## 3. NL → FOL & n-ary

Quick map (from 8.2):

| English habit | FOL habit |
| --- | --- |
| Noun category | Unary predicate **or** reified type object |
| Verb / relation | Predicate |
| “Every / all / a (generic)” | often `∀` + `→` |
| “Some / a (particular)” | often `∃` + `∧` |

**N-ary problem:** `PresidentOf(tom, jj, bkk)` as one fat predicate can’t share structure. **Reify** the situation/event (appointment / role holding) — same idea as OWL **n-ary ODP** (L11) and Ex1 `RecipeItem`.

> [!tip] Exam hinge for “Tom sells a car”
> Decide whether you need an **event** individual (sale) vs a simple binary `Sells(tom, car1)`.

---

# UNIT II — LOGICAL INFERENCE — _L9_

_Detail: [[9 - Logical Inference (FOL) — Modus Ponens & Chaining|9]]_

## 4. Entailment & Horn

- **Entailment:** KB ⊨ α means α is true in **every** model of KB.
- **Inference:** algorithm that tries to derive α (sound / complete questions matter).

**Horn / definite clauses** — rules with ≤1 positive literal; engine-friendly.

**Modus Ponens:** from `α` and `α → β` infer `β`.  
**Generalized MP (GMP):** FOL version with **unification** (substitutions that make atoms match).

## 5. Forward vs backward chaining

| | Forward | Backward |
| --- | --- | --- |
| Direction | Facts → fire rules → more facts | Goal → subgoals → match facts |
| Good for | Derive what’s true / SWRL-style materialize | Prove a specific query |
| Risk | Can explode with many facts | Search tree; need care with loops |

SWRL engines (e.g. Pellet) behave like **forward** materialization of rule heads onto the ontology.

## 6. FOL inference extras

- **Universal Instantiation (UI):** from `∀x P(x)` get `P(a)` for a ground `a`.
- **Unification:** find θ such that `P(x)` and `P(a)` match.
- **Functions + propositionalization:** naive grounding can be infinite (function nesting) — Herbrand / depth limits (know the **idea**, not a coding exam).

---

# UNIT III — SWRL — _L10_

_Detail: [[10 - Ontology and Inference Rules (SWRL)|10]]_

## 7. Rules on top of OWL

**SWRL** = Semantic Web Rule Language: **Horn-like** rules over OWL predicates.

```text
IF  body atoms (∧)
THEN head atoms
```

Example shape:

```text
Person(?x) ∧ hasAge(?x, ?a) ∧ swrlb:greaterThan(?a, 100) → LongLivedPerson(?x)
```

🔑 **Use SWRL when** the knowledge is naturally “if these relations hold, assert that” and is awkward as a single class ≡.  
🔑 **Use class ≡ when** you want the reasoner to **classify** by definition (sandwich types in Ex3).

## 8. Writing & running rules

Practical deck habits:
- Enable a reasoner that supports SWRL (**Pellet** commonly).
- Variables `?x`; same variable = same individual.
- Built-ins (`swrlb:…`) for arithmetic/string compares.
- After infer: check **inferred** property assertions / types (UI can hide them).
- Chains of family relations often need **intermediate** rules (elder sibling before uncle, etc.).

⚠️ SWRL typically **doesn’t do** arbitrary negation-as-failure / closed-world “else” like a programming `if`.

---

# UNIT IV — ONTOLOGY DESIGN PATTERNS — _L11_

_Detail: [[11 - Ontology Design Patterns|11]]_

## 9. ODP families

| Family | Job |
| --- | --- |
| **Presentation** | Naming, annotations |
| **Structural / Logical** | How to shape OWL (n-ary → class, etc.) |
| **Architectural** | Modular organization |
| **Reasoning** | Patterns that enable useful inferences |
| **Correspondence** | Align / re-engineer |
| **Lexico-syntactic** | Language ↔ pattern hints |
| **Content (CP)** | Domain mini-ontologies with competency questions |

## 10. N-ary & content patterns

**N-ary relation → OWL:** introduce a **connector class** (situation / `RecipeItem` / award holding) + properties to participants — don’t fake multi-args as many binary edges without the link individual.

**Content ODP reuse:** match **intent / competency questions** → select CP → specialize locally (music / award exercises in the deck).

```svg-prompt
TITLE: nary_relation_reification
LAYOUT: left "forbidden fat edge A—R—B—C"; right "A,B,C each linked to Situation/R node"
LABEL: RecipeItem / AwardHolding / PersonRole
SIZE: ~720x260
```

---

# UNIT V — DESIGN FOR REASONERS — _L12.1_

_Detail: [[12.1 - More on designing ontology|12.1]]_

## 11. Value partition & covering

**Value partition:** quality split into disjoint values (e.g. spiciness: mild/medium/hot).

- **Disjoint:** values don’t overlap.
- **Covering axiom:** parent ≡ union of children (every spiciness is one of them).

⚠️ Disjoint alone ≠ partition; covering alone ≠ disjoint.

## 12. Defined classes, complement, role chains

| Tool | Meaning |
| --- | --- |
| **Primitive** `⊑` | Necessary conditions only — reasoner won’t auto-classify into it |
| **Defined** `≡` | Necessary **and** sufficient — matching individuals get the type |
| **Complement** `not C` | Everything outside C (still OWA-sensitive when used with properties) |
| **Property chain** | `hasFilling ∘ hasSpiciness → hasSpiciness` style — propagate along paths |

Pizza/burger labs: spicy via topping class vs nested restriction; `NoMeat…` needs more than “I didn’t assert meat.”

---

# UNIT VI — REASONING & DEBUGGING — _L12.2 + Ex13_

_Detail: [[12.2 - Ontology Reasoning|12.2]] · Exercises [[../Exercises/13 - Exercise 2|Ex2]] · [[../Exercises/13 - Exercise 3|Ex3]]_

## 13. What the reasoner does

- **Classify** — place classes/individuals under defined classes
- **Consistency** — detect impossible classes / individuals
- **Infer** property values (via chains, inverses, SWRL, characteristics)

**Inconsistent class:** cannot have any instance (e.g. subclass of two disjoint parents).

## 14. Inconsistency patterns

| Level | Typical cause | Example (Ex2 flavor) |
| --- | --- | --- |
| **Class** | Unsatisfiable ≡ / ⊑ clash | Wrong domain forces class into disjoint sibling |
| **Instance** | Facts break axioms | Functional `hasTaste` + two tastes; `hasCheese` ← Sauce |

Other Ex2 hits to remember:
- Range/domain violations
- Cardinality (`exactly 1 Pork` but 2 pork fillers)
- Asserted type that fails its ≡ (Power without Nut)
- Dual types that can’t both hold given facts

## 15. Defined classes & OWA (NoBeef)

Ex3-style checklist for each individual:

1. Count fillers **by class** (Leaf vs Vegetable vs Meat vs Beef…).
2. Only the **named property** counts (`hasCheese` ≠ cheese via `hasFilling`).
3. For each defined class, every conjunct must hold (🟢/🔴 tables).
4. **`not (hasFilling some Beef)`:** no beef on the sheet ≠ reasoner NoBeef under **OWA**.

> [!note] Do **not** answer `NoBeefSandwich` as inferred (usual OWL)
> Need negation assertion or closure (`hasFilling only {…}`). Paper “looks beef-free” ≠ classified. See Ex3 callouts.

```svg-prompt
TITLE: owa_missing_vs_negated
LAYOUT: two panels
LEFT: no beef triple → "?" (unknown)
RIGHT: NegativePropertyAssertion or closure → proven not beef → NoBeef fires
SIZE: ~780x240
```

---

# UNIT VII — SHACL — _L14_

_Detail: [[14 - SHACL Core (Ontology Validation)|14]]_

## 16. Shapes vs ontology

| | OWL reasoner | SHACL |
| --- | --- | --- |
| Question | What follows? Is it consistent? | Does data obey shapes? |
| Failure | Unsatisfiable / inconsistent | Validation report (violations) |
| Repairs data? | No | No — **report only** |

## 17. Core constraints

- **Node shape** vs **property shape**; **focus node** vs **value node**
- **Targets:** `targetClass`, `targetNode`, `targetSubjectsOf`, …
- **Paths:** predicate or deeper path
- Families: cardinality · datatype · class · nodeKind · min/max inclusive · pattern · `in` / `hasValue` · property pair (`equals`, `lessThan`) · logical (`and`/`or`/`not`) · severity

⚠️ **Severity trap:** `sh:Warning` still appears in the report — know what your tooling treats as fail.

---

# UNIT VIII — EXAM KIT

## 18. High-yield confusions

| Don’t confuse | Remember |
| --- | --- |
| `⊑` vs `≡` | Only ≡ auto-classifies by definition |
| `some` vs `only` | `only` allows **zero** fillers |
| Functional vs InverseFunctional | At most one filler vs at most one subject |
| OWA vs CWA | Missing ≠ false |
| SWRL vs ≡ | Rules assert; definitions classify |
| Chain vs transitive | Chain composes **different** properties |
| OWL infer vs SHACL validate | Different failure modes |
| `hasFilling` vs `hasCheese` | Property name is part of the meaning |
| Disjoint vs covering | Partition needs both |
| FOL function vs predicate | Term vs sentence |

## 19. One-line recalls

- **FOL** — objects + predicates + ∀/∃.
- **Horn / MP** — rule-friendly inference; SWRL lives here.
- **Forward chaining** — data driven; **backward** — goal driven.
- **ODP** — reusable modeling solution (n-ary!).
- **Value partition** — disjoint + covering.
- **Reasoner** — classify + consistency (+ SWRL if enabled).
- **OWA** — “not listed” ≠ “not true.”
- **SHACL** — shapes graph checks data graph; doesn’t repair.

## 20. Short drill

1. Why won’t a reasoner put `mixvegsandwich` in `NoBeefSandwich` with only positive veg fillings?
2. `HealthySandwich ≡ … max 1 Pork …` and individual has `roast_pork` and `braised_pork`. What happens?
3. When do you reify instead of one n-ary predicate?
4. Name one thing SHACL can flag that “consistent OWL” might still allow.
5. Translate: “Every student who passes KE is happy” into FOL shape (predicates of your choice).

<details>
<summary>Answers</summary>

1. **OWA** — missing beef ≠ `not (hasFilling some Beef)` without closure/negation.
2. **Instance inconsistency** (or fails ≡) — two Pork fillers vs max 1.
3. When the relation needs an **identity** (time, role, quantity, participants) shared across links — ODP n-ary / event.
4. e.g. missing required property, wrong datatype, cardinality, regex — closed-ish constraints on data.
5. `∀x (Student(x) ∧ Passes(x, KE) → Happy(x))` (or equivalent).

</details>

---

## 📍 Reverse Index

| Lecture / artifact | Go to |
| --- | --- |
| L8.1 FOL | §1–2 · [[8.1 - First-Order Logic (FOL)\|8.1]] |
| L8.2 NL→FOL | §3 · [[8.2 - First-Order Logic II - Natural Language → FOL\|8.2]] |
| L9 Inference | §4–6 · [[9 - Logical Inference (FOL) — Modus Ponens & Chaining\|9]] |
| L10 SWRL | §7–8 · [[10 - Ontology and Inference Rules (SWRL)\|10]] |
| L11 ODP | §9–10 · [[11 - Ontology Design Patterns\|11]] |
| L12.1 Design | §11–12 · [[12.1 - More on designing ontology\|12.1]] |
| L12.2 Reasoning | §13–14 · [[12.2 - Ontology Reasoning\|12.2]] |
| Ex13.2 errors | §14 · [[../Exercises/13 - Exercise 2\|Ex2]] |
| Ex13.3 inferred | §15 · [[../Exercises/13 - Exercise 3\|Ex3]] |
| L14 SHACL | §16–17 · [[14 - SHACL Core (Ontology Validation)\|14]] |
| Midterm OWL/SPARQL | [[../../Before Midterm/Lectures/Pro Max\|Pro Max]] |

---

## 🎯 Revision Order

1. §0 pipeline + three laws  
2. FOL §1–3 (one NL→FOL page)  
3. Inference §4–5 (Horn, FC/BC) + SWRL §7–8  
4. Design §11–12 + ODP n-ary §10  
5. Reasoning §13–15 with Ex2/Ex3 tables open  
6. SHACL §16–17 cheat sheet in [[14 - SHACL Core (Ontology Validation)|14]]  
7. Exam kit §18–20  

> [!todo] Optional SVG assets
> Save under `After Midterm/Assets/X1/` when drawn: `ke_after_midterm_pipeline.svg`, `nary_relation_reification.svg`, `owa_missing_vs_negated.svg`.
