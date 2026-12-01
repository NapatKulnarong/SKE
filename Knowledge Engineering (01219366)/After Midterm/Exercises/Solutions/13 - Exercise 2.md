# Solutions — Ex 13.2 Test errors (Sandwich)

**Exercise:** [[13 - Exercise 2|13 - Exercise 2]]  
**PDF:** `13-Ex2-โจทย์ test error.pdf`

Paper answer key: find inconsistencies / modeling mistakes. Screenshots of the sheet:

![[Screenshot 2026-11-30 at 16.23.11.png]]

![[Screenshot 2026-11-30 at 16.28.55.png]]

![[Screenshot 2026-11-30 at 16.29.37.png]]

![[Screenshot 2026-11-30 at 16.30.01.png]]

---

## How to hunt (L12.2)

| Check | Look for |
| --- | --- |
| Functional `hasTaste` | Individual with **2+** tastes |
| Domain `hasTaste` → `Menu` | Non-menu (e.g. ingredient) using `hasTaste` |
| Range `hasCheese` → `Cheese`, `hasSauce` → `Sauce` | Wrong filler type |
| Asserted sandwich type vs ≡ definition | Cardinality / “some” not satisfied |
| Same individual in two type lists | Dual typing conflict |

---

## Instance-level errors

### 1. `islandsandwich` — functional `hasTaste` broken

**Facts:** `hasTaste` `mild_sweet`, `medium_hot` (two values).  
**Axiom:** `hasTaste` is **Functional**.  
**Error:** instance inconsistency — at most one taste allowed.  
**Fix:** keep one taste, or remove Functional.

---

### 2. `meatloversandwich` — functional `hasTaste` broken (same pattern)

**Facts:** `hasTaste` `medium_hot`, `mild_hot`.  
**Error:** same as (1).  
**Fix:** one taste only.

---

### 3. `meatloversandwich` — listed under **two** sandwich classes

**Sheet:** under **PowerSandwich** *and* **ValueSandwich**.

| Class need | This individual |
| --- | --- |
| Power: nut, ≥1 beef, ≥2 meat | almond, braised_beef, meats OK |
| Value: cheese, vegetable, ≥3 meat | **no cheese, no vegetable** |

**Error:** cannot honestly be a `ValueSandwich`; dual listing is wrong.  
**Fix:** keep only under `PowerSandwich` (or add cheese+veg and accept both if classes aren’t disjoint).

---

### 4. `lightsandwich` — fails `HealthySandwich`

**Asserted type:** `HealthySandwich`.  
**Needs:** ≥1 Seafood, ≥3 Vegetable, **exactly 1** Pork.

| Need | Has |
| --- | --- |
| Seafood | `seared_fish` ✓ |
| Vegetable min 3 | `tomato`, `cucumber` → only **2** ✗ |
| Pork exactly 1 | `roast_pork`, `braised_pork` → **2** ✗ |

**Error:** instance inconsistent with defined class.  
**Fix:** change fillings (1 pork, ≥3 veg) or change type / redefine `HealthySandwich`.

---

### 5. `lunchsandwich` — fails `NormalSandwich`

**Needs:** cheese, sauce, some vegetable, **max 2 Meat**.  
**Has meats:** `roast_beef`, `roast_pork`, `roast_chicken` → **3** Meat.  
**Error:** violates `hasFilling max 2 Meat`.  
**Fix:** drop one meat, or loosen the definition.

---

### 6. `proteinsandwich` — `hasCheese` range wrong

**Fact:** `hasCheese cheesesauce`.  
`cheesesauce` / `Cheesesauce` is typed as **Sauce**, not **Cheese**.  
**Range:** `hasCheese` → `Cheese`.  
**Error:** filler not in range (and ValueSandwich needs real cheese).  
**Fix:** use `cheddar`/`mozzarella`/… or `hasSauce cheesesauce` instead.

---

### 7. `lowcalsandwich` — `hasSauce` range wrong

**Fact:** `hasSauce creamyscrambled_egg`.  
`creamyscrambled_egg` is an **Egg**, not a **Sauce**.  
**Error:** range conflict.  
**Fix:** use a sauce individual, or `hasFilling creamyscrambled_egg`.

---

### 8. `mixvegsandwich` — fails `VeggieSandwich`

**Needs:** `hasFilling min 4 Vegetable`, `hasFilling max 2 LeafVegetable`.  
**Leaf veggies:** `lettuce`, `cabbage`, `spinach` → **3** LeafVegetable.  
**Error:** violates max 2 leaf.  
**Fix:** remove one leaf, or raise max.

---

### 9. `bellpepper` — domain of `hasTaste` wrong

**Fact:** `bellpepper hasTaste mild_hot`.  
`bellpepper` is a **FruitVegetable** (Ingredient), not a `Menu`.  
**Domain:** `hasTaste` → `Menu`.  
**Error:** same pattern as IceCream + `hasTopping` (L12.2 source 2) — forces bellpepper into `Menu`, but `Ingredient ⊥ Menu`.  
**Fix:** remove the taste fact, or don’t use `hasTaste` on ingredients.

---

### 10. `mcsandwich` — fails `PowerSandwich`

**Asserted:** `PowerSandwich`.  
**Needs:** some Nut, min 1 Beef, min 2 Meat.  
**Has:** `cheddar` (Cheese), `braised_beef` (1 Meat).  
**Error:** no Nut; only 1 Meat.  
**Fix:** add nut + another meat, or change type.

---

## Other modeling issues (may not crash reasoner alone)

| Issue | Why it matters |
| --- | --- |
| `NoBeefSandwich` on page 1, **no definition** on page 2 | Incomplete schema |
| `HealthySandwich` requires **Seafood and exactly 1 Pork** | Odd “healthy” meaning; easy to break instances (see lightsandwich) |
| Typos: `macademia`, `kohrabi` | Naming quality (not logic) |
| `Egg` not in the `{Cheese, Vegetable, Meat, Nut, Sauce}` disjoint set | Egg can overlap those unless you add disjoints |
| `Salty` has **no** instances | Incomplete data only |

---

## Short answer table (exam style)

| # | Who / what | Error | Level |
| --- | --- | --- | --- |
| 1 | `islandsandwich` | 2 tastes + Functional `hasTaste` | Instance |
| 2 | `meatloversandwich` | 2 tastes + Functional | Instance |
| 3 | `meatloversandwich` | In Power **and** Value lists; fails Value | Instance / modeling |
| 4 | `lightsandwich` | Not exactly 1 pork; &lt;3 veg vs Healthy | Instance |
| 5 | `lunchsandwich` | 3 meats &gt; max 2 vs Normal | Instance |
| 6 | `proteinsandwich` | `hasCheese` ← sauce | Instance (range) |
| 7 | `lowcalsandwich` | `hasSauce` ← egg | Instance (range) |
| 8 | `mixvegsandwich` | 3 leaf &gt; max 2 vs Veggie | Instance |
| 9 | `bellpepper` | `hasTaste` but not Menu | Instance (domain) |
| 10 | `mcsandwich` | Missing nut / 2nd meat vs Power | Instance |

---

## OK examples (for contrast)

| Individual | Why it can work |
| --- | --- |
| `mixmeatsandwich` as Value | cheese, veg, 3 meats |
| `superbeefsandwich` as Power | walnut, ≥1 beef, ≥2 meat |
| `islandsandwich` as Seafood *(if one taste only)* | prawn+fish, no land meat |
