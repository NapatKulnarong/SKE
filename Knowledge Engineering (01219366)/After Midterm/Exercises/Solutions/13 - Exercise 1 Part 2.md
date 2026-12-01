# Solutions — Ex 13.1 Part 2

**Exercise:** [[13 - Exercise 1|13 - Exercise 1]]  
**OWL:** `13-Ex1-supermarket_ex.owl`  
Assumes Part 1 fixes where relevant (`Section` not under `Store`, `RecipeItem` for amounts, `hasPrice` only as SubClass Of on `Product`, etc.).

Use **Equivalent To** for defined classes (1, 3, 4). Use a **property chain** for (2). Then run the reasoner.

---

## 1. Expensive meat

**Meaning:** meat whose price > 200 (baht per 100 g).

### Steps

1. Classes → add `ExpensiveMeat` under `Meat` (or under `owl:Thing`; either is fine).
2. On `ExpensiveMeat` → **Equivalent To** → paste:

```text
Meat and (hasPrice some xsd:float[> "200.0"^^xsd:float])
```

### Notes

- Must be **Equivalent To**, not only SubClass Of — otherwise the reasoner won’t classify meats into it.
- `hasPrice` already exists (domain `Product`). Units are assumed by the brief; you don’t model “per 100 g” as a separate property.
- If the editor rejects the facet, try: `Meat and (hasPrice some float[> 200])`

### Quick test

Individual `wagyu` type `Beef`, `hasPrice "250.0"^^xsd:float` → reasoner should put it in `ExpensiveMeat`.  
`hasPrice "150.0"` → stays meat, not expensive.

---

## 2. Product sold at a branch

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

### Inverse reading (same idea)

Exercise text “product → section → branch” is the other direction. Equivalent setup:

1. `soldInSection` = inverse of `sellingProduct` (Product → Section)
2. `soldAtBranch` (Product → Branch)
3. Chain on `soldAtBranch`: `soldInSection o isInBranch`

Either branch→product or product→branch is fine; pick one pair and stay consistent. The `hasSection o sellingProduct` version matches properties you already have.

### Quick test

- `silom` type `Branch`, `freshSec` type `FreshFoodSection`, `silom hasSection freshSec`
- `freshSec sellingProduct chicken1`
- Reasoner ⇒ `silom soldProduct chicken1`

---

## 3. High-sugar drink

**Meaning:** drink with sugar level > 5 (g per 100 ml).

### Steps

1. Add class `HighSugarDrink` under `Drink`.
2. **Equivalent To** → paste:

```text
Drink and (hasSugarLevel some xsd:float[> "5.0"^^xsd:float])
```

### Notes

- `hasSugarLevel` already exists (domain `Drink`).
- Same pattern as expensive meat: defined class + datatype facet `>`.

### Quick test

`coke` type `ColdDrink`, `hasSugarLevel "10.0"^^xsd:float` → `HighSugarDrink`.  
`hasSugarLevel "3.0"` → not high-sugar.

---

## 4. Vegetarian recipe

**Meaning:** recipe with **no** meat, fish, seafood, or meat-derived products.

### 4a. Make the hierarchy easy (recommended)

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

### 4b. Defined class `VegetarianRecipe` (with your `RecipeItem`)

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

**No inverse name?** same idea:

```text
Recipe and not (inverse (itemOfRecipe) some (itemProduct some NonVegetarianProduct))
```

You do **not** put the vegetarian rule on `RecipeItem` — it goes on **`VegetarianRecipe`**.

### 4c. OWA warning (lecture)

Under Open World, a recipe with **no** ingredients asserted is **not** proven vegetarian — the reasoner doesn’t assume “no meat” from silence.  
To test: create `saladRecipe` with only veg ingredients, and assert it does **not** have non-veg ingredients, **or** close the world with `hasIngredient only (Vegetable or …)` style axioms for that individual/class.

For the exercise definition, the **Equivalent To** axiom above is what they want on the class.

### Quick test

- `veggiePasta` `hasIngredient` only `tomato`, `pasta` (and types under veg/misc) → can classify as `VegetarianRecipe` if you also block non-veg (see OWA).
- `baconPasta` `hasIngredient some Pork` → must **not** be `VegetarianRecipe`.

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

---

## After all four

1. Synchronize reasoner (HermiT / Pellet).  
2. Check inferred class hierarchy / class membership for test individuals.  
3. Datatype facets need a reasoner that supports them (HermiT usually OK in Protégé).
