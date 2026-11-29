
**Course:** KE (Knowledge Engineering) · Kasetsart University  
**Lecturer:** Hutchatai Chanlekha  
**Source:** `After Midterm/References/9-Inference in First Order Logic_preclass.pdf`

> After **8.1 / 8.2** (how to *write* FOL), this lecture is how an agent *uses* a KB to **derive** new conclusions.

---

## 📍 Roadmap

| Part | Topic                                            | Slides |
| ---- | ------------------------------------------------ | ------ |
| 1    | Motivation: reasoning from a KB                  | 2–4    |
| 2    | Entailment, inference, soundness / completeness  | 5–8    |
| 3    | Normal forms (CNF, DNF, Horn)                    | 9–11   |
| 4    | Inference rules; resolution sketch               | 12–13  |
| 5    | Horn / definite clauses; Modus Ponens            | 14–18  |
| 6    | Forward & backward chaining (propositional)      | 19–23  |
| 7    | Link to SWRL                                     | 24     |
| 8    | FOL: UI, unification, GMP                        | 25–34  |
| 9    | FOL forward / backward chaining; Herbrand limits | 35–45  |
| 10   | Worked examples + kinship exercise               | 46–53  |
| 11   | References                                       | 54     |

---

# PART 1: Why infer? 

## 1.1 Warm-up 

- Normal trip: 50 min (home → university)
- Rush hour: ≥ **1.5 hours**
- Today: left **8 AM**, class **9 AM**
- Will she make it? **No** — facts + rush-hour rule → needs ≥ 1.5 h, has only 1 h

## 1.2 Logical reasoning

- Human-style intelligence: reason over **internal representations** of knowledge
- Knowledge-based agents do the same

**Peanut example (deck):**

![[9/tom_peanut.png|598]]

| Kind | Content |
| --- | --- |
| Facts | `AllergicTo(Tom, peanut)`, `Eat(Tom, peanut_butter_cookie)`, … |
| Rule | `∀x Food(x) ∧ Eat(p, x) ∧ hasIngredient(x, y) ∧ AllergicTo(p, y) → Sick(p)` |
| Ask | What happens to Tom? → expect `Sick(Tom)` |

## 1.3 Knowledge bases

Two approaches for building agents:
- **Procedural**: Encodes behavior directly as program code
- **Declarative**: **TELL** the agent what it knows; It **ASK**s what follows from the KB 

![[9/kb_inference_engine_vs_knowledge_base.png|613]]

---

# PART 2: Entailment and inference 

## 2.1 Entailment

- **Entailment** / logical consequence: `KB ⊨ α`
- Meaning: `α` is true in **every** world where `KB` is true
- Example: KB = {“A won”, “B won”} ⊨ “A won **or** B won”

> Why care? Diagnosis (“Do I have cancer?”), recommendation (“Is left safe?”) = ask whether KB **entails** the answer sentence.

## 2.2 Inference

- **Inference** = process that derives a **conclusion** from **premises** (KB sentences)
- Example premises → conclusion:

![[9/inference_garfield_cat_mammal.png|602]]

| Notation (deck) | Meaning |
| --- | --- |
| `KB ⊢ᵢ α` | `α` can be derived from KB by procedure `i` |
| **Soundness** | If `KB ⊢ᵢ α` then `KB ⊨ α` (only derives entailed sentences; “truth preserving”) |
| **Completeness** | If `KB ⊨ α` then `KB ⊢ᵢ α` (can derive everything entailed) |

> If KB is true in the real world, anything derived by a **sound** procedure is also true in the real world.

---

# PART 3: Normal forms

| Form                              | Pattern (mnemonic)                        | Shape                                         | Example                                                    |
| --------------------------------- | ----------------------------------------- | --------------------------------------------- | ---------------------------------------------------------- |
| **CNF** — Conjunctive Normal Form | **(∨) ∧ (∨) ∧ …**                         | ANDs of ORs (**conjunction of disjunctions**) | `(A ∨ ¬B) ∧ (B ∨ ¬C ∨ ¬D)`                                 |
| **DNF** — Disjunctive Normal Form | **(∧) ∨ (∧) ∨ …**                         | ORs of ANDs (**disjunction of conjunctions**) | `(A ∧ B) ∨ (A ∧ ¬C) ∨ …`                                   |
| **Horn** (restricted)             | **at most 1 positive literal** per clause | —                                             | `(¬A ∨ B)`, `(¬C ∨ ¬D ∨ E)` → often `A ⇒ B`, `(C ∧ D) ⇒ E` |

> CNF is what **resolution** uses. Horn is what **Modus Ponens / chaining** likes.

## 3.1 Exercise — classify 

| Formula | CNF? | DNF? | Horn? |
| --- | --- | --- | --- |
| `A ∨ ¬B ∨ C ∨ D` | ✅ (one clause) | ✅ (each literal = unit ∧) | ❌ (three positives) |
| `A ∧ ¬B ∧ ¬C` | ✅ (as unit clauses) | ✅ (one conjunction) | ✅ as a set of unit Horn clauses |
| `(C ∧ D) ⇒ B` | via `¬C ∨ ¬D ∨ B` ✅ | ✅ (same, single ∨ of literals) | ✅ definite |
| `(A ∨ ¬B ∨ C) ∧ (¬X ∨ Y)` | ✅ | ❌ (∧ of multi-literal ∨s) | ❌ first clause has 2 positives |
| `¬A ∨ ¬C ∨ ¬D` | ✅ | ✅ (unit ∧s under ∨) | ✅ (0 positives = goal clause) |
| `(A ∧ B) ∨ (¬C ∧ D ∧ E)` | ❌ | ✅ | ❌ |
| `¬A ∨ ¬C ∨ D` | ✅ | ✅ | ✅ definite |

> [!tip] Trivial cases
> - A lone **∨ of literals** is **both** CNF and DNF (one clause / unit conjunctions under ∨)
> - A lone **∧ of literals** is **both** CNF and DNF (unit clauses / one conjunction)

---

# PART 4: Inference rules & resolution sketch

## 4.1 Named rules 
![[9/inference_rules_modus_ponens_resolution.png|564]]

| Rule | Premises → conclusion (idea) |
| --- | --- |
| **Modus Ponens** | `α`, `α ⇒ β` → `β` |
| **Resolution** | `α ∨ β`, `¬β ∨ γ` → `α ∨ γ` |
| **And-Elimination** | `α ∧ β` → `α` (and `β`) |
| **And-Introduction** | `α`, `β` → `α ∧ β` |

## 4.2 Resolution (Slide 13)
![[9/resolution_cnf_unit_factoring.png|565]]

> Any logical expression can be converted into CNF.

---

# PART 5: Horn / definite clauses & Modus Ponens

## 5.1 What is a Horn clause?

A **Horn clause** is a CNF **clause** (OR of literals) with this limit:

> **At most one positive literal** — at most one symbol written **without** `¬`.

| Clause | Positive literals | Horn? |
| --- | --- | --- |
| `¬A ∨ ¬B ∨ C` | only `C` | ✅ |
| `¬A ∨ ¬B` | none | ✅ |
| `C` | only `C` | ✅ |
| `A ∨ B` | `A`, `B` | ❌ |

How to read it as implication:

| Positives   | CNF example   | Implication reading                                        |
| ----------- | ------------- | ---------------------------------------------------------- |
| **1**       | `¬A ∨ ¬B ∨ C` | **If–then:** `(A ∧ B) ⇒ C`                                 |
| **0**       | `¬A ∨ ¬B`     | **If only (no then-fact):** `(A ∧ B) ⇒ False` — goal-style |
| **1, no ¬** | `C`           | **Then only:** empty body ⇒ `C` (known fact)               |

Why it matters: with ≤ 1 positive, clauses read as rules/facts and support fast **Modus Ponens / chaining**.

## 5.2 Read a rule two ways

```text
Implication:   (A ∧ B) ⇒ C      “If A and B, then C”
CNF clause:    ¬A ∨ ¬B ∨ C      (same meaning)
```

| Piece | Implication | CNF clause |
| --- | --- | --- |
| Premises `A`, `B` | body (left) | `¬A`, `¬B` |
| Conclusion `C` | head (right) | the **one positive** |

## 5.3 Definite vs Horn

| Kind | Positive literals | Meaning |
| --- | --- | --- |
| **Definite** | **Exactly 1** | Normal rule with one head: `(A ∧ B) ⇒ C` |
| **Horn** | **≤ 1** (0 or 1) | Definite **or** goal (0 positives, e.g. `¬A ∨ ¬B`) |

> Definite ⊂ Horn. Goal clauses = Horn with **0** positives (query-style).

## 5.4 Standard Horn writing

```text
(L1 ∧ L2 ∧ … ∧ Ln) ⇒ H
```

- **Body** `L1…Ln` — facts you must already know  
- **Head** `H` — fact you may conclude  
- Same as CNF: `¬L1 ∨ ¬L2 ∨ … ∨ ¬Ln ∨ H`

## 5.5 Modus Ponens = “fire the rule”

> - **Modus ponens** (Latin) ≈ “the affirming mode”
> - Affirm the **if**-part → conclude the **then**-part (`P`, `P → Q` ⊢ `Q`)

If the KB has the rule and you already know every body fact, you may add the head:

```text
Know:     α₁, α₂, …, αₙ
Rule:     (α₁ ∧ … ∧ αₙ) → β
Conclude: β
```

**Chain (deck):**

1. Know `A`  
2. Rule `A → B` → conclude `B`  
3. Rule `B → C` → conclude `C`  

So from `A` you get `C`. That repeated firing is what **forward chaining** does (next part).

> [!info] Completeness on Horn
> - Modus Ponens is **complete for Horn KBs**: if the answer follows from a Horn KB, MP-style chaining can find it  
> - Entailment check can run in time **linear** in KB size (propositional Horn)

## 5.6 Same chain, Modus Ponens vs resolution

| Style | What you write | What you conclude |
| --- | --- | --- |
| **Modus Ponens** | `P → Q`, `Q → R` | `P → R` (or step-by-step: get `Q`, then `R`) |
| **Resolution** | `¬P ∨ Q`, `¬Q ∨ R` | `¬P ∨ R` |

Same logic step — implications vs OR-clauses. Horn KBs prefer the implication view because rules look like “if … then …”.

---

# PART 6: Forward & backward chaining (propositional) (Slides 19–23)

## 6.1 Forward chaining

![[9/forward_chaining_explained.svg|605]]

- Start from **known facts** (positive literals)
- If all premises of a rule are true → **add** the conclusion to the KB
- Repeat until query is derived or nothing new
- **Data-driven** (starts from known data / percepts)
- Sound & complete when KB is correct **Horn** / definite clauses

### Example (Slide 20)

```text
P ⇒ Q
L ∧ M ⇒ P
B ∧ L ⇒ M
A ∧ P ⇒ L
A ∧ B ⇒ L
A
B
```

Known: `A`, `B` → fire `A ∧ B ⇒ L` → `L` → fire `B ∧ L ⇒ M` → `M` → fire `L ∧ M ⇒ P` → `P` → fire `P ⇒ Q` → `Q`.

## 6.2 Backward chaining

![[9/backward_chaining_explained.svg|625]]

- Start from **query** `q`
- Find rules whose **conclusion** is `q`
- If `q` already known → done
- Else try to prove each premise (recursively)
- **Goal-directed**; often touches only **relevant** facts → cost often ≪ linear in whole KB

### Prove `P` — same KB

- Need `P` ← from `L ∧ M ⇒ P` need `L` and `M`
- `M` ← from `B ∧ L ⇒ M` need `B` (known) and `L`
- `L` ← from `A ∧ B ⇒ L` with `A`,`B` known  
→ succeed.

## 6.3 Limitation

- FC / BC **complete for Horn KB** only
- Too restricted for some knowledge bases

---

# PART 7: SWRL 

- **SWRL** — Semantic Web Rule Language (OWL DL / OWL Lite + rules)
- Horn-like: `antecedent → consequent`
- “Whenever body holds, head must hold”
- Atoms: `Class(x)`, `Property(x,y)`, `sameAs(x,y)`, `differentFrom(x,y)`
- Variables treated as **universally quantified**

> Same spirit as Horn Modus Ponens — now on ontology atoms.

---

# PART 8: First-order inference

- Inference in FOL can be done by converting KB to a form that is similar to propositional logic and using propositional inference
- Need a way to handle variables and quantifiers
	- **Universal quantifier (`∀`)** — “for **all** …” — `∀x P(x)` means every object satisfies `P`
	- **Existential quantifier (`∃`)** — “there **exists** …” — `∃x P(x)` means at least one object satisfies `P`
## 8.1 From FOL toward propositional tricks

- Convert / instantiate so you can reuse propositional ideas
- Must handle **variables** and **quantifiers**

Buffalo / pig / slug rules (deck) vs propositional `A,B,L,M,P,Q` — same chaining shape, but FOL needs **substitution**.

## 8.2 Universal Instantiation (UI)

![[9/universal_instantiation_ui_rule.png|705]]

### Reduction of universal quantifiers

A universally quantified sentence can be replaced by the set of **all possible instantiations** (every ground term plugged into `x`).

**KB:**

```text
∀x King(x) ∧ Greedy(x) ⇒ Evil(x)
King(John)
Greedy(John)
Brother(Richard, John)
```

Apply UI to the `∀` rule with ground terms `John`, `Richard`:

```text
{x/John}    →  King(John) ∧ Greedy(John) ⇒ Evil(John)
{x/Richard} →  King(Richard) ∧ Greedy(Richard) ⇒ Evil(Richard)
```

- View ground atoms (`King(John)`, …) as propositional symbols → KB becomes propositional  
- UI may be applied **repeatedly** to produce many consequences  
- From `King(John)`, `Greedy(John)` + the John instance → `Evil(John)`

## 8.3 Unification

- Find substitution θ that makes two expressions **identical**
- `UNIFY(p, q) = θ` such that `SUBST(θ, p) = SUBST(θ, q)`
- Plain idea: fill in variables so two patterns **match** — like aligning two fill-in-the-blank sentences until they say the same thing (`Knows(John, x)` + `Knows(John, Jane)` → set `x = Jane`)

| `p` | `q` | Unifier |
| --- | --- | --- |
| `Knows(John, x)` | `Knows(John, Jane)` | `{x/Jane}` |
| `Like(Steve, x)` | `Like(Steve, Bob)` | `{x/Bob}` |
| `Like(Steve, x)` | `Like(y, Bob)` | `{y/Steve, x/Bob}` |

**Name clash failure:**

```text
UNIFY(Knows(John, x), Knows(x, Elizabeth))  → fail
```

`x` cannot be both John and Elizabeth → **standardize apart** (rename variables) first.

**Most general unifier (MGU):**

```text
UNIFY(Knows(John, x), Knows(y, w))
  {y/John, x/w}            → Knows(John, w)     # more general
  {y/John, x/John, w/John} → Knows(John, John) # special case of the first
```

> For unifiable pairs there is an MGU (unique up to renaming).

## 8.4 First-order Horn clauses

```text
¬King(x) ∨ ¬Greedy(x) ∨ Evil(x)
King(x) ∧ Greedy(x) ⇒ Evil(x)
```

- Literals may contain variables
- Free variables = **universally quantified** (∀ omitted when writing Horn)

## 8.5 Generalized Modus Ponens (GMP)

![[9/generalized_modus_ponens_evil_john.png|610]]

If there is θ such that each premise unifies with a known fact:

```text
p1′, …, pn′,   (p1 ∧ … ∧ pn ⇒ q)
———————————————————————————————
SUBST(θ, q)
```

Example:

```text
Politician(x) ∧ Greedy(x) ⇒ Evil(x)
Politician(John)
Greedy(John)
θ = {x/John}
→ Evil(John)
```

Unify rule premises with facts → apply unifier to conclusion.

---

# PART 9: FOL forward / backward chaining & limits (Slides 35–45)

## 9.1 FOL forward chaining (idea)

![[9/fol_forward_chaining_renaming.svg|612]]

- From known facts, fire every rule whose premises are satisfied (via unify / SUBST)
- Add conclusions; repeat until query answered or no **new** facts
- Not new if only a **renaming** of an existing fact  
  - `Sister(Jane, x)` vs `Sister(Jane, y)` → not new  
  - `Sister(Jane, x)` vs `Sister(Jane, Mary)` → new

### Simple forward-chaining algorithm

![[9/fol_fc_ask_algorithm.png|606]]

1. Loop until no `new` sentences  
2. For each rule: standardize variables; find θ matching all premises to KB facts  
3. `q′ ← SUBST(θ, q)`; if not already in KB, add to `new`  
4. If `q′` unifies with query α → return that unifier  
5. Else add `new` into KB; if empty → return false  

### Buffalo example (Slide 37)

```text
1. Buffalo(x) ∧ Pig(y) → Faster(x,y)
2. Pig(y) ∧ Slug(z) → Faster(y,z)
3. Faster(p,q) ∧ Faster(q,r) → Faster(p,r)
4. Buffalo(Bob)   
5. Pig(Pat)  
6. Slug(Steve)
```

Derive e.g. `Faster(Bob, Pat)`, `Faster(Pat, Steve)`, then `Faster(Bob, Steve)`.

## 9.2 Problem: propositionalization + functions

### Reminder — what UI was doing

To reuse propositional inference, **Universal Instantiation** replaces `∀x …` by plugging in **ground terms** (names with no variables), e.g. `{x/John}`, `{x/Richard}`.

That only works if the list of ground terms you must try is **finite**.

### What goes wrong when you have functions

A **function symbol** builds a new object from an old one, e.g. `FatherOf(·)`.

Start with `John`:

```text
depth 0:  John
depth 1:  FatherOf(John)                         ← John’s father
depth 2:  FatherOf(FatherOf(John))               ← grandfather
depth 3:  FatherOf(FatherOf(FatherOf(John)))     ← …
…
```

There is **no last name** in the list. So “instantiate `∀x` for every ground term” never finishes — infinitely many propositional sentences.

> [!tip] Analogy
> - Constants only (`John`, `Richard`) ≈ a **finite phone book** — you can check every name  
> - Functions (`FatherOf`) ≈ “also add everyone’s parent, then their parent, …” — the book **never ends**  
> - Blindly propositionalizing = trying to print the whole infinite book before you reason

### Herbrand’s way out (1930)

You do **not** need the whole infinite book.

**Herbrand’s theorem:** if the FOL KB really **entails** a sentence, then there is a proof that uses only a **finite** slice of the propositionalized KB.

So search by **depth layers** until a propositional proof shows up:

| Layer | Ground terms you add (deck style) |
| --- | --- |
| Depth 0 | constants only — `Richard`, `John` |
| Depth 1 | one function wrap — `FatherOf(Richard)`, `FatherOf(John)` |
| Depth 2 | two wraps — `FatherOf(FatherOf(Richard))`, … |
| … | keep going |

Procedure idea:

1. Propositionalize with depth-0 terms; try a propositional proof  
2. If not yet → include depth-1 terms; try again  
3. Depth-2, depth-3, … until the entailed sentence is proved  

### What “a propositional proof shows up” means

After UI, every ground atom is treated like a **propositional symbol** (a T/F ticket):

| Ground atom | Treat as prop symbol |
| --- | --- |
| `King(John)` | `K_John` |
| `Greedy(John)` | `G_John` |
| `Evil(John)` | `E_John` |

A **propositional proof** = ordinary Horn / MP steps on those tickets (no variables left).

### Example — stops at depth 0

Language may still have `FatherOf`, so the name list is infinite — but we may not need it.

**KB + query:**

```text
∀x King(x) ∧ Greedy(x) ⇒ Evil(x)
King(John)
Greedy(John)
Ask: Evil(John)?
```

**Depth 0** — only constant `John`:

```text
UI {x/John}:   King(John) ∧ Greedy(John) ⇒ Evil(John)
Facts:         King(John), Greedy(John)
```

Propositional reading:

```text
K_John ∧ G_John ⇒ E_John
K_John
G_John
———————— MP
E_John          ← query proved
```

**Stop here.** You never open depth 1 (`FatherOf(John)`, …). The finite slice `{John}` was enough.

> [!tip] Picture
> Infinite phone book exists, but the proof only needed the page “John” — so you stop printing.

### Example — needs depth 1 (then stops)

```text
∀y King(y) ∧ Greedy(y) ⇒ Evil(y)
King(FatherOf(John))
Greedy(FatherOf(John))
Ask: Evil(FatherOf(John))?
```

| Depth | Terms you allow | Can you prove the query? |
| --- | --- | --- |
| 0 | `John` only | No — query talks about `FatherOf(John)`, not in the set |
| 1 | + `FatherOf(John)` | Yes — UI `{y/FatherOf(John)}` + two facts → `Evil(FatherOf(John))` by MP |

**Stop at depth 1.** Depth 2+ (`FatherOf(FatherOf(John))`, …) never needed.

> [!info] What this does / does not guarantee
> - If the answer is **yes** (entailed) → some finite depth is enough; you will eventually find a proof  
> - If the answer is **no** → you may keep deepening forever and never know you’re done  
> - That “yes eventually / no may loop” gap is **semidecidability** (next section)

## 9.3 Semidecidability 

- FOL entailment is **semidecidable**
- Algorithms can say **yes** to every entailed sentence
- **No** algorithm also says **no** to every non-entailed one (may loop forever nesting terms)

> Simple FC with function symbols can generate infinitely many facts; if the query has no answer, may **not terminate**.

## 9.4 Forward chaining summary & inefficiency

When new fact `p` is added: for each rule whose premise unifies with `p`, if other premises known → add conclusion and continue. **Data-driven.**

Inefficiency sources:
1. Many facts **irrelevant** to the goal  
2. Finding all unifiers can be expensive  
3. Rechecking every rule every iteration  

## 9.5 Backward chaining (FOL)

- Work **backward** from goal; track unifiers (helps avoid some loops)

```text
Ask q
  If matching fact known → return unifier
  For each rule whose head matches q
    prove each premise by backward chaining
```

### Example: prove `Faster(Pat, Steve)`

```text
(1) Pig(y) ∧ Slug(z) → Faster(y,z)
(2) Slimy(z) ∧ Creeps(z) → Slug(z)
(3) Pig(Pat)  
(4) Slimy(Steve)  
(5) Creeps(Steve)
```

![[9/backward_chaining_faster_pat_steve.png|589]]

---

# PART 10: Bigger examples & exercises (Slides 46–53)

## 10.1 Crime problem — prove `Criminal(West)`

```text
(R1) American(x) ∧ Weapon(y) ∧ Sells(x,y,z) ∧ Hostile(z) ⇒ Criminal(x)
(R2.1) Owns(Nono, M1)     (R2.2) Missile(M1)
(R3) Enemy(Nono, America)
(R4) Missile(x) ∧ Owns(Nono, x) ⇒ Sells(West, x, Nono)
(R5) American(West)
(R6) Missile(x) ⇒ Weapon(x)
(R7) Enemy(x, America) ⇒ Hostile(x)
```

**Goal:** prove `Criminal(West)` (forward chaining)

| Step | Fire | Substitution | New fact |
| --- | --- | --- | --- |
| 1 | (R6) `Missile(x) ⇒ Weapon(x)` + (R2.2) | `{x/M1}` | `Weapon(M1)` |
| 2 | (R4) + (R2.2),(R2.1) | `{x/M1}` | `Sells(West, M1, Nono)` |
| 3 | (R7) `Enemy(x, America) ⇒ Hostile(x)` + (R3) | `{x/Nono}` | `Hostile(Nono)` |
| 4 | (R1) with (R5),(1),(2),(3) | `{x/West, y/M1, z/Nono}` | `Criminal(West)` ✓ |

Step 4 in full — need all of:

```text
American(West)              ← fact (R5)
Weapon(M1)                  ← from step 1
Sells(West, M1, Nono)       ← from step 2
Hostile(Nono)               ← from step 3
————————————————————————
Criminal(West)              ← by (R1)
```

## 10.2 Spicy food — prove `Spicy(SpicyBurger)`

```text
(1) Chili(x) → Spicy(x)
(2) Food(a) ∧ Food(b) ∧ Contain(a,b) ∧ Spicy(b) → Spicy(a)
(3) Edible(k) → Food(k)
(4) Chili(Habanero)  
(5) Edible(Habanero)
(6) Edible(SpicyBurger)  
(7) Contain(SpicyBurger, Habanero)
```

**Goal:** prove `Spicy(SpicyBurger)` (forward chaining)

| Step | Fire | Substitution | New fact |
| --- | --- | --- | --- |
| 1 | (1) `Chili(x) → Spicy(x)` + (4) | `{x/Habanero}` | `Spicy(Habanero)` |
| 2 | (3) `Edible(k) → Food(k)` + (5) | `{k/Habanero}` | `Food(Habanero)` |
| 3 | (3) `Edible(k) → Food(k)` + (6) | `{k/SpicyBurger}` | `Food(SpicyBurger)` |
| 4 | (2) with (3),(7),(1’s result) | `{a/SpicyBurger, b/Habanero}` | `Spicy(SpicyBurger)` ✓ |

Step 4 in full — need all of:

```text
Food(SpicyBurger)          ← from step 3
Food(Habanero)             ← from step 2
Contain(SpicyBurger, Habanero)  ← fact (7)
Spicy(Habanero)            ← from step 1
————————————————————————
Spicy(SpicyBurger)         ← by (2)
```

## 10.3 Kinship rules exercise (Slides 48–50)

### Task

Write FOL / Horn-style rules for these kin relationships, using only the **base predicates** below.

### Base predicates (given)

| Predicate | Meaning |
| --- | --- |
| `Person(x)` | `x` is a person |
| `Male(x)` | `x` is male |
| `Female(x)` | `x` is female |
| `Parent(x,y)` | `x` is a **parent of** `y` |
| `Spouse(x,y)` | `x` and `y` are spouses |

### Relations to define

| Relation | Meaning (deck) |
| --- | --- |
| `mother(x,y)` | `x` is a mother of `y` |
| `father(x,y)` | `x` is a father of `y` |
| `child(x,y)` | `x` is a child of `y` |
| `son(x,y)` | `x` is a son of `y` |
| `daughter(x,y)` | `x` is a daughter of `y` |
| `sibling(x,y)` | `x` is a sibling of `y` — two people with **one or both** parents in common |
| `sister(x,y)` | `x` is a sister of `y` |
| `brother(x,y)` | `x` is a brother of `y` |
| `cousin(x,y)` | `x` is a cousin of `y` if `x` is the son or daughter of `y`’s **uncle or aunt** |
| `niece(x,y)` | daughter of a person’s brother/sister; **or** daughter of a person’s spouse’s brother/sister |
| `nephew(x,y)` | son of one’s brother/sister; **or** son of one’s spouse’s brother/sister |
| `grandmother(x,y)` | the mother of one’s father or mother |
| `grandfather(x,y)` | the father of one’s father or mother |

> [!tip] Deck hints (define helpers first)
> - Easiest way to refer to **father or mother**? → reuse `parent` / your `mother`+`father` rules  
> - Easiest way to refer to **brother or sister**? → reuse `sibling` / `brother`+`sister`

---

## 10.4 Weasley / Potter data (Slides 51–53)

### Task

1. Convert every non-empty cell in the tables into base predicates (`Person`, `Male`/`Female`, `Parent`, `Spouse`)  
2. For **each** relation from §10.3, forward-chain step by step until you find **at least one** pair for whom that relation holds  

### How rows map to predicates (deck examples)

```text
Person(bill_wl)
Male(fred_wl)
Parent(ginny_wl, albus_pt)     ← ginny_wl is a parent of albus_pt
Spouse(bill_wl, fleur_dlc)
```

Blank parent/spouse cells → no fact for that column.

### Data table (part 1)

| Person | Parent | Parent | Spouse | Sex |
| --- | --- | --- | --- | --- |
| `albus_pt` | `ginny_wl` | `harry_pt` | | Male |
| `angelina_js` | | | `george_wl` | Female |
| `arthur_wl` | | | `molly_wl` | Male |
| `bill_wl` | `arthur_wl` | `molly_wl` | `fleur_dlc` | Male |
| `charlie_wl` | `arthur_wl` | `molly_wl` | | Male |
| `dominique_wl` | `bill_wl` | `fleur_dlc` | | Female |
| `euphemia_pt` | | | `fleamont_pt` | Female |
| `fleamont_pt` | | | `euphemia_pt` | Male |
| `fleur_dlc` | | | `bill_wl` | Female |
| `fred_js_wl` | `angelina_js` | `george_wl` | | Male |
| `fred_wl` | `arthur_wl` | `molly_wl` | | Male |
| `george_wl` | `arthur_wl` | `molly_wl` | `angelina_js` | Male |
| `ginny_wl` | `arthur_wl` | `molly_wl` | `harry_pt` | Female |

### Data table (part 2)

| Person | Parent | Parent | Spouse | Sex |
| --- | --- | --- | --- | --- |
| `harry_pt` | `lilly_pt` | `james_pt` | `ginny_wl` | Male |
| `hermione_gg` | | | `ron_wl` | Female |
| `hugo_gg-wl` | `ron_wl` | `hermione_gg` | | Male |
| `james_pt` | `euphemia_pt` | `fleamont_pt` | `lilly_pt` | Male |
| `james_s_pt` | `harry_pt` | `ginny_wl` | | Male |
| `lilly_pt` | | | `james_pt` | Female |
| `lilly_l_pt` | `harry_pt` | `ginny_wl` | | Female |
| `louis_wl` | `bill_wl` | `fleur_dlc` | | Male |
| `molly_wl` | | | `arthur_wl` | Female |
| `percy_wl` | `arthur_wl` | `molly_wl` | | Male |
| `ron_wl` | `arthur_wl` | `molly_wl` | `hermione_gg` | Male |
| `rose_gg-wl` | `ron_wl` | `hermione_gg` | | Female |
| `roxanne_wl` | `angelina_js` | `george_wl` | | Female |
| `victoire_wl` | `bill_wl` | `fleur_dl` | | Female |

*Slide writes `fleur_dl` for Victoire’s parent (not `fleur_dlc`) — keep as on the deck.*

### Example conversions from one row

From `bill_wl | arthur_wl | molly_wl | fleur_dlc | Male`:

```text
Person(bill_wl)
Male(bill_wl)
Parent(arthur_wl, bill_wl)
Parent(molly_wl, bill_wl)
Spouse(bill_wl, fleur_dlc)
```

---

# PART 11: References (Slide 54)

- Russell & Norvig, *Artificial Intelligence: A Modern Approach*
- http://aima.eecs.berkeley.edu/slides-ppt/
- http://www.cs.berkeley.edu/~russell/slides/
- http://www.cs.odu.edu/~cs381/cs381content/logic/pred_logic/quantification/quantification.html
- http://www.cs.cornell.edu/courses/cs4700/2011fa/lectures/16_firstorderlogic.pdf
- https://www.w3.org/submissions/SWRL/

---

# ✅ Cheat Sheet

## Big picture

| Idea | One line |
| --- | --- |
| Entailment `KB ⊨ α` | α true in every model of KB |
| Inference `KB ⊢ α` | mechanical derivation |
| Sound / complete | don’t invent lies / don’t miss truths |

## Forms → algorithms

| KB shape | Typical tool |
| --- | --- |
| CNF | Resolution |
| Horn / definite | Modus Ponens, forward / backward chaining, SWRL |

## FOL extras

| Tool | Job |
| --- | --- |
| UI | Instantiate `∀` with ground terms |
| UNIFY / MGU | Make literals match; rename to avoid clashes |
| GMP | MP + unification |
| FC | data → conclusions |
| BC | goal → needed facts |

## Limits

- FC/BC complete only for (FO) Horn-style KBs as presented
- With function symbols, propositionalization can be infinite → FOL entailment **semidecidable**
)
