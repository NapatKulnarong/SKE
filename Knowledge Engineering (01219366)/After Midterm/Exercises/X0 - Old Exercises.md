# XX — Final exercise dump

**Source PDF:** `After Midterm/References/KE_Final_Exercise.pdf`  
**Assets:** `After Midterm/Assets/XX/`

Friend dump (15 pages): cheat sheet + FOL practice + graded Q3–Q5. Formal numbering starts at **Q3**; **Q1 and Q2 are not in the file**.

> [!warning] Completeness
> - Exam **Q1 / Q2**: missing from this dump.
> - Some FOL “Exercise” slides list sentences only (task implied: write FOL).
> - Buffalo forward-chaining slide: facts only; no prove-goal in the dump.

---

## 0. Cheat sheet (PDF p.1)

## SPARQL aggregates

- `COUNT` / `COUNT(*)`: number of results  
- `SUM`, `AVG`: sum / average (numeric)  
- `MIN`, `MAX`: min / max (numeric or lexical)  
- `SAMPLE`: any one element

## Property restrictions (Manchester)

- All values from: `[ClassA] hasP only ClassB`  
- Some values from: `[ClassA] hasP some ClassB`  
- Has value: `[ClassA] hasP value K`  
- Cardinality: `exactly` / `min` / `max`  
  e.g. `[ClassA] hasP exactly 4 ClassB`, `hasP min 2 ClassB`, `hasP max 5 ClassB`

## Property characteristics

Example pattern: `isXXof` → Object (transitive, irreflexive)

## Facet restriction

Example: `hasXX some xsd:integer[>= 400]`

## Protégé UI (cropped from dump)
 
![[XX/protege_property_characteristics.png|364]]  ![[XX/protege_object_restriction_creator.png|322]]

## SWRL examples (as printed)

```text
Person(?p1) ^ Person(?p2) ^ hasSibling(?p1, ?p2) ^ hasGender(?p2, ?g2)
  ^ equal(?g2, "Female") ^ hasAge(?p1, ?a1) ^ hasAge(?p2, ?a2)
  ^ lessThan(?a2, ?a1) -> hasYoungerSister(?p1, ?p2)

Person(?p) ^ possessMoneyUSD(?p, ?m) ^ greaterThanOrEqual(?m, 200000) -> richpeople(?p)

Person(?p) ^ loveKilling(?p, false) -> goodperson(?p)
```


---

### FOL practice (PDF pp. 2–7)

### 1. Convert FOL → Thai/English sentence

(1) `∀x [ Bunny(x) ⇒ IsCute(x) ]`

**Answer**: Bunny is cute.

(2) `∀x [ Person(x) ∧ EatsInstantNoodle(x) ⇒ IsPoor(x) ∨ IsaGradStudent(x) ]`  

**Answer**: Every person who eats instant noodles is poor or a grad student (or both).

(3) `∃s [ Student(s) ∧ TakingClass(s, KE) ∧ ∀h [ HomeworkOf(h, KE) → ¬Hate(s, h) ] ]`  

**Answer:** There exists a student who is taking KE class and doesn't hate the class homework.

>**Alternative**: There is a student taking KE who does not hate any KE homework.

(4) `∀x [ GovernmentOfficer(x) ∧ Greedy(x) ⇒ Evil(x) ]`

**Answer:** Every greedy government officer is evil.

(5) `∀x [ Person(x) ∧ [∀y Animal(y) ⇒ Loves(x, y)] ] ⇒ [∃z Loves(z, x)] ]`

**Answer:** Every person who loves all animals is loved by someone.

---

### 2. Constant, function, or predicate?

| #   | Expression                  | Answer        | Why                                                           |
| --- | --------------------------- | ------------- | ------------------------------------------------------------- |
| 1   | `Steve`                     | **Constant**  | names one individual                                          |
| 2   | `Shape(box)`                | **Function**  | `Shape` maps an object to its shape (returns a term, not T/F) |
| 3   | `Mary`                      | **Constant**  | names one individual                                          |
| 4   | `Father(John, Tom)`         | **Predicate** | relation between two people (true/false)                      |
| 5   | `Subtract(14, 2)`           | **Function**  | returns a number                                              |
| 6   | `MotherOf(FatherOf(Steve))` | **Function**  | nested function terms; whole expression denotes a person      |
| 7   | `Round(balloon)`            | **Predicate** | property of `balloon` (true/false)                            |

---

### 3. Which ones are incorrect? Why?

| #   | Expression                                   |     | Why                                        |
| --- | -------------------------------------------- | --- | ------------------------------------------ |
| 1   | `AdvisorOf(MotherOf(John), Jane)`            | ✓   | function term inside predicate; OK         |
| 2   | `Eat(John, Apple(x))`                        | ✗   | free `x` / cannot nest predicate as a term |
| 3   | `LiveIn(Jane, CapitalCityOf(Thailand))`      | ✓   | function term as place; OK                 |
| 4   | `Before(Birthdate(John), Date(SongkranDay))` | ✓   | two date terms; OK                         |
| 5   | `TravelTo(Mary, Province(Phuket))`           | ✓   | function term as place; OK                 |
| 6   | `Plus(x,y) → Number(x) ∧ Number(y)`          | ✗   | `Plus(x,y)` is a term, not a formula       |
| 7   | `AddressOf(University(Kasetsart))`           | ✓   | nested functions; OK                       |

---

### 4. Write FOL (practice sentences)

> [!tip] Implied task
> Slides often omit “write FOL”; treat each bullet as **translate to FOL**.

#### 4.1 Simple facts

| English                                  | FOL                                    |
| ---------------------------------------- | -------------------------------------- |
| John likes Mary                          | `Likes(John, Mary)`                    |
| John studies at Kasetsart University     | `StudiesAt(John, KasetsartUniversity)` |
| Alex is the owner of the dog named Buddy | `Dog(Buddy) ∧ OwnerOf(Alex, Buddy)`    |
| Tom sells a car                          | `∃c [ Car(c) ∧ Sells(Tom, c) ]`        |

#### 4.2 More facts

| English           | FOL                               |
| ----------------- | --------------------------------- |
| Jane bought a bag | `∃b [ Bag(b) ∧ Bought(Jane, b) ]` |
| Mary has a dog    | `∃d [ Dog(d) ∧ Has(Mary, d) ]`    |

#### 4.3 N-ary / events

> [!tip] Event roles
> - **Agent**: who does the action
> - **Patient**: what/who the action is done to
> - **Beneficiary**: who it is for
> - **Instrument**: what it is done with

| English | FOL | Variables |
| --- | --- | --- |
| Jane arrives at KU at 8AM | `∃e [ Arrive(e) ∧ Agent(e, Jane) ∧ Location(e, KU) ∧ Time(e, 8AM) ]` | `e` = the arrival event |
| Mary made a hamburger for Jane | `∃e ∃h [ Make(e) ∧ Agent(e, Mary) ∧ Patient(e, h) ∧ Hamburger(h) ∧ Beneficiary(e, Jane) ]` | `e` = the making event; `h` = the hamburger |
| Tom hit Jane’s dog with a racket | `∃e ∃d ∃r [ Hit(e) ∧ Agent(e, Tom) ∧ Patient(e, d) ∧ Dog(d) ∧ Owns(Jane, d) ∧ Instrument(e, r) ∧ Racket(r) ]` | `e` = the hit event; `d` = the dog; `r` = the racket |

#### 4.4 Or / XOR / neither

| English | FOL | Note |
| --- | --- | --- |
| Steve takes calculus or physics | `Takes(Steve, Calculus) ∨ Takes(Steve, Physics)` | inclusive or (maybe both) |
| Steve takes either calculus or physics, but not both | `(Takes(Steve, Calculus) ∨ Takes(Steve, Physics)) ∧ ¬(Takes(Steve, Calculus) ∧ Takes(Steve, Physics))` | XOR |
| Steve takes neither calculus nor physics | `¬Takes(Steve, Calculus) ∧ ¬Takes(Steve, Physics)` | neither |

#### 4.5 Quantifiers

| English | FOL |
| --- | --- |
| There exists a student | `∃x Student(x)` |
| There is a clever student | `∃x [ Student(x) ∧ Clever(x) ]` |
| All students are clever | `∀x [ Student(x) ⇒ Clever(x) ]` |

#### 4.6 Brothers

| English | FOL |
| --- | --- |
| Sam has at least one brother | `∃x BrotherOf(x, Sam)` |
| Sam has no brother | `¬∃x BrotherOf(x, Sam)` |

(`BrotherOf(x, Sam)` = x is a brother of Sam)

#### 4.7 Defined-style sentences (pizza + aunt)

| English                                                           | FOL                                                                                            |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| All pizza must have pizza crust                                   | `∀p [ Pizza(p) ⇒ ∃c [ Crust(c) ∧ HasCrust(p, c) ] ]`                                           |
| Pizza with more than 3000 calories is high-calorie pizza          | `∀p [ Pizza(p) ∧ ∃n [ HasCalories(p, n) ∧ GreaterThan(n, 3000) ] ⇒ HighCaloriePizza(p) ]`      |
| Pizza with seafood and pineapple as ingredients is Hawaiian pizza | `∀p [ Pizza(p) ∧ HasIngredient(p, Seafood) ∧ HasIngredient(p, Pineapple) ⇒ HawaiianPizza(p) ]` |
| The female sibling of one's parent is one's aunt                  | `∀x ∀y ∀z [ Parent(y, x) ∧ Sibling(z, y) ∧ Female(z) ⇒ Aunt(z, x) ]`                           |

---

### 5. CNF, DNF, or Horn clause?

> [!tip] CNF / DNF / Horn (quick)
>
> **CNF** (Conjunctive Normal Form): **AND of ORs** (∧ of clauses; each clause = ∨ of literals).  
> Example: `(A ∨ ¬B) ∧ (C ∨ D ∨ ¬E)`  
> Also OK: one clause alone, e.g. `A ∨ ¬B ∨ C`.
>
> **DNF** (Disjunctive Normal Form): **OR of ANDs** (∨ of terms; each term = ∧ of literals).  
> Example: `(A ∧ ¬B) ∨ (C ∧ D) ∨ E`  
> Also OK: one term alone, e.g. `A ∧ ¬B ∧ ¬C`.
>
> **Horn clause**: a **clause** (∨ of literals) with **at most one positive** literal.  
> Often written as implication: `¬A ∨ ¬B ∨ C` ≡ `(A ∧ B) ⇒ C`.  
> Examples:
> - `¬A ∨ ¬C ∨ D` → Horn (one positive `D`) ≡ `(A ∧ C) ⇒ D`
> - `¬A ∨ ¬C ∨ ¬D` → Horn (zero positives; “goal” / query style)
> - `A ∨ ¬B ∨ C` → **not** Horn (two positives `A`, `C`)

Which one is CNF, DNF, or Horn? Each cell shows the **form that matches** (or ✗ + why).

| #   | Formula                   | CNF = `∧` of `(∨ literals)` | DNF = `∨` of `(∧ literals)` | Horn = one clause, ≤1 positive             |
| --- | ------------------------- | --------------------------- | --------------------------- | ------------------------------------------ |
| 1   | `A ∨ ¬B ∨ C ∨ D`          | `(A ∨ ¬B ∨ C ∨ D)`          | `(A) ∨ (¬B) ∨ (C) ∨ (D)`    | ✗ positives `{A,C,D}`                      |
| 2   | `A ∧ ¬B ∧ ¬C`             | `(A) ∧ (¬B) ∧ (¬C)`         | `(A ∧ ¬B ∧ ¬C)`             | ✗ not one `∨`-clause; units alone are Horn |
| 3   | `(C ∧ D) ⇒ B`             | `(¬C ∨ ¬D ∨ B)`             | ✗                           | `(¬C ∨ ¬D ∨ B)` ≡ `(C ∧ D) ⇒ B`            |
| 4   | `(A ∨ ¬B ∨ C) ∧ (¬X ∨ Y)` | `(A ∨ ¬B ∨ C) ∧ (¬X ∨ Y)`   | ✗ outer is `∧`              | ✗ whole; only `(¬X ∨ Y)` is Horn           |
| 5   | `¬A ∨ ¬C ∨ ¬D`            | `(¬A ∨ ¬C ∨ ¬D)`            | `(¬A) ∨ (¬C) ∨ (¬D)`        | `(¬A ∨ ¬C ∨ ¬D)` (0 positives)             |
| 6   | `(A ∧ B) ∨ (¬C ∧ D ∧ E)`  | ✗ outer is `∨` of `∧`       | `(A ∧ B) ∨ (¬C ∧ D ∧ E)`    | ✗ not one `∨`-clause                       |
| 7   | `¬A ∨ ¬C ∨ D`             | `(¬A ∨ ¬C ∨ D)`             | `(¬A) ∨ (¬C) ∨ (D)`         | `(¬A ∨ ¬C ∨ D)` ≡ `(A ∧ C) ⇒ D`            |

---

### 6. Prove P (Horn KB)

**KB**

1. `P ⇒ Q`  
2. `L ∧ M ⇒ P`  
3. `B ∧ L ⇒ M`  
4. `A ∧ P ⇒ L`  
5. `A ∧ B ⇒ L`  
6. `A`  
7. `B`

**Prove:** `P`

**Answer (forward chaining from facts):**

| Step | Use | Get | Known so far |
| --- | --- | --- | --- |
| 0 | given | | `A`, `B` |
| 1 | (5) `A ∧ B ⇒ L` | `L` | `A`, `B`, `L` |
| 2 | (3) `B ∧ L ⇒ M` | `M` | `A`, `B`, `L`, `M` |
| 3 | (2) `L ∧ M ⇒ P` | `P` | … + `P` ✓ |

Rules (1) and (4) are not needed for this goal.  
(4) needs `P` already to fire, so it is not the way to *start* proving `P`.

> [!warning] Common mistake
> Do not “merge” (4)+(5) into `P ∧ B ⇒ L` and chase substitutions until `P ⇒ P`. That does not derive `P` from the facts. Fire rules only when **all** antecedents are already known.

---

### 7. Forward chaining (buffalo)

1. `Buffalo(x) ∧ Pig(y) → Faster(x,y)`
2. `Pig(y) ∧ Slug(z) → Faster(y,z)`
3. `Faster(p,q) ∧ Faster(q,r) → Faster(p,r)`
4. `Buffalo(Bob)`
5. `Pig(Pat)`
6. `Slug(Steve)`

> [!tip] Goal (not printed on the slide)
> Prove `Faster(Bob, Steve)`.

**Answer (forward chaining):**

| Step | Use | Instantiation | Get |
| --- | --- | --- | --- |
| 0 | given | | `Buffalo(Bob)`, `Pig(Pat)`, `Slug(Steve)` |
| 1 | (1) | `x=Bob`, `y=Pat` | `Faster(Bob, Pat)` |
| 2 | (2) | `y=Pat`, `z=Steve` | `Faster(Pat, Steve)` |
| 3 | (3) | `p=Bob`, `q=Pat`, `r=Steve` | `Faster(Bob, Steve)` ✓ |

---

### 8. Spicy food problem

**KB**

1. `Chili(x) → Spicy(x)`
2. `Food(a) ∧ Food(b) ∧ Contain(a,b) ∧ Spicy(b) → Spicy(a)`
3. `Edible(k) → Food(k)`
4. `Chili(Habanero)`
5. `Edible(Habanero)`
6. `Edible(SpicyBurger)`
7. `Contain(SpicyBurger, Habanero)`

**Prove:** `Spicy(SpicyBurger)`

**Answer (forward chaining):**

| Step | Use | Instantiation | Get |
| --- | --- | --- | --- |
| 0 | given | | `Chili(Habanero)`, `Edible(Habanero)`, `Edible(SpicyBurger)`, `Contain(SpicyBurger, Habanero)` |
| 1 | (3) | `k=Habanero` | `Food(Habanero)` |
| 2 | (3) | `k=SpicyBurger` | `Food(SpicyBurger)` |
| 3 | (1) | `x=Habanero` | `Spicy(Habanero)` |
| 4 | (2) | `a=SpicyBurger`, `b=Habanero` | `Spicy(SpicyBurger)` ✓ |

---

### 9. Criminal (West) problem

- (R1) `American(x) ∧ Weapon(y) ∧ Sells(x, y, z) ∧ Hostile(z) ⇒ Criminal(x)`
- (R2.1) `Owns(Nono, M1)`
- (R2.2) `Missile(M1)`
- (R3) `Enemy(Nono, America)`
- (R4) `Missile(x) ∧ Owns(Nono, x) ⇒ Sells(West, x, Nono)`
- (R5) `American(West)`
- (R6) `Missile(x) ⇒ Weapon(x)`
- (R7) `Enemy(x, America) ⇒ Hostile(x)`

**Prove:** `Criminal(West)`

**Answer (forward chaining):**

| Step | Use | Instantiation | Get |
| --- | --- | --- | --- |
| 0 | given | | `Owns(Nono, M1)`, `Missile(M1)`, `Enemy(Nono, America)`, `American(West)` |
| 1 | (R6) | `x=M1` | `Weapon(M1)` |
| 2 | (R7) | `x=Nono` | `Hostile(Nono)` |
| 3 | (R4) | `x=M1` | `Sells(West, M1, Nono)` |
| 4 | (R1) | `x=West`, `y=M1`, `z=Nono` | `Criminal(West)` ✓ |

---

### 10. Kinship rules

**Base:** `Person`, `Male`, `Female`, `Parent(x,y)` (x is parent of y), `Spouse(x,y)` (x and y are married / spouses of each other).

> [!tip] Slide helpers
> - Brother or sister → use **`sibling`**
> - Father or mother → use **`Parent`** (or mother/father)
> - `Spouse(z,y)`: z is the spouse of y (used in niece/nephew via in-laws)

**Answer:**

| Relation           | Rule (`x` … of `y`)                                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `mother(x,y)`      | `Parent(x,y) ∧ Female(x)`                                                                                                    |
| `father(x,y)`      | `Parent(x,y) ∧ Male(x)`                                                                                                      |
| `child(x,y)`       | `Parent(y,x)`                                                                                                                |
| `son(x,y)`         | `Parent(y,x) ∧ Male(x)`                                                                                                      |
| `daughter(x,y)`    | `Parent(y,x) ∧ Female(x)`                                                                                                    |
| `sibling(x,y)`     | `∃p [ Parent(p,x) ∧ Parent(p,y) ] ∧ x ≠ y`                                                                                   |
| `sister(x,y)`      | `sibling(x,y) ∧ Female(x)`                                                                                                   |
| `brother(x,y)`     | `sibling(x,y) ∧ Male(x)`                                                                                                     |
| `grandmother(x,y)` | `∃p [ mother(x,p) ∧ Parent(p,y) ]`                                                                                           |
| `grandfather(x,y)` | `∃p [ father(x,p) ∧ Parent(p,y) ]`                                                                                           |
| `niece(x,y)`       | `∃s [ sibling(s,y) ∧ daughter(x,s) ] ∨ ∃s ∃z [ Spouse(z,y) ∧ sibling(s,z) ∧ daughter(x,s) ]` (`Spouse(z,y)`: z married to y) |
| `nephew(x,y)`      | `∃s [ sibling(s,y) ∧ son(x,s) ] ∨ ∃s ∃z [ Spouse(z,y) ∧ sibling(s,z) ∧ son(x,s) ]` (same `Spouse`)                           |
| `cousin(x,y)`      | `∃p ∃q [ Parent(p,x) ∧ Parent(q,y) ∧ sibling(p,q) ] ∧ x ≠ y`                                                                 |

(`niece` / `nephew`: child of y’s sibling, or of y’s spouse’s sibling.)

---

### Exam Q3: Faculty / students ontology (PDF pp. 8–9)

**Time / score:** 42 minutes · 20 points

> [!warning] Paper gap
> This dump’s graded section starts at **3.** Exam **Q1 and Q2 are not included**.

---

### Ontology sketch (given)

#### Object properties

| Property             | Description                  | Domain          | Range           |
| -------------------- | ---------------------------- | --------------- | --------------- |
| `hasProgramLevel`    | e.g. SKE → Bachelor          | AcademicProgram | EducationLevel  |
| `isProgramOfDept`    | e.g. SKE → CPE               | AcademicProgram | Department      |
| `hasAcademicProgram` | e.g. CPE → SKE               | Department      | AcademicProgram |
| `hasProgramSubj`     | e.g. SKE → KE1               | AcademicProgram | Subject         |
| `hasPassSubj`        | student passed subject       | Student         | Subject         |
| `hasPrerequisite`    | e.g. KE2 → KE1               | Subject         | Subject         |
| `hasAdvisor`         | student → professor          | Student         | Professor       |
| `hasNationality`     | person → nationality         | Person          | Nationality     |
| `hasAcademicDegree`  | all degrees received         | Person          | EducationLevel  |
| `hasDepartment`      | faculty → department         | Faculty         | Department      |
| `isDepartmentOf`     | department → faculty         | Department      | Faculty         |
| `hasMember`          | institute → person           | Institute       | Person          |
| `isWorkingUnder`     | person → institute           | Person          | Institute       |
| `isMemberOf`         | person → institute           | Person          | Institute       |
| `hasStudyLevel`      | person’s highest study level | Person          | EducationLevel  |
| `hasSubAgency`       | institute → sub-institute    | Institute       | Institute       |
| `isSubAgencyOf`      | sub-institute → parent       | Institute       | Institute       |
| `studiedDepartment`  | student → department         | Student         | Department      |
| `studiedInProgram`   | student → program            | Student         | AcademicProgram |

Notes from paper:

- `Subject`: academic subject  
- `EducationLevel` instances: **Bachelor**, **Master**, **Doctoral**

#### Data properties

| Property | Description | Domain | Range |
| --- | --- | --- | --- |
| `hasGPA` | e.g. 3.25 | Student | Decimal |
| `hasAge` | age in years | Person | Integer |
| `hasStatus` | True = still student; False = retired | Student | Boolean |

---

### Task

Represent each piece of knowledge below. Choose: inference rules (e.g. SWRL), class axioms / restrictions (**say SubClass Of vs Equivalent To**), property restrictions / characteristics, or a mix. You may introduce intermediate inferred classes if needed.

#### 3.1 A person can be a student if he/she studies in an academic program, has GPA higher than 1.5, and has not retired yet.

**Answer:** defined class (**Equivalent To**), not only SubClass Of:

```text
Student ≡ Person
  and (studiedInProgram some AcademicProgram)
  and (hasGPA some xsd:decimal[> 1.5])
  and (hasStatus value true)
```

(`hasStatus value true` = not retired, per the data-property note.)

#### 3.2 If a student passed subject A, it means that student has already passed the subject which is a prerequisite of A.

**Answer:** property chain (your idea is correct; write it as a **SuperProperty Of (Chain)** on `hasPassSubj`):

```text
hasPassSubj ○ hasPrerequisite  ⊑  hasPassSubj
```

Meaning: if `s hasPassSubj A` and `A hasPrerequisite P`, infer `s hasPassSubj P`.

Same as SWRL (match her `Person(?p1) ^ Person(?p2)` habit: type every individual var):

```text
Student(?s) ^ Subject(?a) ^ Subject(?p) ^ hasPassSubj(?s, ?a) ^ hasPrerequisite(?a, ?p) -> hasPassSubj(?s, ?p)
```

`Student(?s)` alone is already in her usual spirit; adding `Subject(?a) ^ Subject(?p)` matches typing both people in the sibling example. Either is fine; full form is safer.

> [!tip] Notation
> Write `○` (or Protégé chain `hasPassSubj` then `hasPrerequisite`), and `⊑` / “SubProperty Of chain result”, not `-->`.  
> This covers **direct** prerequisites only. For “prereq of prereq…” also make `hasPrerequisite` **Transitive** (or add more rules).

#### 3.3 If institute A is a sub-agency of B, and B is a sub-agency of C, then A is also a sub-agency of C.

**Answer (best):** mark object property **`isSubAgencyOf`** as **Transitive**  
(same idea for `hasSubAgency` if you model the other direction).

Equivalent chain form (what Transitive means):

```text
isSubAgencyOf ○ isSubAgencyOf  ⊑  isSubAgencyOf
```

Optional SWRL (same type-atom habit as her printed examples):

```text
Institute(?a) ^ Institute(?b) ^ Institute(?c) ^ isSubAgencyOf(?a, ?b) ^ isSubAgencyOf(?b, ?c) -> isSubAgencyOf(?a, ?c)
```

> [!tip] Prof style on type atoms
> Cheat sheet types **both** individuals: `Person(?p1) ^ Person(?p2) ^ hasSibling(...)`.
> So type every class-individual variable: `Student(?s) ^ Subject(?a) ^ Subject(?p)`, or `Institute(?a/?b/?c)`.
> No need to invent type atoms for data values (`?m`, `"Female"`, etc.).

#### 3.4 A is an academic program of department B means that department B has academic program A.

**Answer (best):** in Protégé, set the two object properties as **Inverse Of** each other:

- on `isProgramOfDept` → Inverse Of → `hasAcademicProgram`
- (Protégé fills the other side automatically)

```text
isProgramOfDept  ≡  inverse(hasAcademicProgram)
```

That alone covers both directions: `isProgramOfDept(A,B)` ↔ `hasAcademicProgram(B,A)`.

Your SWRL is correct for one direction; with Inverse you do not need SWRL. If writing SWRL only, give both arrows:

```text
AcademicProgram(?a) ^ Department(?b) ^ isProgramOfDept(?a, ?b) -> hasAcademicProgram(?b, ?a)
```

```text
AcademicProgram(?a) ^ Department(?b) ^ hasAcademicProgram(?b, ?a) -> isProgramOfDept(?a, ?b)
```

> [!tip] Protégé vs SWRL here
> Prefer **Inverse** (same idea as Transitive in 3.3). One SWRL arrow alone is incomplete; Inverse gives both ways for free.

#### 3.5 Students are graduate students iff they are master students or PhD students.  
Define inferred class **`GraduateStudent`**.

**Answer:** **Equivalent To**. Prefer **`hasStudyLevel`** (direct on the person):

```text
GraduateStudent ≡ Student
  and (hasStudyLevel value Master or hasStudyLevel value Doctoral)
```

> [!tip] Keep `value` here; do not swap to `some` / `only`
> `Master` and `Doctoral` are **individuals** (EducationLevel instances), not classes.
> - **value**: named individual → `hasStudyLevel value Master` ✓
> - **some**: needs a **class** → `hasStudyLevel some Master` ✗
> - **only**: also needs a class; under OWA it does not force them to *have* Master/Doctoral
> `some ({Master})` equals `value Master`, just uglier. Stick with `value`.

**With intermediates** (reuse in 3.10):

```text
MasterStudent ≡ Student and (hasStudyLevel value Master)
PhDStudent ≡ Student and (hasStudyLevel value Doctoral)
GraduateStudent ≡ MasterStudent or PhDStudent
```

Then **3.10** adds prior Bachelor on `MasterStudent`:

```text
MasterStudent ≡ Student
  and (hasAcademicDegree value Bachelor)
  and (hasStudyLevel value Master)
```

> [!tip] Why `hasStudyLevel` wins here
> It sits on the person and names Master / Doctoral directly. Nested `studiedInProgram some (hasProgramLevel value …)` is only a longer alternative via the program.
> Do **not** use `hasAcademicDegree value Master` alone for “master student”: that is already graduated Master, not studying at Master level.
> Prior Bachelor is **3.10’s** extra, not required inside 3.5.

#### 3.6 If person A works under institute B, and B is a sub-agency of C, then A is also a member of C.

**Answer (best):** property chain on `isMemberOf` (Protégé: SuperProperty Of (Chain)):

```text
isWorkingUnder ○ isSubAgencyOf  ⊑->  isMemberOf
```

Your SWRL is also correct (same meaning):

```text
Person(?a) ^ Institute(?b) ^ Institute(?c) ^ isWorkingUnder(?a, ?b) ^ isSubAgencyOf(?b, ?c) -> isMemberOf(?a, ?c)
```

> [!tip]
> Head must be **`isMemberOf`**, not `isWorkingUnder` (paper says “member of C”).
> With **3.3** (`isSubAgencyOf` Transitive), multi-hop parents of B still feed this chain once `isSubAgencyOf(B,C)` is inferred.

#### 3.7 Whoever is a faculty member must be Thai, age between 22–60, and has received at least a Bachelor degree.

> [!tip] Hint (you’re right: not `isMemberOf`)
> - **`Faculty`** in the table = org unit (คณะ) via `hasDepartment`. Not the person.
> - **`isMemberOf`** = works under an **Institute** (same idea as staff-of-institute; support staff in 3.9 also “work under”). Wrong hook for “faculty member”.
> - Introduce person class **`FacultyMember`**.
> - **“must”** → **SubClass Of** (necessary only), not `≡`.

**Answer:**

```text
FacultyMember ⊑ Person
  and (hasNationality value Thai)
  and (hasAge some xsd:integer[>= 22, <= 60])
  and (hasAcademicDegree value Bachelor)
```

> [!tip] Why only `value Bachelor` is enough
> “At least Bachelor” as a **must** condition = they must have the Bachelor degree fact.
> Paper keeps **all** received degrees, so Master/Doctoral people should also have Bachelor listed; they still satisfy `value Bachelor`.
> Under OWA, Master alone does **not** imply Bachelor until you add something like **3.8**. The OR of Master/Doctoral is optional extra, not required.

#### 3.8 A person who graduated Doctoral-level must also have graduated Bachelor-level.

**Answer (best for Protégé):** named intermediate class (your style):

```text
DoctoralGraduate ≡ Person and (hasAcademicDegree value Doctoral)
DoctoralGraduate ⊑ hasAcademicDegree value Bachelor
```

Protégé clicks:

1. New class `DoctoralGraduate`
2. **Equivalent To** → `Person and hasAcademicDegree value Doctoral`
3. **SubClass Of** → `hasAcademicDegree value Bachelor`

Same idea as SWRL:

```text
Person(?p) ^ hasAcademicDegree(?p, Doctoral) -> hasAcademicDegree(?p, Bachelor)
```

> [!tip] Why not the one-line GCI in the class tree?
> `(Person and hasAcademicDegree value Doctoral) ⊑ hasAcademicDegree value Bachelor` is valid OWL, but in Protégé it lives under **General class axioms**, not a normal class’s SubClass Of row.
> For the exam / your Protégé habit, **named class + ≡ + ⊑** is clearer and what the paper’s “propose intermediate classes” line is for.

#### 3.9 Every support staff can work under only one department.

**Answer:** there is **no** given property person→Department for “work under”. `isWorkingUnder` / `isMemberOf` only go to **Institute**, and `Department` is not that range. So **introduce** a property (paper allows new axioms / intermediates).

1. New object property, e.g. **`worksUnderDepartment`**
   - Domain: `SupportStaff` (or `Person`)
   - Range: `Department`

2. Make it **Functional** (Protégé: Characteristics → Functional)  
   = at most one department.

```text
worksUnderDepartment  Functional
SupportStaff ⊑ worksUnderDepartment only Department
```

> [!tip] Why not reuse `isWorkingUnder`?
> Range is **Institute**, not Department. Forcing `Department ⊑ Institute` just to reuse it is a stretch and still wouldn’t say “department” specifically.
> “Only one” = **Functional** or **max 1**, not `some`.

#### 3.10 A master student is a student who has already received Bachelor degree and currently studies in a Master degree program.

**Answer:** **Equivalent To** (tighten the 3.5 intermediate with Bachelor):

```text
MasterStudent ≡ Student
  and (hasAcademicDegree value Bachelor)
  and (hasStudyLevel value Master)
```

Alternative via program: `studiedInProgram some (hasProgramLevel value Master)` instead of `hasStudyLevel value Master`.

---


---

### Exam Q4: Salad / sandwich reasoning errors (PDF pp. 10–12)

**Time / score:** 35 minutes · 15 points

### Question

From the ontology below, what **errors or unwanted consequences** could happen if we reason on it? Explain with reasons.

Ignore misspelling and capital/small letter inconsistency.

---

### Disjoint rows

Classes in the **same row** are pairwise disjoint:

1. Ingredient, Menu  
2. Bread, Filling, Vegetable, Topping, SaladDressing  
3. CheeseFilling, EggFilling, MeatFilling, SauceFilling  
4. BeefFilling, ChickenFilling, PorkFilling  
5. CreamyDressing, VinaigretteDressing  
6. CheeseTopping, CrumbandChipTopping, EggTopping, FruitTopping, MeatTopping, NutandSeedTopping  
7. Breadcrumb, Cheesecrumb, Meatcrumb  
8. BeefTopping, PorkTopping, PoultryTopping  
9. Salad, Sandwich  

---

### Class restrictions (only non-parent-only axioms shown)

1. **Salad**  
   `≡ Menu and (hasDressing some SaladDressing) and (hasVegetable some Vegetable)`

2. **Sandwich**  
   `≡ Menu and (hasBread some Bread) and (hasFilling some Filling)`

---

### Class instances (classes that have instances)

| Class | Instances |
| --- | --- |
| Bread | frenchBaguette, frenchBread, pitaBread, ryebread, sourdough, viennaRoll, wheatBread, whiteBread |
| CheeseFilling | swisscheese |
| BeefFilling | cornedBeef, grilledBeef, beefSausage, slicedBeef, smokedBeef |
| ChickenFilling | chickenBreast, slicedChicken, smokedChicken |
| PorkFilling | bacon, grilledPork, ham, porkSausage, smokedPork |
| SauceFilling | cheesespread, creamycheddar, mayonnaise, russiandressing |
| VinaigretteDressing | balsamicDressing, greeksaladDressing, italianDressing |
| CreamyDressing | caesarSaladDressing, ranchDressing, bluecheeseDressing, creamycheddar |
| CheeseTopping | briecheese, cheddarcheese, fetacheese, mozzarellacheese, parmesancheese |
| Breadcrumb | crouton |
| Cheesecrumb | buttercrumb |
| Meatcrumb | crispybacon |
| SoftboiledEgg | onsenegg |
| HardboiledEgg | hardegg |
| FruitTopping | olive, apple |
| BeefTopping | shredbeef |
| PorkTopping | shredpork, ham |
| PoultryTopping | shredchicken, chickenskin |
| NutandSeedTopping | almond, peanut |
| Vegetable | bellpepper, cabbage, carrot, celery, cucumber, lettuce, onion, rocket, sauerkraut, tomato |
| Salad | Caesarsalad, Greeksalad, Mixsalad, Eggsalad |
| Sandwich | Clubsandwich, Eggsandwich, Reubensandwich |

---

### Instances with properties (cropped from dump)

![[Screenshot 2026-12-03 at 18.25.26.png]]![[Screenshot 2026-12-03 at 18.26.15.png]]

---

### Exam Q5: Pizza inference (PDF pp. 13–15)

**Time / score:** 43 minutes · 20 points

### Question

After reasoning, what are the results? Answer:

1. **Inferred class hierarchy**  
2. **Inferred individuals of each class**

---

### Class hierarchy (cropped)

![[XX/q5_class_hierarchy_left.png|280]] ![[XX/q5_class_hierarchy_mid.png|280]]

---

### Object properties (cropped)

![[XX/q5_properties.png|240]]

| Property | Notes (as printed) |
| --- | --- |
| `hasIngredient` | transitive; inverse of `isIngredientOf` |
| `hasBase` | inverse of `isBaseOf` |
| `hasTopping` | inverse of `isToppingOf` |
| `hasSpiciness` | — |
| `isBaseOf` | inverse of `hasBase` |
| `isToppingOf` | inverse of `hasTopping` |

---

### Instances by class (parent → class)

| Parent | Class | Instances |
| --- | --- | --- |
| Food | Pizza | duoPizza, lightmeatPizza, meatduoPizza, popeyePizza, saycheesePizza, tomyumsPizza, tripleToppingPizza, allgoodPizza, islandPizza |
| Pizza | VeggiePizza | vegieoPizza |
| PizzaBase | ThickBase | deepPanBase |
| | ThinBase | thinAndcrispyBase |
| CheeseTopping | BlueCheeseTopping | gorgonzola |
| | FreshCheeseTopping | cottage, mozzarella, ricotta |
| | HardCheeseTopping | cheddar, parmesan |
| | SemiSoftCheeseTopping | taleggio |
| | SoftWhiteRindTopping | camembert |
| HerbSpiceTopping | BasilTopping | italianbasil |
| | SpiceTopping | cajunspice |
| MeatTopping | BaconTopping | smokebacon |
| | BeefTopping | australian_beef |
| | ChickTopping | chickenbreast, chickenwing |
| | HamTopping | prosciutto, parmaham |
| | SausageTopping | pepperoni |
| SeafoodTopping | CrustaceanTopping | crab, lobster, prawn, shrimp |
| | FishTopping | anchovy, bass, salmon, snapper |
| | MolluskTopping | clam, mussel, octopus, squid |
| SauceTopping | CreamSauceTopping | carbonara_sauce |
| | SpicySauce | tomyam_sauce, tobasco_sauce |
| VegetableTopping | AsparagusTopping | asparagus |
| | GarlicTopping | garlic |
| | MushroomTopping | portobello, shitake |
| | OliveTopping | blackolive |
| | PepperTopping | bellpepper, chillipepper |
| | RocketTopping | rocket |
| | SpinachTopping | greenspinach |
| | TomatoTopping | tomato |
| Spiciness | Hot | hot_taste |
| | Medium | medium_taste |
| | Mild | mild_taste, not_spicy |

---

### Class restrictions

| Class | Description |
| --- | --- |
| Pizza | SubClass Of: Food ; `hasBase some PizzaBase` |
| SpicyPizza | ≡ Pizza and (`hasTopping some SpicyTopping`) |
| SandTPizza | SubClass Of: `hasTopping some CheeseTopping` ; `hasTopping some HerbSpiceTopping` ; `hasTopping some SpicyTopping` ; `hasTopping some VegetableTopping` ; Pizza |
| BasicPizza | ≡ Pizza and (`hasTopping some CheeseTopping`) and (`hasTopping min 2 PizzaTopping`) and (`hasTopping some VegetableTopping`) |
| HealthyPizza | ≡ Pizza and (`hasTopping min 3 VegetableTopping`) |
| LadyPizza | ≡ Pizza and (`hasTopping some CheeseTopping`) and (`hasTopping some SeafoodTopping`) and (`hasTopping min 2 VegetableTopping`) and (`hasTopping only (CheeseTopping or SeafoodTopping or VegetableTopping)`) |
| LightweightPizza | ≡ Pizza and (`hasTopping min 3 VegetableTopping`) and (`hasTopping max 1 (MeatTopping or SeafoodTopping)`) |
| NonVegetarianPizza | ≡ Pizza and (`hasTopping some (MeatTopping or SeafoodTopping)`) |
| SeaLoverPizza | ≡ Pizza and (`hasTopping some CheeseTopping`) and (`hasTopping min 3 SeafoodTopping`) |
| TrioPizza | SubClass Of: `hasTopping exactly 3 (MeatTopping or SeafoodTopping)` ; `hasTopping some SpicyTopping` ; Pizza |
| VegetarianPizza | ≡ Pizza and (`hasTopping some CheeseTopping`) and (`hasTopping some VegetableTopping`) and (`hasTopping only (CheeseTopping or VegetarianTopping)`) |
| VeggiePizza | ≡ Pizza and (`hasTopping only VegetableTopping`) and (`hasTopping min 3 VegetableTopping`) |
| VegetarianTopping | ≡ PizzaTopping and (CheeseTopping or HerbSpiceTopping or VegetableTopping) |
| SpicyTopping | ≡ PizzaTopping and (`hasSpiciness some Hot`) |

---

### Individual property assertions (cropped)

![[Screenshot 2026-12-03 at 18.27.51.png]]