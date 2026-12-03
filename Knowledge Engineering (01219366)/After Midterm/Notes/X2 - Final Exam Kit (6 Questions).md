# X2 — Final Exam Kit (6 Questions)

**Course:** 01219366 Knowledge Engineering  
**Based on:** prof announcement (6 questions) + After Midterm slides/exercises + Tips deck  
**Companion:** [[X1 - After Midterm Complete Lecture Summary (Restructured)|X1]] (pipeline spine)

> [!important] Exam shape (prof)
> 1. **Ontology design**  
> 2. **Adding additional knowledge** (rules, class descriptions, property characteristics)  
> 3. **Debugging the ontology**  
> 4. **Finding inferred instances**  
> 5. **Analyzing ontology design** — read **Tips for Designing Ontology** carefully  
> 6. **SHACL** — understand (you do **not** have to write SHACL)

🔑 **Three laws** (from [[X1 - After Midterm Complete Lecture Summary (Restructured)#0. The One Pipeline|X1 §0]])
1. **OWA** — not asserted ≠ proven false  
2. **`⊑` vs `≡`** — only defined (`≡`) auto-classifies individuals  
3. **Reasoner ≠ SHACL** — infer/consistency vs validate/report (neither repairs data)

![[X2/exam_three_laws.svg|900]]

---

## 📑 Index

- [[#Q1. Ontology design]]
- [[#Q2. Adding additional knowledge]]
- [[#Q3. Debugging the ontology]]
- [[#Q4. Finding inferred instances]]
- [[#Q5. Analyzing ontology design (Tips)]]
- [[#Q6. SHACL (understand)]]
- [[#Source map]]
- [[#Quick drill]]

---

## Q1. Ontology design

**Sources:** ODP slides (`11-Ontology Design Pattern_new.pdf`) · [[11 - Ontology Design Patterns]] · Ex1 / Ex4 · developing-ontology steps (`4-3`, Before Midterm)

### 1.1 Purpose-first workflow (Ex1 pattern)

1. Write the **purpose / competency questions** in one line.  
2. Ask of every class / property / axiom: *does this serve that purpose?*  
3. Hunt order: hierarchy (leaves) → domains/ranges → Equivalent To / SubClass Of → **Start reasoner**.  
4. Flag what is **out of scope** if modelled, and what is **missing** if needed.

**Supermarket purpose (Ex1):** support shopping — product + price available; recommend products **and amounts** for recipes. Inventory / expiry ignored.

### 1.2 Development steps (deck `4-3`)

| Step                  | Do                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------ |
| 1 Domain & scope      | Domain, use, **competency questions**, who maintains. Avoid referring to instances in CQs. |
| 2 Reuse               | Existing ontologies when useful                                                            |
| 3 Enumerate terms     | Don’t yet force class vs property                                                          |
| 4 Classes / hierarchy | Bottom-up / top-down / middle-out — none inherently best. Check **is-a**.                  |
| 5 Properties          | Attach at the **most general** class that can have them (intertwined with 4)               |
| 6 Facets              | Value type, cardinality, domain/range — not overly general                                 |
| 7 Instances           | Create individuals; fill properties                                                        |

> “There is no one correct way to model a domain.” Best solution depends on the **application** and anticipated extensions. Concepts ≈ nouns / verbs in the domain.

### 1.3 Design patterns you must be able to apply

| Pattern              | Idea                                                                                                              | Where used                                                               |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **n-ary relation**   | One spreadsheet row with 3+ cells cannot be one OWL property → turn the **row** into an individual of a hub class | `RecipeItem`, `AwardReceipt`, `ShiftAssignment`, `PlaySituation`         |
| **Value partition**  | Exhaustive options as disjoint subclasses + **covering** axiom                                                    | Spiciness Mild/Medium/Hot ([[12.1 - More on designing ontology\|N12.1]]) |
| **Multiple cuts**    | Different facets are **not** one tree                                                                             | Ex4 Restaurant: service type × ethnic × size; Male/Student trap          |
| **Content CP reuse** | Match intent → import / specialize / generalize / compose                                                         | Information Realization, TimeIndexedPersonRole                           |

![[X2/multiple_cuts_not_one_tree.svg|860]]

**What n-ary looks like in the ontology (Recipe / Ex1)**

Wanted fact: “pad Thai needs **noodles 200g** and **egg ×2**” — three pieces per line (recipe, product, amount).

| You create | Name / shape |
| --- | --- |
| Class | `RecipeItem` under `owl:Thing` (**not** under `Recipe`) |
| Object props | `itemOfRecipe`: RecipeItem → Recipe · `itemProduct`: RecipeItem → Product |
| Data prop | `hasQuantity`: RecipeItem → float (`exactly 1`) |
| Optional inverse | `hasRecipeItem`: Recipe → RecipeItem |

```text
padThai : Recipe
noodles : Product
egg     : Product

line1 : RecipeItem
  itemOfRecipe  padThai
  itemProduct   noodles
  hasQuantity   200.0

line2 : RecipeItem
  itemOfRecipe  padThai
  itemProduct   egg
  hasQuantity   2.0
```

Broken alternative: one `Recipe --hasQuantity--> float` — you only get **one** number for the whole recipe, not per product.

Same pattern elsewhere: each award table row → one `AwardReceipt` individual with properties to person / award / work; ODP `PlaySituation` = same idea for “who played what role in which band on which album when”.

![[X2/nary_recipe_item.svg|820]]


**CP intent match ([[11 - Ontology Design Patterns|N11]]):**

| Match | Action |
| --- | --- |
| Precise / redundant | Import |
| Broader | Import + specialize |
| Narrower | Generalize |
| Partial | Partition + compose several CPs |

### 1.4 Worked smells → fixes (Ex1 Part 1)

| Smell | Fix |
| --- | --- |
| Branches as **classes** | Make Chatuchak/Silom/… **individuals** of `Branch` |
| `Section ⊑ Store` (wrong is-a) | Link with `hasSection` / `isInBranch` |
| One `hasQuantity` on Recipe | n-ary `RecipeItem` |
| `Product ≡ hasPrice some float` | Too broad — drop `≡` (optional necessary `⊑`) |
| Duplicate sold-here paths | One path: Branch → Section → `sellingProduct` |
| Flat oils/flours | Intermediate category parents |
| Weak disjoint siblings | Make primitive siblings disjoint |

**Ex4 reminders:** three restaurant cuts; `exactly 1` executive chef; chefs `worksAt` one restaurant; wait-staff shifts as n-ary; defined dish classes (Cheesy / Beef / Seafood / Local); size from `numberOfSeats`.

---

## Q2. Adding additional knowledge

**Sources:** [[10 - Ontology and Inference Rules (SWRL)]] · [[12.1 - More on designing ontology]] · Ex1 Part 2 · Practical Guide (property chars) · Midterm Guide wording

Three surfaces the exam groups together:

### 2.1 Class descriptions (restrictions + defined classes)

| Construct | Manchester-ish meaning |
| --- | --- |
| `some` | Existential — at least one filler of that type |
| `only` | Universal — all fillers of that type (**also true if zero fillers**) |
| `min` / `max` / `exactly` | Cardinality |
| `value` | hasValue — that specific individual |
| Datatype facet | e.g. `xsd:float[> 200.0]` |
| **`⊑` SubClass Of** | Necessary only (primitive) |
| **`≡` Equivalent To** | Necessary **and** sufficient (**defined**) — reasoner can classify into it |

![[X2/primitive_vs_defined.svg|780]]


**Ex1 Part 2 defined classes (under Equivalent To):**

| Class | Axiom idea |
| --- | --- |
| ExpensiveMeat | `Meat and (hasPrice some xsd:float[> 200])` |
| HighSugarDrink | `Drink and (hasSugarLevel some xsd:float[> 5])` |
| NonVegetarianProduct | `Meat or FishandSeafood or MeatDerived` |
| VegetarianRecipe | `Recipe and not (hasRecipeItem some (itemProduct some NonVegetarianProduct))` |

⚠️ Vegetarian / NoBeef-style `not (P some C)` still hits **OWA** unless closed or negatively asserted.

**Value partition steps ([[12.1 - More on designing ontology|N12.1]]):** create partition → option subclasses → **disjoint** → covering `Partition ≡ Opt1 or Opt2 or …`.

**Complement:** e.g. `NoMeatBurger` with `not MeatBurger` as defined — may “not work” under OWA until world is closed enough.

### 2.2 Property characteristics

*(Full defs: Before Midterm Practical Guide; used again in debugging.)*

| Characteristic         | Meaning                                       | Example                          |
| ---------------------- | --------------------------------------------- | -------------------------------- |
| **Functional**         | ≤ 1 filler per subject                        | `hasBirthMother`, Ex2 `hasTaste` |
| **Inverse functional** | ≤ 1 subject per object                        | inverse of a functional property |
| **Transitive**         | P(a,b)∧P(b,c)⇒P(a,c); **not** also functional | `hasAncestor`                    |
| **Symmetric**          | P(a,b)⇒P(b,a)                                 | `hasSibling`                     |
| **Asymmetric**         | P(a,b)⇒¬P(b,a)                                | `hasChild`                       |
| **Reflexive**          | related to self                               | `knows`                          |
| **Irreflexive**        | not related to self                           | mother-of-oneself forbidden      |

Also: **inverse** properties; **domain/range** are **axioms for reasoning**, not database constraints (misuse → unexpected classification / inconsistency if disjoint).

**Property chain (≠ SWRL):** e.g. `hasSection o sellingProduct ⊑ soldProduct`; pizza `hasFilling o hasSpiciness ⊑ hasSpiciness`. Transitivity only works along the **same** property.

![[X2/chain_vs_transitive.svg|820]]


### 2.3 Rules (SWRL)

- Form: **body → head** (IF → THEN); atoms over OWL classes/properties/individuals.  
- Purpose: **new facts** and **classification**.  
- Target class/property **must already exist**.  
- Use **Pellet**; normal SPARQL misses inferred facts (SNAP / sync reasoner).  
- Prefer **simple chainable** rules; **no negation** under OWA (`not hasCar → carless` is invalid style).  
- Built-ins: `greaterThan` / `lessThan` / `equal`; string `matches` / `contains`.

**When ≡ vs SWRL:** use **`≡`** when “anything matching this description **is** that class”; use **SWRL** when “if these relations hold, assert that” (kinship, age comparisons, multi-hop facts that don’t fit one definition).

![[X2/defined_vs_swrl.svg|780]]


---

## Q3. Debugging the ontology

**Sources:** `12-Ontology Reasoning_part2.pdf` · [[12.2 - Ontology Reasoning]] · Ex2 + Solutions

### 3.1 Protégé workflow

1. Window → Views → **Class hierarchy (inferred)**  
2. Reasoner → **Start reasoner** (Pellet when SWRL)  
3. Look for classes marked **red** / under **Nothing**  
4. Explain → propose fix → correct

### 3.2 Two inconsistency levels

| Level | Symptom | Typical causes |
| --- | --- | --- |
| **Class** | Unsatisfiable / under `Nothing` — can never have instances | Subclass of **two disjoint** parents; property **domain** conflicts with class (IceCream + `hasTopping` domain Pizza); range conflicts; restrictions vs parent; functional OP to two **disjoint** classes |
| **Instance** | Error on a named individual | In two disjoint classes; domain/range clash; **functional** property with two values (or two different objects); violates class restrictions |

![[X2/class_vs_instance_inconsistency.svg|880]]


**Fixes (slide language):** remove disjoint; revise property; revise class definition/restrictions.

### 3.3 Ex2 hunt checklist

1. Functional properties with **two fillers** (`hasTaste`)  
2. Property **domain** used on wrong type (`bellpepper hasTaste` — domain Menu)  
3. Property **range** wrong type (`hasCheese cheesesauce` if sauce; `hasSauce` egg)  
4. Asserted type vs its **`≡` definition** (counts / some / max)  
5. Individual typed under **two** defined lists incorrectly  

Always re-read the **printed** definitions on the exam sheet (Ex2 vs Ex3 Healthy/Veggie axioms differ).

---

## Q4. Finding inferred instances

**Sources:** [[12.1 - More on designing ontology]] · Ex3 + Solutions · X1 §15

### 4.1 Method

1. For each individual, **count fillers by class** (LeafVegetable vs Vegetable vs Meat vs Beef…).  
2. Only the **named property** counts — `hasFilling` cheddar ≠ `hasCheese some Cheese`.  
3. For each **defined** class, every conjunct must hold → then it is inferred.  
4. **`not (P some C)` under OWA** — absence of C is **not** proof → usually **do not** list NoBeef-style classes as inferred unless closed / negative assertion.

![[X2/owa_nobeef_missing_vs_proof.svg|860]]


### 4.2 Why classification happens

- Individual matches a **defined** (`≡`) class’s conditions.  
- Also: chains, covering, domain/range axioms, functional sameness, SWRL (Pellet).  
- Reasoner **won’t** place things under **primitive** classes as subclasses of those primitives in the useful “pulled into named class” sense — need **≡**.

### 4.3 Ex3 one-liner

> `≡` is the definition, but classification still needs **proof**. “Not written down” is not proof under OWA.

**Ex3 answer key (from course exercise solutions):**  
buff→Power; chickandveg→Veggie; light→Healthy,Veggie; lowcal→Healthy; lunch→Normal; meatlovers→Power; mc→Power; mixmeat→Normal,Value; mixveg→Veggie; protein→Value; seafood→Healthy,Veggie; superbeef→Power.

---

## Q5. Analyzing ontology design (Tips)

**Primary source:** [[../../Before Midterm/Lectures/4.2 - Ontology Design Tips|4.2 Tips for Designing Ontology]]  
(Noy & McGuinness *Ontology Development 101* — prof: read carefully)  
Also: Ex1 smell table · Ex4 cuts · [[11 - Ontology Design Patterns]]

### 5.1 Tip checklist (exam flash)

| # | Tip | Exam use |
| --- | --- | --- |
| 1 | **No single correct hierarchy** — depends on use, detail, preference, compatibility | Justify your design against CQs |
| 2 | **Is-a / kind-of** — every instance of subclass is instance of superclass; **transitive** | Flag `Section ⊑ Store` |
| 3 | Hierarchies **evolve** (Zinfandel) — redesign when domain counterexample appears | Don’t keep false ⊑ |
| 4 | Classes are **concepts**, not words; **synonyms ≠ classes** | Annotations for synonyms |
| 5 | **No cycles** (cycle ⇒ equivalence) | |
| 6 | **Siblings** same generality + same partition line (`Coffee` vs `Alcoholic` under Beverage) | Mixed cuts / Male–Student trap |
| 7 | About **2–12** direct subclasses; 1 child ⇒ gap; >12 ⇒ intermediate categories | Flat oils → add parents |
| 8 | **Multiple inheritance** OK — watch conflicting parent facets | Port = Red + Dessert |
| 9 | **New class vs property value** — subclass if new props / different restrictions / different kinds; else property | Color as class vs `hasColor` |
| 10 | **Extrinsic** props shouldn’t be class cuts — no `ChilledWine` | Temporary attributes |
| 11 | **Instance vs class** from CQs — most specific answer entities → individuals | Branches as individuals |
| 12 | **Limit scope** — what the app needs; ≤ one extra level each way | Don’t model inventory if out of scope |
| 13 | **Naming** — consistent convention; no “class/property” in names; avoid abbreviations; consistent sibling naming | |
| 14 | Thesaurus: hypernym / hyponym for unfamiliar terms | |

### 5.2 Class vs property value (summary rule from tips)

> If different values make objects restrict **other** properties differently, or you treat them as different **kinds** → **new class**. Otherwise → **property value**.

### 5.3 Analysis answer template (Ex1)

For each flag write: **Where** (entity) → **What’s wrong** → **Why** (which tip / CQ) → **How to revise**.

---

## Q6. SHACL (understand)

**Sources:** `14-SHACL_cut.pdf` · [[14 - SHACL Core (Ontology Validation)]]  
Prof: **understand** — you don’t have to write SHACL on the exam.

### 6.1 Big picture

```
Data graph + Shapes graph → SHACL validator → Validation report
```

- SHACL = W3C language for **constraints** on RDF.
- Validation is a **process**, not a data-cleaning operation — graphs stay unchanged.  
- OWL/reasoner: what **follows** / is **consistent**. SHACL: does data **conform** to shapes?

![[X2/reasoner_vs_shacl.svg|820]]


### 6.2 Core vocabulary to recognize

| Term | Meaning |
| --- | --- |
| **Shapes graph** | Graph that declares shapes/constraints |
| **Data graph** | Graph being validated |
| **Focus node** | Node currently checked against a shape |
| **Value node** | Node reached via `sh:path` from the focus |
| **Node shape** | Constraints on the focus itself (no path) |
| **Property shape** | Constraints on values along exactly one `sh:path` |
| **Target** | Who to check: `targetClass`, `targetNode`, `targetSubjectsOf`, `targetObjectsOf` |

All constraints on one shape are a **conjunction**.

### 6.3 Reading a report

- `sh:conforms` true **iff** no validation results.  
- Per result: `sh:focusNode`, `sh:resultPath`, `sh:sourceConstraintComponent`, `sh:value`, `sh:resultSeverity`, message.  
- Severities: Violation (default) / Warning / Info — **Warning/Info still affect `conforms` in Core**.

### 6.4 Constraint families (recognize, don’t memorize every IRI)

| Ask | Typical params |
| --- | --- |
| Exists / how many? | `minCount`, `maxCount` |
| Kind of value? | `datatype`, `class`, `nodeKind` |
| Numeric / string bounds? | `minInclusive`…, `pattern`, lengths |
| Fixed set / required value? | `in`, `hasValue` |
| Compare two properties? | `equals`, `disjoint`, `lessThan`… |
| Combine / nest? | `and`, `or`, `xone`, `not`, `node`, `property` |
| No extra properties? | `closed` + `ignoredProperties` |

**Exam traps (slide 123 / N14):**
1. Datatype/range/pattern alone **do not require** the property — need `minCount`.  
2. `in` / `hasValue` match **exact RDF terms**.  
3. Datatypes are exact (`xsd:int` ≠ `xsd:integer`).  
4. Validator **detects**, does not repair.  
5. `hasValue` = required value may coexist with others; `in` = every value in the list.

**Course2 mental picture:** missing code → MinCount; credits 8 → MaxInclusive; instructor not Teacher → Class; level Unknown → In.

---

## Source map

| Exam Q | Slides / refs | Notes | Exercises |
| --- | --- | --- | --- |
| 1 Design | `11-ODP`, `4-3` steps, Ex4 PDF | [[11 - Ontology Design Patterns]], X1 ODPs | Ex1 Part 1, Ex4 |
| 2 Add knowledge | `10-SWRL`, `12-part1`, Practical Guide | [[10 - Ontology and Inference Rules (SWRL)]], [[12.1 - More on designing ontology]] | Ex1 Part 2 |
| 3 Debug | `12-part2` | [[12.2 - Ontology Reasoning]] | Ex2 |
| 4 Inferred instances | `12-part1`, inferred hierarchy | X1 §15, N12.1 | Ex3 |
| 5 Design analysis | **`4-2 Tips for designing ontology`** | [[../../Before Midterm/Lectures/4.2 - Ontology Design Tips\|4.2 Tips]] | Ex1 critique |
| 6 SHACL | `14-SHACL_cut` | [[14 - SHACL Core (Ontology Validation)]] | Course shapes walk-through in N14 |

> Tips deck path: `Before Midterm/References/4-2-Ontology_Tips for designing ontology.pdf` (also transcribed in the 4.2 lecture note).

---

## Quick drill

1. Branches modelled as subclasses — which tip? How revise?  
2. Write ExpensiveMeat as a **defined** class. Why not only `⊑`?  
3. `hasTaste` Functional + two tastes on one sandwich — class or instance error? Fix?  
4. Why isn’t a sandwich with no beef asserted into `NoBeefSandwich`?  
5. Coffee and Alcoholic as siblings under Beverage — which tip fails?  
6. Report shows Warning on datatype — can `sh:conforms` still be false?

<details>
<summary>Answer sketches</summary>

1. Instance vs class (tip 11) / CQs → make **individuals** of Branch.  
2. `Meat and (hasPrice some xsd:float[>200])` under **Equivalent To** so reasoner classifies.  
3. **Instance**-level; remove one taste or drop Functional / remodel.  
4. **OWA** — missing beef ≠ proven ¬beef.  
5. Siblings same generality / same cut (tip 6).  
6. **Yes** — any result can make Core `conforms` false.
</details>

---

## 🎯 Revision order

1. Tips deck (Q5) end-to-end once  
2. Ex1 Part 1 flags + Ex4 cuts (Q1/Q5)  
3. Defined classes + chains + SWRL vs ≡ (Q2)  
4. Ex2 error table patterns (Q3)  
5. Ex3 count-by-property method + OWA (Q4)  
6. SHACL workflow + report reading + 5 traps (Q6)  
7. Skim [[X1 - After Midterm Complete Lecture Summary (Restructured)|X1]] confusions table
