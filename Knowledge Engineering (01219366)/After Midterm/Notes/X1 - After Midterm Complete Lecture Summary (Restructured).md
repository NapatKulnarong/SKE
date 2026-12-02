# X1 — After Midterm Complete Lecture Summary

**Course:** 01219366 Knowledge Engineering · **Scope:** L8.1–L14 (after midterm)  
**Use:** one-go revision note (lecture order). Midterm OWL craft → [[../../Before Midterm/Lectures/Pro Max|Pro Max]]. Final 6-Q kit → [[X2 - Final Exam Kit (6 Questions)|X2]].

> :LiLightbulb: **Three laws for the whole half** — (1) **OWA:** not asserted ≠ proven false. (2) Only **`≡` (defined)** auto-classifies individuals. (3) **Reasoner infers / checks consistency**; **SHACL validates data** — neither repairs your graph.

**Pipeline (mental model):** English/domain → FOL → OWL (+ SWRL) → reasoner classify → SHACL validate.

---

## 📑 Index

- [[#8.1 First-Order Logic (FOL)]]
- [[#8.2 FOL II — Natural language → FOL]]
- [[#9 Logical inference (FOL)]]
- [[#10 Ontology and inference rules (SWRL)]]
- [[#11 Ontology Design Patterns]]
- [[#12.1 More on designing ontology]]
- [[#12.2 Ontology reasoning (debugging)]]
- [[#14 SHACL Core (validation)]]
- [[#Exam kit]]

---

## 8.1 First-Order Logic (FOL)

_Detail note: [[8.1 - First-Order Logic (FOL)|8.1]]_

### Why FOL

Propositional logic treats each statement as one block — you cannot write “all cats are mammals” once and reuse it. FOL adds **objects**, **relations**, and **quantifiers**.

| Want | FOL element | Example |
| --- | --- | --- |
| Particular object | Constant | `Alex`, `Buddy` |
| “Any …” | Variable | `x`, `y` |
| Object without naming it | Function | `ColorOf(Buddy)` |
| Property | Unary predicate | `Dog(Buddy)` |
| Relationship | Binary / n-ary predicate | `Owns(Alex, Buddy)` |

**Ontology map:** constant ≈ **instance** · unary predicate ≈ **class** · binary predicate ≈ **property**.

### Terms vs predicates

| | **Term** | **Predicate** |
| --- | --- | --- |
| Is | Object (or names one) | True / False sentence |
| Kinds | Constant, variable, function | Unary, n-ary |
| English | Noun / NP | Verb / VP |

> :LiLightbulb: **Function ≠ predicate** — `fatherOf(x)` returns an **object** (term). `Father(x,y)` is a **sentence** (T/F). Connectives join sentences, not functions.

> :LiLightbulb: **Argument order matters** — `FatherOf(John,Tom)` ≠ `FatherOf(Tom,John)`. Define the reading once and stick to it.

**Quick classify:** does it return an object/value → term/function; true/false → predicate.

| Expression | Kind |
| --- | --- |
| `Steve`, `Mary` | Constant |
| `Shape(box)`, `Subtract(14,2)`, `MotherOf(FatherOf(Steve))` | Function |
| `Father(John,Tom)`, `Round(balloon)` | Predicate |

**Illegal patterns:** predicate as argument of predicate/function; function used as a whole sentence with `→`.

### Syntax, models, quantifiers

- **Atomic sentence:** predicate + terms, e.g. `Brother(Richard,John)`.
- **Connectives:** `¬ ∧ ∨ → ↔` (precedence: ¬ highest … ↔ lowest).
- **Model / interpretation:** maps symbols → domain objects/relations; a model makes the KB true.
- **`∀x P`:** true for **every** object. **`∃x P`:** true for **at least one**.

> :LiLightbulb: **Pairing rule** — **`∀` with `→`**, **`∃` with `∧`**.  
> All dogs bark: `∀x Dog(x) → Bark(x)` — **not** `∀x Dog(x) ∧ Bark(x)` (that says everything is a barking dog).  
> Some dogs are cute: `∃x Dog(x) ∧ Cute(x)` — **not** `∃x Dog(x) → Cute(x)` (true for any non-dog).

**Negation push (flip quantifier):**

| | |
| --- | --- |
| `¬∃x P` | `≡ ∀x ¬P` |
| `¬∀x P` | `≡ ∃x ¬P` |
| `¬(A → B)` | `≡ A ∧ ¬B` |

> :LiLightbulb: **“No bird flies” ≠ “Not all birds fly”** — `∀x Bird(x) → ¬Fly(x)` vs `∃x Bird(x) ∧ ¬Fly(x)`.

**Nested quantifiers:** same type → order free; **different types → order matters**.

| FOL | Reading |
| --- | --- |
| `∀x ∃y Loves(x,y)` | Everyone loves **someone** (can differ) |
| `∃y ∀x Loves(x,y)` | **One** person loved by everyone (stronger) |

### Equality & ontology assumptions

- `=` = same object; use `≠` when counting distinct people.
- “Richard’s brothers are John and Geoffrey” needs: both brothers, John≠Geoffrey, **and** ∀x Brother(x,Richard) → (x=John ∨ x=Geoffrey).

| Assumption | Meaning | Ontology? |
| --- | --- | --- |
| Unique-name | Different constants = different objects | **Not** assumed |
| Closed-world | Unknown atomic = false | **Not** — use **OWA** |
| Domain closure | Only named objects exist | **Not** assumed |

> :LiLightbulb: Ontology uses **open world**: unknown is **not** false; different IRIs **may** be same individual unless `differentFrom` / UNA asserted.

---

## 8.2 FOL II — Natural language → FOL

_Detail: [[8.2 - First-Order Logic II - Natural Language → FOL|8.2]]_

### Subject / predicate → FOL

English subject/object → **terms**; English verb → **predicate**.

| English | FOL |
| --- | --- |
| Tom sells his car | `Sell(Tom, HisCar)` (if that car is named) |
| Tom sells **a** car | `∃x Car(x) ∧ Sell(Tom,x)` |
| Alex owns dog Buddy | `OwnerOf(Alex,Buddy) ∧ Dog(Buddy)` |

### Categories: unary vs reified

| Style | Example | Flexibility |
| --- | --- | --- |
| **A** Unary class-like | `FrenchRestaurant(GR)` | New type → change schema |
| **B** Reify category | `ISA(GR, FrenchRestaurant)`, `AKO(FrenchRestaurant, Restaurant)` | Categories as objects; add types as instances |

> :LiLightbulb: **`Sell(Tom, Car)` is wrong** for “a car” — `Car` would name one fixed object. Use `∃x Car(x) ∧ Sell(Tom,x)` (or ISA form).

### N-ary → event reification

Fat predicates with changing arity (`PresidentOf(Tom,JJ)` vs with branch/dates) don’t share structure, and separate binaries **don’t bind** the roles to one event.

**Fix:** introduce event `w`:

```text
∃w ISA(w, PresidentOf) ∧ isPresident(w,Tom) ∧ ofCompany(w,JJ) ∧ …
```

Same idea later as OWL **n-ary ODP** / `RecipeItem` / `AwardReceipt` / `PositionEvent`.

### English connectives & quantifier traps

| English | Logic |
| --- | --- |
| and / but / however | `∧` |
| or | `∨` |
| either…or (not both) | XOR |
| if…then | `→` |
| neither…nor | `¬A ∧ ¬B` |

> :LiLightbulb: **“Someone / a” in a rule often means `∀` + `→`**, not `∃`.  
> “If someone is 18, he can vote” → `∀x (Age18(x) → CanVote(x))`.  
> “A ladybug is an insect” → `∀x (Ladybug(x) → Insect(x))`.

| Pattern | FOL |
| --- | --- |
| There exists a student | `∃x Student(x)` |
| There is a clever student | `∃x Student(x) ∧ Clever(x)` |
| All students are clever | `∀x Student(x) → Clever(x)` |
| Sam has no brother | `¬∃x Person(x) ∧ brotherOf(x,Sam)` |

---

## 9 Logical inference (FOL)

_Detail: [[9 - Logical Inference (FOL) — Modus Ponens & Chaining|9]]_

### Entailment & procedure quality

| Term | Meaning |
| --- | --- |
| **Entailment** `KB ⊨ α` | α true in **every** model of KB |
| **Inference** `KB ⊢ α` | Procedure derives α |
| **Sound** | derived ⇒ entailed |
| **Complete** | entailed ⇒ derived |

Declarative agent: **TELL** facts/rules, **ASK** what follows (vs hard-coded procedural agent).

### Normal forms (exam classify)

| Form | Shape | Used by |
| --- | --- | --- |
| **CNF** | AND of ORs | Resolution |
| **DNF** | OR of ANDs | — |
| **Horn** | ≤ **1** positive literal per clause | MP, FC/BC, SWRL-like |

**Definite clause** = **exactly** 1 positive (⊂ Horn). Goal clause = 0 positives. Fact = single positive unit.

| Horn CNF | Reading |
| --- | --- |
| `¬A ∨ ¬B ∨ C` | `(A ∧ B) → C` |
| `C` | Fact |
| `¬A ∨ ¬B` | `(A ∧ B) → False` |

### Inference rules you’ll name

- **Modus Ponens:** α, α→β ⊢ β.  
- **And-Elim / And-Intro.**  
- **Resolution:** α∨β, ¬β∨γ ⊢ α∨γ (CNF world).  
- **Universal Instantiation (UI):** from `∀x P(x)` get `P(a)` for ground `a`.  
- **Unification:** find θ so two atoms match; watch **name clash** → standardize apart; prefer **MGU**.  
- **Generalized MP (GMP):** FOL MP with unification on all premises.

> :LiLightbulb: **MP / FC / BC are complete for Horn KBs** (not for arbitrary FOL). FOL entailment is **semidecidable** (may loop forever saying “no”).

### Forward vs backward chaining

| | **Forward (FC)** | **Backward (BC)** |
| --- | --- | --- |
| Start | Known facts | Query / goal |
| Step | Fire rules whose premises hold → add head | Reduce goal to subgoals via rules |
| Style | Data-driven | Goal-directed |
| Risk | Many irrelevant facts | Search / loops |

**Classic FC sketch:** facts `A`,`B`; rules `A∧B→L`, `B∧L→M`, `L∧M→P`, `P→Q` ⇒ derive `L,M,P,Q`.

**Crime example (remember the chain):** Weapon from Missile; Sells(West,M1,Nono); Hostile(Nono); then Criminal(West).

**With function symbols:** infinite ground terms → Herbrand: search by depth (constants, then one `FatherOf` wrap, …) and stop when proved.

---

## 10 Ontology and inference rules (SWRL)

_Detail: [[10 - Ontology and Inference Rules (SWRL)|10]]_

### What SWRL is

**SWRL** = Semantic Web Rule Language — Horn-like rules over **OWL** classes, properties, individuals.

```text
body atoms (^)  ->  head atoms
```

Example: `Animal(?x) ^ has_production(?x, Fetus) -> Mammal(?x)`.

| Purpose | Example |
| --- | --- |
| New **relation** | sibling + male → brother; parent + brother → uncle |
| **Classification** | age > 100 → longlivedperson; hasPower Flight → flyer |

> :LiLightbulb: **Use `≡` when “matching this description means you *are* that class.”** Use **SWRL** when “if these triples hold, assert that” (multi-hop kinship, numeric compares) — and the target class/property **must already exist**.

### Protégé habits (this course)

1. Reasoner = **Pellet** (SWRL).  
2. Register ontology **prefix** (e.g. `mcu:`) before rules.  
3. Literals: gender often needs `"Male"^^rdf:PlainLiteral`.  
4. Materialize: **OWL+SWRL→Drools → Run Drools → Drools→OWL**, or stop/start Pellet.  
5. Normal SPARQL misses inferred triples → **SNAP SPARQL** (or look at inferred UI).

> :LiLightbulb: **Chain simple rules.** Elder brother needs: sibling symmetry → brother → age compare. One-way `hasSibling` Thor→Loki alone won’t put elderBrother on Loki.

**Built-ins:** `swrlb:greaterThan` / `lessThan` / `equal`; strings `matches` / `contains`.

> :LiLightbulb: **No NAF / “not hasCar”.** Under OWA, write what something **has**, not what it lacks.

**MCU relation pattern (remember shapes):**

| Head | Body idea |
| --- | --- |
| hasElderBrother | hasBrother + ages + `greaterThan` on other’s age |
| hasTwin | hasSibling + equal ages |
| hasUncle / Aunt | hasParent + hasBrother / hasSister |
| hasGrandFather | hasParent + hasFather (or parent² + man) |
| hasNephew / Niece | hasSibling + hasChild + gender |

---

## 11 Ontology Design Patterns

_Detail: [[11 - Ontology Design Patterns|11]]_

### What / families

**ODP** = reusable successful solution to a **recurrent** ontology design problem.

| Family | Job |
| --- | --- |
| **Presentation** | Naming, `rdfs:label` / `comment` (no inference effect) |
| **Structural — Logical** | How to say it in OWL (macros, **n-ary → situation**) |
| **Structural — Architectural** | Overall modular shape |
| **Reasoning** | Steer classification / inheritance goals |
| **Correspondence** | Alignment (equiv/contain/overlap) or re-engineering |
| **Content (CP)** | Small domain building blocks (≈2–10 classes) |
| **Lexico-syntactic** | NL cues ↔ patterns (“X is a kind of Y”) |

> :LiLightbulb: **Logical ODP = verb-like “how to encode”.** **Content CP = noun-like “which domain brick”** (instantiates a Logical ODP).

### N-ary relation (must-know)

OWL properties are binary. For “Chad played drums in RHCP on Stadium Arcadium during …” create **`PlaySituation`** (or AwardReceipt / RecipeItem) + roles:

`personPlaying`, `playRole`, `inBand`, `forAlbum`, `recordingTime`.

Separate binaries without the situation **don’t** tie the arguments together.

### Content CP reuse

**Catalogue cares about:** Intent, **Competency questions**, scenarios, elements, consequences…

**Operations:** Import (don’t modify imported) · Specialize · Generalize · Compose · Expand.

| Intent match | Action |
| --- | --- |
| Precise / redundant | **Import** |
| Broader | Import + **specialize** |
| Narrower | **Generalize** |
| Partial | Partition + **compose** several CPs |

**Music sketch:** song/recording → Information Realization; who played a role in a period → Time Indexed Person Role; add `Band`, `memberOf`, specialize `MusicianRole`.

**Award exercise:** each table row → one **`AwardReceipt`** (n-ary); SPARQL filters on work / person / category / award+category.

> :LiLightbulb: Ontology should cover **all and only** conceptualizations needed for its **competency questions**.

---

## 12.1 More on designing ontology

_Detail: [[12.1 - More on designing ontology|12.1]]_

### Value partition + covering

**Value partition** = design pattern (not a built-in): exhaustive value classes.

1. Create partition class (e.g. `SpicinessValuePartition`)  
2. Options as subclasses (Mild, Medium, Hot)  
3. Make options **disjoint**  
4. **Covering:** `Partition ≡ Hot or Medium or Mild` (Equivalent To)

| Alone | Means |
| --- | --- |
| Disjoint | At most one |
| Covering | At least one |
| **Both** | Exactly one (true partition) |

Without covering, something can be “in the partition” but in **none** of the options.

### Defined classes, spicy pizza, complement

| | **Primitive `⊑`** | **Defined `≡`** |
| --- | --- | --- |
| Conditions | Necessary only | Necessary **and** sufficient |
| Reasoner | Won’t pull individuals in by matching alone | **Will** classify matching individuals |

**SpicyPizza — two paths:**

- Via `SpicyTopping ≡ hasSpiciness some Hot`, then pizza with `hasTopping some SpicyTopping`.  
- Nested: `Pizza and (hasTopping some (PizzaTopping and (hasSpiciness some Hot)))`.

**Complement (NoMeatBurger):** subclass Burger, disjoint MeatBurger, add `not MeatBurger`, convert to defined.

> :LiLightbulb: **Complement + OWA** — never asserting MeatBurger ≠ proven `not MeatBurger`. Same for Entity/`isEdible`: need `false` or axioms that force negation. Ex3 **NoBeef** is the same trap.

### Role / property chains

**Transitivity** = same property along a path. **Different** properties → **chain**:

```text
hasFilling o hasSpiciness  ⊑  hasSpiciness
```

(Protégé: SuperProperty Of (Chain) on `hasSpiciness`.)

Then AsianBurger with Chili filling that is Hot gets `hasSpiciness Hot` and can match `SpicyBurger` without asserting spiciness on the burger.

> :LiLightbulb: Put quality on **ingredients**, lift with **chain + defined class** — don’t hand-tag every dish.

---

## 12.2 Ontology reasoning (debugging)

_Detail: [[12.2 - Ontology Reasoning|12.2]] · Exercises Ex2 / Ex3_

### What the reasoner does

- Deduce new knowledge  
- Test subclass relations / build **inferred** hierarchy  
- Consistency: can this class have any instances?  
- Infer property values (inverses, characteristics, chains, SWRL)

**Unsatisfiable class** → red / under **`Nothing`** in inferred hierarchy.

### Protégé debug steps

1. Open inferred class hierarchy view  
2. **Start reasoner**  
3. Inspect red / Nothing  
4. Explain → fix axiom or assertion → re-run

### Inconsistency patterns

**Source 1 — disjoint parents:** `A ⊥ B`, `C ⊑ A`, `C ⊑ B` ⇒ C empty. Fix: drop disjoint or revise C.

**Source 2 — domain conflict:** `hasTopping` Domain Pizza; IceCream ⊥ Pizza but uses `hasTopping` ⇒ IceCream unsatisfiable. Fix: revise domain / restriction / disjoint (know side-effects).

| Level | Symptom | Causes (deck list) |
| --- | --- | --- |
| **Class** | Under Nothing | Disjoint supers; domain clash; range clash; restriction vs parent; functional OP to two disjoint classes |
| **Instance** | Error on individual | In two disjoints; domain/range clash; **functional** with two fillers/objects; violates restrictions |

### Ex2 / Ex3 exam skills (after midterm exercises)

**Debug hunt (Ex2):** functional two tastes · wrong domain (`hasTaste` on vegetable) · wrong range (cheese/sauce mix-ups) · fails printed `≡` counts · dual types.

**Inferred instances (Ex3):**

1. Count fillers **by class**.  
2. Only the **named** property counts (`hasFilling` cheese ≠ `hasCheese`).  
3. Every conjunct of a defined class must hold.  
4. Don’t list OWA-`not some` classes as inferred without closure/negation.

> :LiLightbulb: **Always re-read the definitions on the exam sheet** — Ex2 vs Ex3 reuse names (Healthy, Veggie, Normal) with **different** axioms.

---

## 14 SHACL Core (validation)

_Detail: [[14 - SHACL Core (Ontology Validation)|14]]_  
Prof final: **understand** SHACL (need not write it).

### Big picture

```text
Data graph + Shapes graph → Validator → Validation report
```

| | OWL reasoner | SHACL |
| --- | --- | --- |
| Asks | What follows? Consistent? | Does data obey shapes? |
| Failure | Unsatisfiable / inconsistent | Report (`sh:conforms`, results) |
| Repairs? | No | **No** — detect only |

> :LiLightbulb: OWL says what **can** be true. SHACL says what **must** be true for acceptance.

### Anatomy to recognize

| Term | Meaning |
| --- | --- |
| **Focus node** | Node currently checked |
| **Value node** | Reached via `sh:path` |
| **Node shape** | Constraints on focus (no path) |
| **Property shape** | Constraints on values along **one** `sh:path` |
| **Targets** | `targetClass`, `targetNode`, `targetSubjectsOf`, `targetObjectsOf` |

Constraints on one shape are **AND**. Nested shapes can validate nodes outside the top target list.

**Report fields:** `sh:conforms`; per result: `focusNode`, `resultPath`, `sourceConstraintComponent`, `value`, `resultSeverity`, message.

> :LiLightbulb: **Severity trap** — in SHACL Core, **any** result (including Warning) can make `sh:conforms` false.

### Constraint families (recognize)

| Need | Params |
| --- | --- |
| Required / cardinality | `minCount`, `maxCount` |
| Kind | `datatype`, `class`, `nodeKind` |
| Bounds / pattern | `minInclusive`…, `pattern`, lengths |
| Set / exact value | `in`, `hasValue` |
| Compare two props | `equals`, `disjoint`, `lessThan`… |
| Combine | `and`, `or`, `xone`, `not`, `node`, `property` |
| No extras | `closed` + `ignoredProperties` |

> :LiLightbulb: **Traps** — (1) datatype/pattern alone **don’t require** the property → add `minCount 1`. (2) `in`/`hasValue` = exact RDF terms. (3) `xsd:int` ≠ `xsd:integer`. (4) `hasValue` allows extras; `in` restricts every value. (5) report ≠ repair.

**Course2 picture:** missing code→MinCount; credits 8→MaxInclusive; instructor not Teacher→Class; level Unknown→In.

---

## Exam kit

### High-yield confusions

| Don’t mix | Remember |
| --- | --- |
| `∀∧` vs `∀→` / `∃→` vs `∃∧` | Pairing rule |
| Function vs predicate | Term vs sentence |
| `∀∃` vs `∃∀` | Order matters |
| Horn vs arbitrary FOL | MP/FC/BC completeness |
| `⊑` vs `≡` | Only ≡ auto-classifies |
| `some` vs `only` | `only` allows zero fillers |
| Functional vs InverseFunctional | ≤1 filler vs ≤1 subject |
| Chain vs transitive | Different props vs same prop |
| Disjoint vs covering | Partition needs both |
| SWRL vs `≡` | Assert vs define |
| OWA vs CWA | Missing ≠ false |
| Reasoner vs SHACL | Infer/consistency vs validate |
| `hasFilling` vs `hasCheese` | Property identity (Ex3) |

### One-line recalls

- **FOL** — objects + predicates + ∀/∃.  
- **Horn** — ≤1 positive; engine-friendly.  
- **FC / BC** — data-driven / goal-driven.  
- **SWRL** — OWL Horn rules; Pellet; chain simples.  
- **ODP** — reusable design; n-ary = situation class.  
- **Value partition** — disjoint + covering.  
- **Defined class** — ≡ necessary & sufficient.  
- **OWA** — not listed ≠ not true.  
- **SHACL** — shapes check data; report only.

### Short drill

1. Translate “Every student who passes KE is happy.”  
2. Why won’t mixveg go into NoBeef with only veg fillers asserted?  
3. When reify instead of one n-ary predicate?  
4. Functional `hasTaste` + two tastes — class or instance error?  
5. Name one SHACL issue a consistent OWL KB can still allow.  
6. Coffee & Alcoholic as siblings under Beverage — what’s wrong? _(Tips / design analysis)_

<details>
<summary>Answers</summary>

1. `∀x (Student(x) ∧ Passes(x,KE) → Happy(x))`  
2. OWA — missing beef ≠ `not (hasFilling some Beef)`  
3. When the relation needs identity (time, role, quantity, shared participants)  
4. **Instance**-level inconsistency  
5. Missing required property / wrong datatype / cardinality / pattern  
6. Siblings must share generality / same cut (Tips)

</details>

### Revision order

1. §8.1 quantifiers + pairing + OWA assumptions  
2. §8.2 NL→FOL + n-ary reification  
3. §9 Horn / MP / FC–BC (+ one FC trace)  
4. §10 SWRL habits + chain rules  
5. §11 n-ary + CP match table  
6. §12.1 partition, ≡, chain, OWA complement  
7. §12.2 debug sources + Ex2/Ex3 method  
8. §14 report reading + traps  
9. [[X2 - Final Exam Kit (6 Questions)|X2]] for the 6-question exam shape
