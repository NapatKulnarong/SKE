# [Exercise] Ontology Analysis — Supermarket

**Course:** Knowledge Engineering (01219366)  
**Source:** `After Midterm/References/13-Ex1-Ontology Exercise-supermarket.pdf`  
**Instructor:** Hutchatai Chanlekha (`fenghtc@ku.ac.th`)  
**OWL:** `13-Ex1-supermarket_ex.owl` (your local file)  
**Part 1 worked flags:** [[13 - Exercise 1 Part 1|Solutions / Part 1 Flags]]

---

## Domain and purpose

Suppose we want to create an ontology about **==🔵products sold in our supermarket==**.

**Purpose:** support shopping.

1. Help customers **navigate** products sold in the supermarket.
   - Information available to the user must be the **==🔵product==** and **==🔵price==**.
   - *Ignore manufacturing / expiration date* in this ontology.
2. Help staff **==🔵recommend==** what customers should buy ==🔵based on available **recipes**==.
   - Recommend both **products** and the **==🔵amount needed==** of each product for the recipe.

**Assumption:** a separate inventory system always ensures each branch has enough products to sell every day — so we **do not** model available stock / amount-on-hand in the ontology.

---

## Basic knowledge about the supermarket

- There are **multiple branches**.
- It is **not** necessary that every branch has all sections.
- Every branch must have ==🔵**at least one** section==.
- Every branch has a **recipe-recommending section** that suggests what to buy and the **amount of each product** needed for the recipe.

---

## Part 1 — Critique the given ontology

Analyze the given ontology, then:

### Q1. Determine ==🟠incorrect or inappropriate== design, with supporting reasons, then propose the revised structures for the parts you think are incorrect or inappropriate

> [!tip] Tips before you hunt
>
> 1. **Memorize the purpose in one line:** 
>     navigate **product + price**; recommend **recipe → products + amount of each**. Anything outside that is a suspect.
> 2. **Inventory / stock / expiry are out of scope**:
>     if the OWL models them, flag; if it correctly omits them, that part is fine.
> 3. Know **`⊑` (SubClass Of)** vs **`≡` (Equivalent To)**: 
>     - subclass = necessary only
>     - equivalent = necessary **and** sufficient (reasoner can classify *into* the class).
> 4. Know **class vs individual**: 
>     a *kind* (Meat, Branch) vs a *named thing* (Chatuchak branch, this pack of chicken).
> 5. One **cut** per sibling group:
>     don’t mix unrelated facets under one parent as if they were exclusive kinds (Male/Student trap).
> 6. Part 2 foreshadows design: 
>     expensive meat (price on meat), sold-at-branch via **section**, high-sugar drink (`hasSugarLevel`), vegetarian recipe (no meat/fish/seafood). Flag structures that make those rules hard.
> 7. For each flag: **Where → What’s wrong → Why → How to revise.**

> [!info] What to flag
>
> Work from the **purpose**, not from “does Protégé open.” For every class / property / axiom ask: *does this help navigate products+prices, or recommend recipe products+amounts?* If not, it is a candidate flag.

| # | Smell | Question to ask | Typical fix |
| --- | --- | --- | --- |
| 1 | **Class vs individual** | Is this a *type* or a *named thing in the world*? | Types → classes; named branches → **individuals** of `Branch` |
| 2 | **Out of scope** | Does purpose need this? (stock qty, expiry, …) | Delete or leave out (inventory is explicitly out of scope here) |
| 3 | **Missing for purpose** | Can we recommend *per-ingredient amount*? | Model recipe–ingredient–quantity (n-ary / reified), not one float on `Recipe` |
| 4 | **Wrong is-a** | Is every instance of child really an instance of parent? | e.g. `Section ⊑ Store` is suspicious |
| 5 | **Mixed cuts / facets** | Are siblings partitioned by *one* criterion? | Don’t mix “temperature drink” with “alcohol drink” as one exclusive tree; use properties or separate facets |
| 6 | **Broken hierarchy** | Do leaf classes hang under the right mid-node? | Oils under `VegetableOil`, not all flat under `MiscellaneousIngredient` |
| 7 | **Missing / weak disjoints** | Can a reasoner make `Chicken` also a `Drink`? | Disjoint sibling product kinds where they cannot overlap |
| 8 | **Defined class too broad / wrong** | `≡` necessary & sufficient — is that really the definition? | `Product ≡ ∃hasPrice.float` makes *anything with a price* a product |
| 9 | **Redundant / conflicting properties** | Two properties for the same idea? | Prefer one path; Part 2 “sold at branch” wants **section → branch** inference |
| 10 | **Incomplete inverses / domains** | Inverse declared but empty domain/range? | Align `hasSection` / `isInBranch` |
| 11 | **Over-modeling** | Deep taxonomy that purpose never uses? | Keep cuts needed for navigation + Part 2 rules |
| 12 | **Cardinality vs text** | Do axioms match “≥1 section” and “has recipe section”? | Check `some` / `exactly` against the brief |

> [!tip] Protégé hunt order
>
> Class hierarchy (every leaf) → object/data property domains & ranges → each class **Equivalent To** / **SubClass Of** → run the reasoner and watch absurd classifications (often missing disjoints or a bad `≡`).

Worked examples: [[13 - Exercise 1 Part 1|Solutions / Part 1 Flags]]

#### A. Branches as classes (class vs individual)

`Chatuchak`, `Silom`, `SoiAree` ⊑ `Branch`.

These are particular stores, not kinds of branch. Putting them as subclasses is wrong.

**Solution**: Make them **individuals** of `Branch`

![[Image 30-11-2569 BE at 13.09.png]]

#### B. `Section ⊑ Store` (wrong is-a)

**From**:
- It is **not** necessary that every branch has all sections.
- Every branch must have ==🔵**at least one** section==.

A section then should be part of branch, not kind of store.

**Solution**: 
- Remove `Section ⊑ Store`. Keep `Section` as its own class
- Connect with: `Branch hasSection Section` / `Section isInBranch Branch`.  

![[Image 30-11-2569 BE at 13.16.png]]

#### C. Cannot express recipe amount

**From**: Recommend both **products** and the **==🔵amount needed==** of each product for the recipe.

With `hasQuantity`, we can only say for example, `hasQuantity = 32`. This cannot express the amount of each product needed.

RecipeItem

**Solution**:

1. Add `RecipeItem` under `owl:Thing`.

2. **Object properties** → add:
   - `itemOfRecipe` — domain `RecipeItem`, range `Recipe`
   - `itemProduct` — domain `RecipeItem`, range `Product`  

3. **Data properties** → change `hasQuantity`:
   - Remove domain `Recipe`
   - Set domain to **`RecipeItem`**, range still `xsd:float`

4. **Restrictions** (Optional)

![[Screenshot 2569-11-30 at 13.41.04.png]]
![[Screenshot 2569-11-30 at 13.40.41.png]]
![[Screenshot 2569-11-30 at 13.40.30 1.png]]
![[Screenshot 2569-11-30 at 13.40.53 1.png]]
![[Image 30-11-2569 BE at 13.49.png]]

#### D. `Product ≡ ∃hasPrice.float` 

With Equivalent To, anything with a float becomes a `Product`. Price should instead be a **property of** products, not the definition.

```text
Product ≡ hasPrice some xsd:float     ✗  (remove this)
Product ⊑ hasPrice some xsd:float     ✓  (optional but OK)
```

**Soution**:
1. On `Product`, **delete** the Equivalent To axiom `hasPrice some xsd:float`.
2. Keep `hasPrice` as a data property: domain `Product`, range `xsd:float` (already fine).
3. If you still want “every product must have a price”, add it as **SubClass Of** only (necessary, not sufficient):

#### E. Duplicate product links (`hasProduct` vs `sellingProduct`)

| Property | Domain → Range |
| --- | --- |
| `hasProduct` | `Branch` → `Product` |
| `sellingProduct` | `Store` → `Product` (also used on sections in defined classes) |

Ask one question: *“What products does this branch sell?”*

The OWL gives **two answers**:

1. Look at `hasProduct` on the **branch**
2. Look at `sellingProduct` on the **section** (and Part 2 will say: sold in a section of that branch ⇒ sold at the branch)

Same question, two places to assert it → easy to contradict (section says chicken, branch `hasProduct` doesn’t, or the reverse).

**Fix**

1. Keep **one** path for “sold at this branch”:  
   `Branch → hasSection → Section → sellingProduct → Product`  
   (Part 2 infers sold-at-branch; optional property chain.)
2. **Delete** `hasProduct` (or don’t use it).
3. Optional: set `sellingProduct` domain to **`Section`** only (clearer than `Store`).

**After fix**

```text
Branch --hasSection--> Section --sellingProduct--> Product
              └── only path for “branch sells X” ──┘
```

#### F. Flat oils / flours / syrups (broken hierarchy)

**Problem:** Mid-class `VegetableOil` exists, but specific oils sit as **siblings** under `MiscellaneousIngredient` (same mess for flours & syrups). Leaves should hang under the mid-class.

**Solution**:

```text
MiscellaneousIngredient
  Oil                          ← category only
    VegetableOil               ← sellable leaf (sibling, NOT parent)
    OliveOil
    CanolaOil
    CornOil
    CoconutOil
    PalmOil
    PeanutOil
    SoybeanOil
  Flour                        ← category
    AllPurposeFlour
    BreadFlour
    CakeFlour
    Self-RisingFlour
  Syrup                        ← category
    AgaveSyrup
    ChocolateSyrup
    CornSyrup
    MapleSyrup
    StrawberrySyrup
  BakingPowder
  BakingSoda
```

#### G. Weak disjointness

**Problem:** Under `Product`, the big kinds are **not** declared disjoint. Only `Fish ⊥ Shellfish` shows up. So the reasoner can treat one individual as both `Meat` and `Drink` — allowed in OWL unless you forbid it.

**Solution**: make the direct children of `Product` all disjoint

These classes (siblings under `Product`):

```text
Drink
FishandSeafood
Fruit
KitchenWare
Meat
MiscellaneousIngredient
ProcessedFood
Seasoning
Vegetable
```

**In Protégé (easiest):**

1. Classes tab → click `Product` (or multi-select its child classes).
2. Menu **Edit → Make primitive siblings disjoint**  
   (wording may be **Make siblings disjoint** depending on Protégé version.)  
   That adds “all disjoint” among those children in one click.

**Optional (drinks):** if a drink cannot be hot and cold at once, also disjoint `HotDrink`, `ColdDrink` (and decide whether `AlcoholDrink` overlaps them).



























---



## Part 2 — Add the following knowledge

**Worked solution:** [[13 - Exercise 1 Part 2|Solutions / Part 2]]

### 1. **Expensive meat**  
   
- Any meat product that is more expensive than **200 Baht per 100 grams** is called expensive meat.  
- Assume the price unit for all meat is **baht per 100 grams**.

![[Image 30-11-2569 BE at 14.32.png]]

### 2. **Product sold at a branch**  

- Any product that is sold in a section operated under that branch is considered a product sold at that branch. (Typically modeled with a property chain / inferred relation: product → section → branch.)

**Meaning:** if a **section** of a branch sells product P, then P is sold at that **branch**.

```text
Branch --hasSection--> Section --sellingProduct--> Product
              └── inferred: branch soldProduct product ──┘
```

### Steps

1. **Object properties** → set `sellingProduct`:
   - Domain: **`Section`** (clearer than `Store`)
   - Range: `Product`

2. Add (or reuse) object property **`soldProduct`**:
   - Domain: `Branch`
   - Range: `Product`  
   (If you still have `hasProduct`, you can use that name instead of `soldProduct` — one property only.)

3. Select **`soldProduct`** → **SuperProperty Of (Chain)** → add chain:

```text
hasSection o sellingProduct
```

Meaning: `hasSection ∘ sellingProduct ⊑ soldProduct`  
If branch has section S, and S `sellingProduct` P ⇒ branch `soldProduct` P.

![[Screenshot 2569-11-30 at 14.42.19 1.png]]
![[Screenshot 2569-11-30 at 14.42.12.png]]

### 3. **High-sugar drink**  

- Any drink with sugar level higher than **5 grams per 100 ml** is considered a high-sugar drink.  
- Assume the sugar level unit is **grams per 100 ml**.

![[Screenshot 2569-11-30 at 14.41.33.png]]


### 4. **Vegetarian recipe**

- A vegetarian recipe is a recipe that does **not** contain meat, fish, seafood, or any product from meat.  
- If necessary, you may **re-organize the class hierarchy** to make this rule easier to express.

#### 4a. Make the hierarchy easy (recommended)

Prefer a **mid-class** for “product from meat,” not a flat list of hotdog/nugget in the union.

```text
Product
  NonVegetarianProduct          ← defined: union below
  Meat
  FishandSeafood
  ProcessedFood
    MeatDerived                 ← new category (“product from meat”)
      Hotdog                    ← move under here
      Nugget
```

On **`MeatDerived`**: hang every processed meat product (Hotdog, Nugget, …).  
`GroundMeat` can stay under `Meat` (already covered) or also under `MeatDerived` — your call.

On **`NonVegetarianProduct`** → **Equivalent To**:

```text
Meat or FishandSeafood or MeatDerived
```

#### 4b. Defined class `VegetarianRecipe` (with your `RecipeItem`)

**Fix `RecipeItem` first (your screenshot):**

| Now | Should be |
| --- | --- |
| `RecipeItem ⊑ Recipe` | **No** — a line item is not a kind of recipe. Put `RecipeItem` under `owl:Thing` |
| Three `exactly 1` under **Equivalent To** | Move them to **SubClass Of** (necessary only) |

`RecipeItem` SubClass Of (paste each):

```text
itemOfRecipe exactly 1 Recipe
```

```text
itemProduct exactly 1 Product
```

```text
hasQuantity exactly 1 xsd:float
```

**Picture**

```text
Recipe  ←──itemOfRecipe──  RecipeItem  ──itemProduct──► Product
                              │
                              └──hasQuantity──► float
```

Vegetarian = that recipe has **no** `RecipeItem` whose product is non-veg.

**Add inverse** (easiest): object property `hasRecipeItem`  
- domain `Recipe`, range `RecipeItem`  
- **Inverse Of** `itemOfRecipe`

Then on **`VegetarianRecipe`** → **Equivalent To** → paste:

```text
Recipe and not (hasRecipeItem some (itemProduct some NonVegetarianProduct))
```

Read it left to right:

1. it is a `Recipe`
2. there does **not** exist a recipe item
3. that item’s `itemProduct` is some `NonVegetarianProduct`

---

## Paste cheatsheet

| # | Class / property | Where | Paste / set |
| --- | --- | --- | --- |
| 1 | `ExpensiveMeat` | Equivalent To | `Meat and (hasPrice some xsd:float[> "200.0"^^xsd:float])` |
| 2 | `soldProduct` | SuperProperty Of (Chain) | `hasSection o sellingProduct` |
| 3 | `HighSugarDrink` | Equivalent To | `Drink and (hasSugarLevel some xsd:float[> "5.0"^^xsd:float])` |
| 4 | `MeatDerived` | under `ProcessedFood` | parent of `Hotdog`, `Nugget`, … |
| 4 | `NonVegetarianProduct` | Equivalent To | `Meat or FishandSeafood or MeatDerived` |
| 4 | `VegetarianRecipe` | Equivalent To | `Recipe and not (hasIngredient some NonVegetarianProduct)` |

(RecipeItem variant for 4: `Recipe and not (hasRecipeItem some (itemProduct some NonVegetarianProduct))`)