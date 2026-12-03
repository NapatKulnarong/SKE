# X1: After Midterm Complete Lecture Summary

**Course:** 01219366 Knowledge Engineering · **Scope:** L8.1-L14 (after midterm)  
**Use:** one-go revision note (lecture order). Midterm OWL craft → [[../../Before Midterm/Lectures/Pro Max|Pro Max]]. Final 6-Q kit → [[X2 - Final Exam Kit (6 Questions)|X2]].

---

## 📑 Index

- [[#8.1 First-Order Logic (FOL)]]
- [[#8.2 FOL II: Natural language → FOL]]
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

### :LiCircleQuestionMark: Why FOL

Propositional logic treats each statement as one block; you cannot write “all cats are mammals” once and reuse it. FOL adds **objects**, **relations**, and **quantifiers**.

| Want | FOL element | Example |
| --- | --- | --- |
| Particular object | Constant | `Alex`, `Buddy` |
| “Any …” | Variable | `x`, `y` |
| Object without naming it | Function | `ColorOf(Buddy)` |
| Property | Unary predicate | `Dog(Buddy)` |
| Relationship | Binary / n-ary predicate | `Owns(Alex, Buddy)` |

**Ontology map:** constant ≈ **instance** · unary predicate ≈ **class** · binary predicate ≈ **property**.

### :LiSquareStar: Terms vs predicates

| | **Term** | **Predicate** |
| --- | --- | --- |
| Is | Object (or names one) | True / False sentence |
| Kinds | Constant, variable, function | Unary, n-ary |
| English | Noun / NP | Verb / VP |

> :LiLightbulb: **Function ≠ predicate**: `fatherOf(x)` returns an **object** (term). `Father(x,y)` is a **sentence** (T/F). Connectives join sentences, not functions.

> :LiLightbulb: **Argument order matters**: `FatherOf(John,Tom)` ≠ `FatherOf(Tom,John)`. Define the reading once and stick to it.

**Quick classify:** does it return an object/value → term/function; true/false → predicate.

| Expression                                                  | Kind      |
| ----------------------------------------------------------- | --------- |
| `Steve`, `Mary`                                             | Constant  |
| `Shape(box)`, `Subtract(14,2)`, `MotherOf(FatherOf(Steve))` | Function  |
| `Father(John,Tom)`, `Round(balloon)`                        | Predicate |

> [!warning] Illegal patterns
> Do not put a predicate as an argument of another predicate or function.
> Do not use a function alone as a whole sentence with `→`.

### :LiCircleEqual: Syntax, models, quantifiers

![[X1/atomic_connectives_model.svg|900]]

| Idea | Meaning |
| --- | --- |
| **Atomic sentence** | Predicate + terms, e.g. `Brother(Richard,John)` |
| **Connectives** | Join atoms into bigger sentences: `¬ ∧ ∨ → ↔`. Precedence: `¬` first, then `∧`/`∨`, then `→`, then `↔` last |
| **Model / interpretation** | A possible world; each symbol gets a domain object or relation. The KB is **true in** a model when every sentence holds there |
| **`∀x P`** | True for **every** object |
| **`∃x P`** | True for **at least one** object |

> [!tip] Pairing rule
> **`∀` with `→`**, **`∃` with `∧`**.
> - **All dogs bark**: `∀x Dog(x) → Bark(x)`; **not** `∀x Dog(x) ∧ Bark(x)` (that says everything is a barking dog)
> - **Some dogs cute**: `∃x Dog(x) ∧ Cute(x)`; **not** `∃x Dog(x) → Cute(x)` (true for any non-dog)

| English | Write | Wrong twin (why) |
| --- | --- | --- |
| All dogs bark | `∀x Dog(x) → Bark(x)` | `∀x Dog(x) ∧ Bark(x)` = *everything* is a barking dog |
| Some dog is cute | `∃x Dog(x) ∧ Cute(x)` | `∃x Dog(x) → Cute(x)` = true whenever a non-dog exists |

![[X1/forall_implies_vs_exists_and.svg|820]]


**Negation push (flip quantifier):**

- `¬∃x P` ≡ `∀x ¬P`
- `¬∀x P` ≡ `∃x ¬P`
- `¬(A → B)` ≡ `A ∧ ¬B`

> [!tip] "No" vs "not all"
> - No bird flies: `∀x Bird(x) → ¬Fly(x)`
> - Not all birds fly: `∃x Bird(x) ∧ ¬Fly(x)`
> - These are not the same claim

**Nested quantifiers:** same type → order free; **different types → order matters**.

| FOL | Reading |
| --- | --- |
| `∀x ∃y Loves(x,y)` | Everyone loves **someone** (can differ) |
| `∃y ∀x Loves(x,y)` | **One** person loved by everyone (stronger) |

**Tiny picture:** Alice→Bob, Carol→Dave is enough for `∀∃`. For `∃∀` you need one star (e.g. everyone → Eve).

![[X1/nested_quantifier_order.svg|780]]


### :LiEqualSquare: Equality & ontology assumptions

- `=` : same object; use `≠` when counting distinct people.
- “Richard’s brothers are John and Geoffrey” needs: both brothers, John≠Geoffrey, **and** ∀x Brother(x,Richard) → (x=John ∨ x=Geoffrey).

| Assumption | Meaning | Ontology? |
| --- | --- | --- |
| Unique-name | Different constants = different objects | **Not** assumed |
| Closed-world | Unknown atomic = false | **Not**; use **OWA** |
| Domain closure | Only named objects exist | **Not** assumed |

> [!tip] Ontology assumptions (OWA)
> Unknown is **not** false (open world).
> Different IRIs **may** be the same individual.
> Force difference with `differentFrom` / UNA if needed.

---

## 8.2 FOL II: Natural language → FOL

_Detail: [[8.2 - First-Order Logic II - Natural Language → FOL|8.2]]_

### :LiAstroid: Subject / predicate → FOL

- English subject/object → **terms**
- English verb → **predicate**.

| English | FOL |
| --- | --- |
| Tom sells his car | `Sell(Tom, HisCar)` (if that car is named) |
| Tom sells **a** car | `∃x Car(x) ∧ Sell(Tom,x)` |
| Alex owns dog Buddy | `OwnerOf(Alex,Buddy) ∧ Dog(Buddy)` |

### Categories: unary vs reified

Same English fact: "GR is a French restaurant."

**A) Unary (category = predicate)**

```text
FrenchRestaurant(GR)
```

- `FrenchRestaurant` is a **property** (true/false about GR).
- You **cannot** put that category in an argument slot: `Restaurant(FrenchRestaurant)` is illegal.
- New kind of place (e.g. ThaiRestaurant) → you must **add a new predicate** to the language (schema change).

**B) Reify (category = object)**

```text
ISA(GR, FrenchRestaurant)              // GR is-a FrenchRestaurant
AKO(FrenchRestaurant, Restaurant)      // FrenchRestaurant is a-kind-of Restaurant
```

| Relation | Reads as | Links |
| --- | --- | --- |
| **ISA** | "is a" | individual → category |
| **AKO** | "a kind of" | narrower category → broader category |

- Categories are **things** you can talk about (hierarchies, facts about the type itself).
- New type → often just a **new individual** in the category layer + ISA/AKO links; no new predicate inventing.

|                          | A Unary                | B Reified                     |
| ------------------------ | ---------------------- | ----------------------------- |
| Form                     | `FrenchRestaurant(GR)` | `ISA(GR, FrenchRestaurant)`   |
| Category is…             | a predicate            | an object                     |
| Talk about the category? | hard                   | yes (AKO / props on the type) |
| Add many new types       | change schema often    | add instances + links         |

Meaning of "GR is French restaurant" is the same either way; **B is more flexible** when you need a type hierarchy.

> [!warning] Don't treat a class name as "a car"
> `Sell(Tom, Car)` is wrong for "a car": `Car` would name one fixed object.
> Unary style: `∃x Car(x) ∧ Sell(Tom,x)`.
> Reified style: `∃x ISA(x, Car) ∧ Sell(Tom,x)`.

### N-ary → event reification

Fat predicates with changing arity (`PresidentOf(Tom,JJ)` vs with branch/dates) don’t share structure, and separate binaries **don’t bind** the roles to one event.

**Fix:** introduce event `w`:

```text
∃w ISA(w, PresidentOf) ∧ isPresident(w,Tom) ∧ ofCompany(w,JJ) ∧ …
```

Same idea later as OWL **n-ary ODP** / `RecipeItem` / `AwardReceipt` / `PositionEvent`.

**What it looks like (one “row” = one individual):**

| Individual | Type | Links (binary props) |
| --- | --- | --- |
| `play1` | `PlaySituation` | personPlaying→Chad · playRole→Drums · inBand→RHCP · forAlbum→StadiumArcadium |
| `line1` | `RecipeItem` | itemOfRecipe→padThai · itemProduct→noodles · hasQuantity→200 |

Separate binaries without the hub **don’t** say those fillers belong to the **same** event/row.

![[X1/nary_event_hub.svg|820]]


### :LiBookA: English connectives & quantifier traps

| English              | Logic     |
| -------------------- | --------- |
| and / but / however  | `∧`       |
| or                   | `∨`       |
| either…or (not both) | XOR       |
| if…then              | `→`       |
| neither…nor          | `¬A ∧ ¬B` |

> [!tip] "Someone / a" in a rule
> Often means `∀` + `→`, not `∃`.
> - "If someone is 18, he can vote" → `∀x (Age18(x) → CanVote(x))`
> - "A ladybug is an insect" → `∀x (Ladybug(x) → Insect(x))`

| Pattern | FOL |
| --- | --- |
| There exists a student | `∃x Student(x)` |
| There is a clever student | `∃x Student(x) ∧ Clever(x)` |
| All students are clever | `∀x Student(x) → Clever(x)` |
| Sam has no brother | `¬∃x Person(x) ∧ brotherOf(x,Sam)` |

---

## 9 Logical inference (FOL)

_Detail: [[9 - Logical Inference (FOL) - Modus Ponens & Chaining|9]]_

### Entailment & procedure quality

| Term | Meaning | Plain |
| --- | --- | --- |
| **Entailment** `KB ⊨ α` | α true in **every** model of KB | "must follow, no matter the world" |
| **Inference** `KB ⊢ α` | Procedure derives α | "the algorithm wrote α down" |
| **Sound** | derived ⇒ entailed | no fake conclusions |
| **Complete** | entailed ⇒ derived | never miss a real conclusion |

Declarative agent: **TELL** facts/rules, **ASK** what follows (vs hard-coded procedural agent).

### Normal forms (exam classify)

| Form | Shape | Used by |
| --- | --- | --- |
| **CNF** | AND of ORs | Resolution |
| **DNF** | OR of ANDs | - |
| **Horn** | ≤ **1** positive literal per clause | MP, FC/BC, SWRL-like |

**Why Horn matters:** each clause is basically an if-then with **one** conclusion. Engines love that shape.

| Kind | Positives | Example reading |
| --- | --- | --- |
| **Definite** | exactly 1 | `(A ∧ B) → C` |
| **Fact** | 1 unit | `C` |
| **Goal** | 0 | `(A ∧ B) → False` (query / contradiction form) |

| Horn CNF | Reading |
| --- | --- |
| `¬A ∨ ¬B ∨ C` | `(A ∧ B) → C` |
| `C` | Fact |
| `¬A ∨ ¬B` | `(A ∧ B) → False` |

### Inference rules you’ll name

| Rule | One-liner |
| --- | --- |
| **Modus Ponens** | From α and α→β get β |
| **And-Elim / And-Intro** | Split / join ∧ |
| **Resolution** | From α∨β and ¬β∨γ get α∨γ (CNF) |
| **UI** | From `∀x P(x)` get `P(a)` for a ground `a` |
| **Unification** | Find θ so two atoms match; rename to avoid name clash; prefer **MGU** |
| **GMP** | FOL Modus Ponens with unification on all premises |

> [!tip] Completeness limits
> MP / FC / BC are complete for **Horn** KBs (not arbitrary FOL).
> FOL entailment is **semidecidable**.
> A "no" answer may loop forever.

### Forward vs backward chaining

| | **Forward (FC)** | **Backward (BC)** |
| --- | --- | --- |
| Start | Known facts | Query / goal |
| Step | Fire rules whose premises hold → add head | Reduce goal to subgoals via rules |
| Style | Data-driven | Goal-directed |
| Risk | Many irrelevant facts | Search / loops |

**Same kitchen metaphor:** FC = cook whatever ingredients you already have (may make sides you don’t need). BC = start from the dish you want, shop only for missing ingredients.

**Classic FC sketch:** facts `A`,`B`; rules `A∧B→L`, `B∧L→M`, `L∧M→P`, `P→Q` ⇒ derive `L,M,P,Q`.

**Crime example (FC story):** missile → weapon; West sells M1 to Nono; Nono is hostile → conclude `Criminal(West)`.

**With function symbols:** ground terms never end (`FatherOf(FatherOf(...))`). Search by depth (constants, then one wrap, …) and **stop when proved**.

![[X1/forward_vs_backward_chaining.svg|820]]


---

## 10 Ontology and inference rules (SWRL)

_Detail: [[10 - Ontology and Inference Rules (SWRL)|10]]_

### :LiBadgeQuestionMark: What SWRL is

**SWRL** = Semantic Web Rule Language: Horn-like rules over **OWL** classes, properties, individuals.

```text
body atoms (^)  ->  head atoms
```

Example: `Animal(?x) ^ has_production(?x, Fetus) -> Mammal(?x)`.

| Purpose | Example |
| --- | --- |
| New **relation** | sibling + male → brother; parent + brother → uncle |
| **Classification** | age > 100 → longlivedperson; hasPower Flight → flyer |

> [!tip] When to use `≡` vs SWRL
> - **`≡`**: matching this description means you *are* that class
> - **SWRL**: if these triples hold, assert that (multi-hop kinship, numeric compares)
> - Target class/property **must already exist** before the rule

| Want | Tool | Café / family picture |
| --- | --- | --- |
| Name everyone who fits a description | **`≡`** | `ExpensiveDrink ≡ Drink and hasPrice > 150` → latte@180 gets the type |
| Assert a new fact when relations hold | **SWRL** | `hasParent(?x,?p) ^ hasBrother(?p,?u) → hasUncle(?x,?u)`; uncle property must already exist |

### :LiMonitor: Protégé habits (this course)

1. Reasoner = **Pellet** (SWRL).  
2. Register ontology **prefix** (e.g. `mcu:`) before rules.  
3. Literals: gender often needs `"Male"^^rdf:PlainLiteral`.  
4. Materialize: **OWL+SWRL→Drools → Run Drools → Drools→OWL**, or stop/start Pellet.  
5. Normal SPARQL misses inferred triples → **SNAP SPARQL** (or look at inferred UI).

> [!tip] Chain simple rules
> Elder brother needs: sibling symmetry → brother → age compare.
> One-way `hasSibling` Thor→Loki alone will not put elderBrother on Loki.
> Build the path with small rules, not one giant rule.

**Built-ins:** `swrlb:greaterThan` / `lessThan` / `equal`; strings `matches` / `contains`.

> [!warning] No NAF under OWA
> Do not write "not hasCar" style rules in SWRL.
> Under OWA, write what something **has**, not what it lacks.
> Missing fact ≠ proven false.

**MCU relation pattern (remember shapes):**

| Head              | Body idea                                        |
| ----------------- | ------------------------------------------------ |
| hasElderBrother   | hasBrother + ages + `greaterThan` on other’s age |
| hasTwin           | hasSibling + equal ages                          |
| hasUncle / Aunt   | hasParent + hasBrother / hasSister               |
| hasGrandFather    | hasParent + hasFather (or parent² + man)         |
| hasNephew / Niece | hasSibling + hasChild + gender                   |

---

## 11 Ontology Design Patterns

_Detail: [[11 - Ontology Design Patterns|11]]_

### :LiFileQuestionMark: What / families

**ODP** = reusable successful solution to a **recurrent** ontology design problem.

| Family | Job |
| --- | --- |
| **Presentation** | Naming, `rdfs:label` / `comment` (no inference effect) |
| **Structural: Logical** | How to say it in OWL (macros, **n-ary → situation**) |
| **Structural: Architectural** | Overall modular shape |
| **Reasoning** | Steer classification / inheritance goals |
| **Correspondence** | Alignment (equiv/contain/overlap) or re-engineering |
| **Content (CP)** | Small domain building blocks (about 2-10 classes) |
| **Lexico-syntactic** | NL cues ↔ patterns (“X is a kind of Y”) |
                 
> [!tip] Logical ODP vs Content CP
> - **Logical ODP**: verb-like "how to encode"
> - **Content CP**: noun-like "which domain brick"
> - A Content CP instantiates a Logical ODP

### :LiSquirrel: N-ary relation (must-know)

OWL properties link **only two** things. A spreadsheet row with many columns needs a **hub individual** for that row.

Example: Chad played drums in RHCP on Stadium Arcadium → one `PlaySituation` with:

`personPlaying`, `playRole`, `inBand`, `forAlbum`, `recordingTime`.

Same pattern: `RecipeItem`, `AwardReceipt`. Loose binaries without the hub do **not** bind those fillers to one event.

(Worked individuals: [[#N-ary → event reification|§8.2 n-ary]].)

### :LiNewspaper: Content CP reuse

**Catalogue cares about:** Intent, **Competency questions**, scenarios, elements, consequences…

**Operations:** Import (don’t modify imported) · Specialize · Generalize · Compose · Expand.

| Intent match        | Action                              |
| ------------------- | ----------------------------------- |
| Precise / redundant | **Import**                          |
| Broader             | Import + **specialize**             |
| Narrower            | **Generalize**                      |
| Partial             | Partition + **compose** several CPs |

**Music sketch:** song/recording → Information Realization; who played a role in a period → Time Indexed Person Role; add `Band`, `memberOf`, specialize `MusicianRole`.

**Award exercise:** each table row → one **`AwardReceipt`** (n-ary); SPARQL filters on work / person / category / award+category.

> [!tip] Competency questions
> Cover **all** conceptualizations the CQs need.
> Cover **only** those (no extra inventing).
> CQs decide the boundary of the ontology.

---

## 12.1 More on designing ontology

_Detail: [[12.1 - More on designing ontology|12.1]]_

### :LiChartPie: Value partition + covering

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

**Spiciness check:** Mild ⊥ Medium ⊥ Hot + covering `≡ Mild or Medium or Hot` ⇒ every spiciness value is **exactly one** of the three. Disjoint alone still allows “mystery spiciness” in none of them.

![[X1/value_partition_disjoint_and_covering.svg|820]]


### :LiFileSignature: Defined classes, spicy pizza, complement

|            | **Primitive `⊑`**                           | **Defined `≡`**                        |
| ---------- | ------------------------------------------- | -------------------------------------- |
| Conditions | Necessary only                              | Necessary **and** sufficient           |
| Reasoner   | Won’t pull individuals in by matching alone | **Will** classify matching individuals |

**Café (when to use `≡`):**

| Individual | Facts | With only `ExpensiveDrink ⊑ Drink and price>150` | With `ExpensiveDrink ≡ …` |
| --- | --- | --- | --- |
| `latte1` | Coffee, price 180 | stays `Coffee`; **no** Expensive stamp | also **`ExpensiveDrink`** |
| `espresso1` | Coffee, price 65 | stays `Coffee` | stays `Coffee` |

How many extras you may have is **`min`/`max`/`exactly`/`only`**, not `⊑` vs `≡`.

| Restriction | Extra fillers? |
| --- | --- |
| `some` / `min n` | Yes (more is fine) |
| `exactly n` / `max n` | No beyond the bound |
| `only C` | No fillers outside C; **zero fillers still OK** under OWA |

**SpicyPizza: two paths** (same idea, nested or via helper class):

- Helper: `SpicyTopping ≡ hasSpiciness some Hot`, then pizza with `hasTopping some SpicyTopping`
- Nested: `Pizza and (hasTopping some (PizzaTopping and (hasSpiciness some Hot)))`

**Complement (NoMeatBurger):** under Burger, disjoint from MeatBurger, add `not MeatBurger`, make it **defined** (`≡`) so matching burgers classify.

> [!warning] Complement + OWA
> Never asserting MeatBurger ≠ proven `not MeatBurger`.
> Same for Entity / `isEdible`: need `false` or axioms that force negation.
> Ex3 **NoBeef** is the same trap.

### :LiBadgeCheck: Role / property chains

**Transitivity** = walk the **same** property twice (`hasAncestor o hasAncestor ⊑ hasAncestor`).

**Chain** = walk **different** properties, then treat the path as one property.

```text
hasFilling o hasSpiciness  ⊑  hasSpiciness
```

Read it left to right:

| Bit | Means |
| --- | --- |
| `hasFilling o hasSpiciness` | the **path**: burger --hasFilling--> chili --hasSpiciness--> Hot |
| `⊑ hasSpiciness` | that path **counts as** a direct `hasSpiciness` on the burger |
| Whole axiom | if those two hops exist, infer `burger hasSpiciness Hot` |

**Tiny example**

```text
Asserted:
  asianBurger  hasFilling     chili
  chili        hasSpiciness   Hot

Chain fires:
  asianBurger  hasSpiciness   Hot     ← inferred, you did not type this
```

So you store spiciness on the **ingredient**, and the chain **lifts** it to the dish.

**Then defined class can fire:** if `SpicyBurger ≡ Burger and (hasSpiciness some Hot)`, `asianBurger` matches without you typing spiciness on the burger.

**Protégé:** open property `hasSpiciness` → SuperProperty Of (Chain) → enter `hasFilling o hasSpiciness`.

| | Transitive | Chain (this axiom) |
| --- | --- | --- |
| Path | same property twice | **different** properties |
| Example | ancestor of ancestor | filling, then that filling's spiciness |

> [!tip] Chains + defined classes
> Put quality on **ingredients**.
> Lift with **chain + defined class**.
> Do not hand-tag every dish.

---

## 12.2 Ontology reasoning (debugging)

_Detail: [[12.2 - Ontology Reasoning|12.2]] · Exercises Ex2 / Ex3_

### :LiFileQuestion: What the reasoner does

- Deduce new knowledge  
- Test subclass relations / build **inferred** hierarchy  
- Consistency: can this class have any instances?  
- Infer property values (inverses, characteristics, chains, SWRL)

**Unsatisfiable class** → red / under **`Nothing`** in inferred hierarchy.

### :LiBug: Protégé debug steps

1. Open inferred class hierarchy view  
2. **Start reasoner**  
3. Inspect red / Nothing  
4. Explain → fix axiom or assertion → re-run

### Inconsistency patterns

**Source 1: disjoint parents**

```text
A ⊥ B
C ⊑ A
C ⊑ B
⇒ C cannot have any instance (red / Nothing)
```

Fix: drop the disjoint, or stop putting C under both.

**Source 2: domain conflict**

```text
hasTopping Domain Pizza
IceCream ⊥ Pizza
IceCream uses hasTopping
⇒ IceCream unsatisfiable
```

Fix: revise domain, or the restriction, or the disjoint (each fix has side-effects).

| Level | Symptom | Typical causes |
| --- | --- | --- |
| **Class** | Under Nothing | Disjoint supers; domain/range clash; bad restriction; functional OP forced to two disjoint classes |
| **Instance** | Error on **this** individual | In two disjoints; domain/range clash; **functional** with two fillers; violates restrictions |

**Feel the difference:** class-level = "this box can never hold anything." Instance-level = "this one object breaks the KB" (e.g. functional `hasTaste` with sweet **and** salty on `soup1`).

### Ex2 / Ex3 exam skills (after midterm exercises)

**Debug hunt (Ex2):** functional two tastes · wrong domain (`hasTaste` on vegetable) · wrong range (cheese/sauce mix-ups) · fails printed `≡` counts · dual types.

**Inferred instances (Ex3):**

1. Count fillers **by class**.  
2. Only the **named** property counts (`hasFilling` cheese ≠ `hasCheese`).  
3. Every conjunct of a defined class must hold.  
4. Don’t list OWA-`not some` classes as inferred without closure/negation.

> [!tip] Re-read printed definitions
> Ex2 vs Ex3 reuse names (Healthy, Veggie, Normal).
> Axioms can differ even when names match.
> Always trust the **exam sheet**, not memory of an old exercise.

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
| Repairs? | No | **No**; detect only |

> [!tip] OWL vs SHACL (one line each)
> - OWL: what **can** be true
> - SHACL: what **must** be true for acceptance
> - Neither repairs your graph

### Anatomy to recognize

Think: **who** is checked, **along which link**, **what rule failed**.

| Term | Meaning |
| --- | --- |
| **Focus node** | The node currently under test |
| **Value node** | What you reach via `sh:path` from the focus |
| **Node shape** | Rules on the focus itself (no path) |
| **Property shape** | Rules on values along **one** `sh:path` |
| **Targets** | Who gets checked: `targetClass`, `targetNode`, `targetSubjectsOf`, `targetObjectsOf` |

Constraints on one shape are **AND**. Nested shapes can validate nodes outside the top target list.

**Report fields to read:** `sh:conforms`; per result: `focusNode`, `resultPath`, `sourceConstraintComponent`, `value`, `resultSeverity`, message.

> [!warning] SHACL severity trap
> In SHACL Core, **any** result (including Warning) can make `sh:conforms` false.
> Conforms is not "no Violations only".
> Read the full report, not just severity labels.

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

> [!warning] SHACL traps
> 1. Datatype/pattern alone **do not require** the property → add `minCount 1`
> 2. `in` / `hasValue` = exact RDF terms
> 3. `xsd:int` ≠ `xsd:integer`
> 4. `hasValue` allows extras; `in` restricts every value
> 5. Report ≠ repair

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
| Chain vs transitive | Chain = different props on a path; transitive = same prop twice |
| Disjoint vs covering | Partition needs both |
| SWRL vs `≡` | Assert vs define |
| OWA vs CWA | Missing ≠ false |
| Reasoner vs SHACL | Infer/consistency vs validate |
| `hasFilling` vs `hasCheese` | Property identity (Ex3) |

### One-line recalls

- **FOL**: objects + predicates + ∀/∃.  
- **Horn**: ≤1 positive; engine-friendly.  
- **FC / BC**: data-driven / goal-driven.  
- **SWRL**: OWL Horn rules; Pellet; chain simples.  
- **ODP**: reusable design; n-ary = situation class.  
- **Value partition**: disjoint + covering.  
- **Defined class**: ≡ necessary & sufficient.  
- **OWA**: not listed ≠ not true.  
- **SHACL**: shapes check data; report only.

### Short drill

1. Translate “Every student who passes KE is happy.”  
2. Why won’t mixveg go into NoBeef with only veg fillers asserted?  
3. When reify instead of one n-ary predicate?  
4. Functional `hasTaste` + two tastes: class or instance error?  
5. Name one SHACL issue a consistent OWL KB can still allow.  
6. Coffee & Alcoholic as siblings under Beverage: what's wrong? _(Tips / design analysis)_

<details>
<summary>Answers</summary>

1. `∀x (Student(x) ∧ Passes(x,KE) → Happy(x))`  
2. OWA: missing beef ≠ `not (hasFilling some Beef)`  
3. When the relation needs identity (time, role, quantity, shared participants)  
4. **Instance**-level inconsistency  
5. Missing required property / wrong datatype / cardinality / pattern  
6. Siblings must share generality / same cut (Tips)

</details>

### Revision order

1. §8.1 quantifiers + pairing + OWA assumptions  
2. §8.2 NL→FOL + n-ary reification  
3. §9 Horn / MP / FC/BC (+ one FC trace)  
4. §10 SWRL habits + chain rules  
5. §11 n-ary + CP match table  
6. §12.1 partition, ≡, chain, OWA complement  
7. §12.2 debug sources + Ex2/Ex3 method  
8. §14 report reading + traps  
9. [[X2 - Final Exam Kit (6 Questions)|X2]] for the 6-question exam shape
