# [Exercise] Test errors — Sandwich ontology

**Course:** Knowledge Engineering (01219366)  
**Source:** `After Midterm/References/13-Ex2-โจทย์ test error.pdf`  
**Type:** paper-based (find errors / inconsistencies)  
**Solution:** [[Solutions/13 - Exercise 2|Solutions / Ex 2]]

> Given the ontology below (hierarchy, disjoints, properties, defined sandwich classes, individuals), **find the errors** — especially things that make the ontology **inconsistent** at class or instance level (same skills as [[../Notes/12.2 - Ontology Reasoning|L12.2]]).

---

## Page 1 — Schema

![[13/ex2_page_1.png|900]]

### Class hierarchy (from the sheet)

```text
owl:Thing
  Taste
    Hot, Sweet, Salty
  Ingredient
    Egg
    Cheese
    Meat
      Beef, Chicken, Pork, Seafood
        Fish, Prawn          ← under Seafood
    Nut
    Sauce
    Vegetable
      BulbVegetable, FlowerVegetable, FruitVegetable,
      LeafVegetable, RootVegetable, StemVegetable
  Menu
    Sandwich
      SeafoodSandwich, HealthySandwich, NoBeefSandwich,
      NormalSandwich, PowerSandwich, ValueSandwich, VeggieSandwich
```

### Disjoint groups

| Group |
| --- |
| `Taste`, `Ingredient`, `Menu` |
| `Hot`, `Sweet`, `Salty` |
| `Cheese`, `Vegetable`, `Meat`, `Nut`, `Sauce` |
| `Beef`, `Chicken`, `Pork`, `Seafood` |
| `BulbVegetable`, `FlowerVegetable`, `FruitVegetable`, `LeafVegetable`, `RootVegetable`, `StemVegetable` |

### Object properties

| Property | Domain | Range | Characteristics |
| --- | --- | --- | --- |
| `hasTaste` | `Menu` | `Taste` | **Functional** |
| `hasCheese` | `Menu` | `Cheese` | |
| `hasFilling` | `Menu` | `Ingredient` | |
| `hasSauce` | `Menu` | `Sauce` | |

### Instances (typed on the sheet)

| Class           | Individuals                                                                |
| --------------- | -------------------------------------------------------------------------- |
| Hot             | `very_hot`, `medium_hot`, `mild_hot`                                       |
| Sweet           | `mild_sweet`                                                               |
| Egg             | `creamyscrambled_egg`, `fried_egg`, `hardboiled_egg`                       |
| Cheese          | `cheddar`, `gouda`, `mozzarella`, `swiss`                                  |
| Beef            | `braised_beef`, `roasted_beef`, `seared_beef`                              |
| Chicken         | `fried_chicken`, `roast_chicken`, `sousvide_chicken`                       |
| Pork            | `braised_pork`, `grilled_pork`, `roast_pork`                               |
| Fish            | `fried_fish`, `seared_fish`, `smoked_salmon`, `steamed_seabass`            |
| Prawn           | `grilled_prawn`, `panseared_prawn`                                         |
| Nut             | `almond`, `macademia`, `walnut`                                            |
| Sauce           | `Cheesesauce`, `mayonnaise`, `ranch_dressing`, `salad_cream`, `spicysauce` |
| BulbVegetable   | `garlic`, `leek`, `onion`                                                  |
| FlowerVegetable | `artichoke`, `broccoli`, `cauliflower`                                     |
| FruitVegetable  | `bellpepper`, `cucumber`, `sweetcorn`, `tomato`                            |
| LeafVegetable   | `arugula`, `butterhead`, `cabbage`, `lettuce`, `spinach`                   |
| RootVegetable   | `beet`, `carrot`, `radish`, `sweet_potato`, `turnip`                       |
| StemVegetable   | `asparagus`, `kohrabi`                                                     |
| ==🟡SeafoodSandwich== | `islandsandwich`, `lowcalsandwich`                                         |
| ==🟡HealthySandwich== | `lightsandwich`                                                            |
| ==🟡NormalSandwich==  | `lunchsandwich`                                                            |
| ==🟡PowerSandwich==   | `mcsandwich`, `meatloversandwich`, `superbeefsandwich`                     |
| ==🟡ValueSandwich==   | `mixmeatsandwich`, `proteinsandwich`, `meatloversandwich`                  |
| ==🟡VeggieSandwich==  | `mixvegsandwich`                                                           |

---

## Page 2 — Defined classes + individual facts

![[Screenshot 2026-11-30 at 16.44.00.png]]

![[Screenshot 2026-11-30 at 16.44.19.png]]

---

## What you need to do

1. List **errors** (inconsistency / wrong modeling) with short reasons.  
2. Say whether each is **class-level** or **instance-level** when relevant.  
3. Sketch a **fix** for each.

> [!tip] Before you start (L12.2)
>
> - **Functional** property → at most **one** value  
> - **Domain** of a property forces the subject into that class  
> - **Range** forces the object into that class  
> - Individual typed as a **defined class** must be able to satisfy the ≡ axioms  
> - Same individual listed under **two** classes that can’t both hold → trouble

---

## Per-individual facts (from the sheet)

Relevant global rules to keep in mind:

- `hasTaste` is **Functional** → at most **one** taste  
- `hasTaste` domain `Menu` · range `Taste`  
- `hasCheese` domain `Menu` · range `Cheese`  
- `hasFilling` domain `Menu` · range `Ingredient`  
- `hasSauce` domain `Menu` · range `Sauce`  
- Asserted sandwich type must satisfy that class’s **Equivalent To** (page 2)

---

### `islandsandwich`

- Type: `SeafoodSandwich`
- `hasFilling` `panseared_prawn`, `lettuce`, `seared_fish`, `sweetcorn`
- `hasTaste` `mild_sweet`, `medium_hot`
- Must satisfy `SeafoodSandwich` ≡  
  `Sandwich`  
  and `not (hasFilling some Beef)`  
  and `not (hasFilling some Chicken)`  
  and `not (hasFilling some Pork)`  
  and `(hasFilling some Seafood)`

**Problem**:
- `hasTaste` is Functional, which means each sandwich can have at most **one** taste — but `islandsandwich` has both `mild_sweet` and `medium_hot` → instance inconsistency.

--- 

### `meatloversandwich`

- Types listed: `PowerSandwich` **and** `ValueSandwich`
- `hasFilling` `braised_beef`, `braised_pork`, `almond`, `grilled_pork`
- `hasTaste` `medium_hot`, `mild_hot`
- Must satisfy `PowerSandwich` ≡  
  `Sandwich`  
  and `(hasFilling some Nut)`  
  and `(hasFilling min 1 Beef)`  
  and `(hasFilling min 2 Meat)`
- Must also satisfy `ValueSandwich` ≡  
  `Sandwich`  
  and `(hasCheese some Cheese)`  
  and `(hasFilling some Vegetable)`  
  and `(hasFilling min 3 Meat)`

**Problem**:
-  `hasTaste` is Functional, which means each sandwich can have at most **one** taste, same error as islandsandwish.
- `meatloversandwish` is also listed as `ValueSandwish` but it has no cheese, and vegetables.

---

### `lightsandwich`

- Type: `HealthySandwich`
- `hasFilling` `tomato`, `roast_pork`, `seared_fish`, `braised_pork`, `cucumber`
- `hasTaste` `mild_hot`
- Must satisfy `HealthySandwich` ≡  
  `Sandwich`  
  and `(hasFilling min 1 Seafood)`  
  and `(hasFilling min 3 Vegetable)`  
  and `(hasFilling exactly 1 Pork)`

**Problem:**
- `HealthySandwich` must have only one pork, `lightsandwich` have 2; `roast_pork` and `braised_pork`

---

### `lunchsandwich`

- Type: `NormalSandwich`
- `hasFilling` `roast_beef`, `roast_pork`, `roast_chicken`, `lettuce`
- `hasSauce` `salad_cream`
- `hasCheese` `cheddar`
- Must satisfy `NormalSandwich` ≡  
  `Sandwich`  
  and `(hasCheese some Cheese)`  
  and `(hasFilling max 2 Meat)`  
  and `(hasFilling some Vegetable)`  
  and `(hasSauce some Sauce)`

**Problem:**
- `NormalSandwich` allows `hasFilling max 2 Meat`, but `lunchsandwich` has 3 meats: `roast_beef`, `roast_pork`, `roast_chicken`

---

### `proteinsandwich`

- Type: `ValueSandwich`
- `hasFilling` `lettuce`, `seared_beef`, `arugula`, `grilled_pork`, `roast_chicken`
- `hasCheese` `cheesesauce`
- Must satisfy `ValueSandwich` ≡  
  `Sandwich`  
  and `(hasCheese some Cheese)`  
  and `(hasFilling some Vegetable)`  
  and `(hasFilling min 3 Meat)`

**Problem:**
- `hasCheese` has `Cheese` as a range, but `cheesesauce` is a sauce.

---

### `lowcalsandwich`

- Type: `SeafoodSandwich`
- `hasFilling` `arugula`, `steamed_seabass`, `smoked_salmon`
- `hasSauce` `creamyscrambled_egg`
- Must satisfy `SeafoodSandwich` ≡  
  `Sandwich`  
  and `not (hasFilling some Beef)`  
  and `not (hasFilling some Chicken)`  
  and `not (hasFilling some Pork)`  
  and `(hasFilling some Seafood)`

**Problem:** 
- `hasSauce creamyscrambled_egg` is wrong. since `creamyscrambled_egg` is `egg`, not `sauce`

---

### `mixvegsandwich`

- Type: `VeggieSandwich`
- `hasFilling` `onion`, `artichoke`, `lettuce`, `tomato`, `cabbage`, `spinach`, `kohlrabi`
- Must satisfy `VeggieSandwich` ≡  
  `Sandwich`  
  and `(hasFilling max 2 LeafVegetable)`  
  and `(hasFilling min 4 Vegetable)`

**Problem:**
- `hasFilling max 2 LeafVegetable`. 
- `lettuce`, `cabbage`, `spinach` → **3** LeafVegetable.  

---

### `bellpepper`

- Type: `FruitVegetable` (ingredient instance; **not** a sandwich type)
- `hasTaste` `mild_hot`

**Problem:**
- `hasTaste` has `Menu` as a domain, but `bellpepper` is `FruitVegetable`.

---

### `mcsandwich`

- Type: `PowerSandwich`
- `hasFilling` `cheddar`, `braised_beef`
- Must satisfy `PowerSandwich` ≡  
  `Sandwich`  
  and `(hasFilling some Nut)`  
  and `(hasFilling min 1 Beef)`  
  and `(hasFilling min 2 Meat)`

**Problem:**
- `hasFilling some Nut`      -> have none.
- `hasFilling min 2 Meat`  -> only have 1 meat

---
