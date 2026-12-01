# Solutions — Ex 13.1 Part 1 flags

**Exercise:** [[13 - Exercise 1|13 - Exercise 1]]  
**OWL:** `13-Ex1-supermarket_ex.owl`

Worked flags (problem → why → revise). Use the exercise checklist to find more; this is a starter set, not an exhaustive key.

---

## How to write each flag

1. **Where** — class / property / axiom name  
2. **What’s wrong** — one sentence  
3. **Why** — tie to purpose, is-a, or OWL meaning (`≡` vs `⊑`, individual vs class)  
4. **Revise** — sketch the corrected structure

---

## Worked flags

### A. Branches as classes (class vs individual)

`Chatuchak`, `Silom`, `SoiAree` ⊑ `Branch`.

These are particular stores, not kinds of branch.

→ Make them **individuals** of `Branch` (or of a branch type only if you truly have types).

### B. `Section ⊑ Store` (wrong is-a)

A section is part of a branch, not a kind of store.

→ Do **not** fix by moving `Section` under `Branch` in the class tree (`Section ⊑ Branch`) — that still says a section *is a* branch. Hierarchy = kind-of; “section belongs to branch” is a **property**.  
→ Remove `Section ⊑ Store`. Keep `Section` as its own class. Connect with: `Branch hasSection Section` / `Section isInBranch Branch`.  
→ `Branch` may stay under `Store` if you still want a store/company concept.

### C. Recipe amounts cannot be expressed (missing for purpose)

**Where it is in the OWL now**

| Name | Tab in Protégé | Domain → Range |
| --- | --- | --- |
| `hasIngredient` | **Object** properties | `Recipe` → `Product` |
| `hasQuantity` | **Data** properties | `Recipe` → `float` |
| `RecipePrice` | **Data** properties | `Recipe` → `float` |

`hasIngredient` is not a class — open **Object properties**, not the class tree.

**Problem**

Purpose needs: for each recipe, each product **and its amount**.  
Today: products via `hasIngredient`, but `hasQuantity` is **one float on the whole Recipe** → cannot say “noodles 200g, eggs 2”.

**Solution — implement in Protégé (n-ary / `RecipeItem`)**

1. **Classes** → add `RecipeItem` under `owl:Thing`.

2. **Object properties** → add:
   - `itemOfRecipe` — domain `RecipeItem`, range `Recipe`
   - `itemProduct` — domain `RecipeItem`, range `Product`  
   (names can be `forRecipe` / `forProduct`; pick one pair and stick to it.)

3. **Data properties** → change `hasQuantity`:
   - Remove domain `Recipe`
   - Set domain to **`RecipeItem`**, range still `xsd:float`

4. **Optional cleanup**
   - Delete or stop using `hasIngredient` (replaced by `RecipeItem` + `itemProduct`), **or** keep it only if you don’t need amounts.
   - `RecipePrice` on `Recipe` is optional (total price); it still does **not** replace per-ingredient quantity.

5. **Restrictions — paste exactly** (Manchester syntax → class **SubClass Of** → add expression)

On class **`RecipeItem`**, add each of these as a separate SubClass Of:

```text
itemOfRecipe exactly 1 Recipe
```

```text
itemProduct exactly 1 Product
```

```text
hasQuantity exactly 1 xsd:float
```

Optional — first add object property **`hasRecipeItem`** as inverse of `itemOfRecipe` (domain `Recipe`, range `RecipeItem`), then on class **`Recipe`**:

```text
hasRecipeItem some RecipeItem
```

**Target shape**

```text
Recipe ──hasRecipeItem──► RecipeItem ──itemProduct──► Product
                              │
                              └──hasQuantity──► float
```

**Tiny example (individuals)**

| Individual | Type | Facts |
| --- | --- | --- |
| `padThai` | `Recipe` | |
| `line1` | `RecipeItem` | `itemOfRecipe padThai`, `itemProduct noodles`, `hasQuantity "200.0"^^float` |
| `line2` | `RecipeItem` | `itemOfRecipe padThai`, `itemProduct egg`, `hasQuantity "2.0"^^float` |

### D. `Product ≡ hasPrice some xsd:float` (bad defined class)

**Where:** class `Product` → **Equivalent To** (not SubClass Of).

**What it says now (wrong)**

```text
Product ≡ hasPrice some xsd:float
```

`≡` = necessary **and** sufficient → *anything* that has a float price **is** a Product.  
So a `Recipe` with a price, or any random individual with `hasPrice`, would be classified as `Product`. Price is a **fact about** a product, not what makes something a product.

**Fix in Protégé**

1. On `Product`, **delete** the Equivalent To axiom `hasPrice some xsd:float`.
2. Keep `hasPrice` as a data property: domain `Product`, range `xsd:float` (already fine).
3. If you still want “every product must have a price”, add it as **SubClass Of** only (necessary, not sufficient):

```text
hasPrice some xsd:float
```

Paste that under `Product` → **SubClass Of**, **not** Equivalent To.

| | Equivalent To (`≡`) | SubClass Of (`⊑`) |
| --- | --- | --- |
| Meaning | has a price **⇔** is a Product | if it is a Product → it has a price |
| Reasoner | can push things *into* Product just because they have a price | only constrains things already typed as Product |

**After fix**

```text
Product ⊑ hasPrice some xsd:float     ✓  (optional but OK)
Product ≡ hasPrice some xsd:float     ✗  (remove this)
```

### E. Duplicate product links (`hasProduct` vs `sellingProduct`)

**Where (Object properties)**

| Property | Domain → Range |
| --- | --- |
| `hasProduct` | `Branch` → `Product` |
| `sellingProduct` | `Store` → `Product` (also used on sections in defined classes) |

**Problem (easy version)**

Ask one question: *“What products does this branch sell?”*

The OWL gives **two answers**:

1. Look at `hasProduct` on the **branch**
2. Look at `sellingProduct` on the **section** (and Part 2 will say: sold in a section of that branch ⇒ sold at the branch)

Same question, two places to assert it → easy to contradict (section says chicken, branch `hasProduct` doesn’t, or the reverse).

“But domains are different (`Branch` vs `Store`)!”  
In this file `Branch ⊑ Store`, so a branch **is a** store — domains are not really separate worlds. Even if you tighten `sellingProduct` to `Section`, you still have **branch-direct** vs **via-section** for the same “sold here” idea.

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

No second property on `Branch` that also means “sells X.”

---

### F. Flat oils / flours / syrups (broken hierarchy)

**Problem:** Everything is a flat list under `MiscellaneousIngredient`. `VegetableOil` sits beside `OliveOil` with no real grouping — and if `VegetableOil` is also a **sellable product** (not a category), it must stay a **sibling** of olive/canola, not their parent.

**Now (wrong)**

```text
MiscellaneousIngredient
  VegetableOil, OliveOil, CanolaOil, CornOil, …   ← flat
  AllPurposeFlour, BreadFlour, …                  ← flat
  AgaveSyrup, MapleSyrup, …                       ← flat
  BakingPowder, BakingSoda
```

**Fixed structure (preferred if VegetableOil is a product you sell)**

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

| Reading of `VegetableOil` | Structure |
| --- | --- |
| Sellable product (“vegetable oil” on shelf) | sibling under `Oil` (tree above) |
| Category only (“any veg oil”) | then `OliveOil ⊑ VegetableOil` is OK instead |

**Fix:** add category parents (`Oil` / `Flour` / `Syrup`); hang sellable kinds under them; don’t force olive under vegetable oil if both are products.

---

### G. Weak disjointness

**Problem:** Under `Product`, the big kinds are **not** declared disjoint. Only `Fish ⊥ Shellfish` shows up.  
So the reasoner can treat one individual as both `Meat` and `Drink` — allowed in OWL unless you forbid it.

**Sol — make the direct children of `Product` all disjoint**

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

**Or by hand:** pick `Meat` → Description → **Disjoint With** → `+` → add `Drink`, `Fruit`, `Vegetable`, … (repeat until every pair among the list above is covered — the menu method is better).

**Optional (drinks):** if a drink cannot be hot and cold at once, also disjoint `HotDrink`, `ColdDrink` (and decide whether `AlcoholDrink` overlaps them).

**Done when:** one individual cannot be two of those product kinds at once (reasoner complains if you force it).

---

### H. `Chicken` vs `Bird` — only a bug if `Bird` is a category

**Now**

```text
Meat
  Bird
  Chicken
  Beef
  Pork
  ...
```

**Your reading (เนื้อนก ≠ chicken):**  
`Bird` = sellable **เนื้อนก** (bird meat as its own product), not “poultry category.”  
`Chicken` = chicken. Different products → **siblings under `Meat` is correct.** Do **not** nest chicken under bird.

```text
Meat
  Bird        ← เนื้อนก (product)
  Chicken     ← เนื้อไก่ (product)
  Beef
  Pork
  ...
```

Optional rename for clarity: `Bird` → `BirdMeat` / `เนื้อนก` so nobody thinks it’s a category.

| If `Bird` means… | Action |
| --- | --- |
| **เนื้อนก** (product ≠ chicken) | keep siblings — **not a flag** / no hierarchy change |
| Poultry **category** | then `Chicken ⊑ Bird` |
| Unused / confusing | delete `Bird` |

So under the เนื้อนก reading, skip “fix H”; the tree is already fine.
