# [Exercise] Inferred instances — Sandwich

**Course:** Knowledge Engineering (01219366)  
**Source:** `After Midterm/References/13-Ex3-โจทย์ inferred instance.pdf`  
**Type:** paper-based (what does the reasoner classify?)  
**Protégé file:** [[13-Ex3-Sandwich.ttl]] (open → start HermiT/Pellet → check inferred types)  
**Solution:** [[Solutions/13 - Exercise 3|Solutions / Ex 3]]

> Given the ontology (hierarchy, disjoints, properties, **defined** sandwich classes, individuals + facts), decide for each sandwich individual which **defined subclasses** it is inferred into (if any). Recall [[../Notes/12.1 - More on designing ontology|L12.1]] defined classes + [[../Notes/12.2 - Ontology Reasoning|OWA]].

---

## Schema + definitions

![[13/ex3_schema_hierarchy.png]]

![[13/ex3_defined_classes.png]]

> [!important] **`⊑` vs `≡`** — and what it is _not_
>
> Common mix-up: “`⊑` = exactly those fillers / no extras; `≡` = can have more.”  
> **Wrong.** How many fillers you may have is decided by **`some` / `min` / `max` / `exactly` / `only`**, not by `⊑` vs `≡`.
>
> | Restriction                      | “Can I have more?”                       |
> | -------------------------------- | ---------------------------------------- |
> | `min 2 Beef` or `some Beef`      | Yes — 3 beef still OK                    |
> | `exactly 2 Beef` or `max 2 Beef` | No — more beef breaks it                 |
> | `only Vegetable`                 | No non-veg fillers (closure / universal) |
>
> Same numbers work the same under `⊑` **or** `≡`. The difference is only **classification direction**:
>
> |                                 | **SubClass Of (`⊑`)**                                         | **Equivalent To (`≡`)**                                                 |
> | ------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- |
> | Says                            | Members of the class **must** match the condition (necessary) | Match the condition **⇔** you are in the class (necessary + sufficient) |
> | Extra fillers?                  | Allowed unless the axiom uses `max` / `exactly` / `only`      | Same                                                                    |
> | Matching individual auto-typed? | **No**                                                        | **Yes**                                                                 |
>
> ```text
> PowerSandwich ⊑ Sandwich and (hasFilling min 1 Beef) and …
>   → if typed PowerSandwich, must have ≥1 beef (can have 3)
>   → having ≥1 beef does NOT make you PowerSandwich
>
> PowerSandwich ≡ Sandwich and (hasFilling min 1 Beef) and …
>   → having ≥1 beef (+ other conjuncts) DOES make you PowerSandwich
>   → still can have 3 beef, because it said min 1, not exactly 1
> ```
>
> This exercise’s six types are **`≡`**, so matching individuals get those types.  
> **Exam:** “inferred into …?” → need **`≡`**. “Can it have more fillers?” → read **`min`/`max`/`exactly`/`only`**, not `⊑`/`≡`.
>
> (OWA is separate: `not (hasFilling some Beef)` still needs proof — see NoBeef tip below.)

---

## Individual facts

![[13/ex3_individual_facts.png]]

---

## What you need to do

For **each** individual above, list which of these it is **inferred** into (can be more than one, or none):

`VeggieSandwich` · `NoBeefSandwich` · `NormalSandwich` · `PowerSandwich` · `ValueSandwich` · `HealthySandwich`

> [!tip] Before you start
>
> 1. Count fillings by **class** (LeafVegetable vs Vegetable vs Meat vs Beef…).
> 2. `hasCheese` / `hasSauce` only count if asserted on those properties — cheese used as `hasFilling` does **not** satisfy `hasCheese some Cheese`.
> 3. **`NoBeefSandwich`** uses `not (hasFilling some Beef)` → under **OWA**, missing beef ≠ proven “no beef.” Mark carefully what a reasoner actually infers vs what looks true on paper.

| Sandwich        | Cheese      | Meat                | Nut      | Sauce      | Vegetable             |
| --------------- | ----------- | ------------------- | -------- | ---------- | --------------------- |
| VeggieSandwich  | —           | —                   | —        | —          | ≥2 Leaf, ≥4 Vegetable |
| NoBeefSandwich  | —           | **not** some Beef   | —        | —          | —                     |
| NormalSandwich  | some Cheese | some Meat           | —        | some Sauce | some Vegetable        |
| PowerSandwich   | —           | ≥1 Beef, ≥2 Meat    | some Nut | —          | —                     |
| ValueSandwich   | some Cheese | ≥3 Meat             | —        | —          | some Vegetable        |
| HealthySandwich | —           | ≥1 Seafood, ≤1 Pork | —        | —          | ≥3 Vegetable          |

---

## Solution

> 🟢 = rule passed · 🔴 = not passed  
> **Inferred** = every required cell for that class is 🟢 (reasoner-safe)  
> **NoBeef (paper)** = separate column: “no beef asserted on the sheet” — **not** counted as inferred under OWA

---

### `buffsandwich`

- **3 Beef:** `roast_beef`, `seared_beef`, `braised_beef`
- **1 Nut:** `macadamia`
- **2 RootVegetable:** `sweet_potato`, `carrot` → Leaf = 0, Veg = 2
- **Cheese / Sauce / Seafood / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🟢≥1 Beef, ≥2 Meat==    | ==🟢some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `PowerSandwich`
**NoBeef (paper):** ==🔴no==

---

### `chickandvegsandwich`

- **2 Chicken:** `fried_chicken`, `sousvide_chicken` → Meat = 2, Beef = 0
- **2 Leaf:** `butterhead`, `cabbage`
- **2 FruitVegetable:** `tomato`, `cucumber` → Veg = 4
- **Cheese / Sauce / Nut / Seafood / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🟢≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `VeggieSandwich`
**NoBeef (paper):** ==🟢yes==

---

### `lightsandwich`

- **1 Seafood:** `seared_fish`
- **1 Pork:** `roast_pork` → Meat = 2
- **2 Leaf:** `arugula`, `lettuce`
- **2 FruitVegetable:** `cucumber`, `tomato` → Veg = 4
- **Cheese / Sauce / Nut / Beef:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🟢≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🟢≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `HealthySandwich`, `VeggieSandwich`
**NoBeef (paper):** ==🟢yes==

---

### `lowcalsandwich`

- **2 Seafood (Fish):** `steamed_seabass`, `smoked_salmon` → Meat = 2
- **2 Leaf:** `arugula`, `lettuce`
- **1 Bulb:** `onion` → Veg = 3 · Leaf = 2
- **Cheese / Sauce / Nut / Beef / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🟢≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `HealthySandwich`
**NoBeef (paper):** ==🟢yes==  
_(Veggie fails: only 3 Vegetable)_

---

### `lunchsandwich`

- **2 Cheese (`hasCheese`):** `cheddar`, `mozzarella`
- **1 Beef:** `braised_beef` → Meat = 1
- **1 Sauce:** `salad_cream`
- **1 Leaf:** `lettuce` → Veg = 1
- **Nut / Seafood / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🟢some Cheese== | ==🟢some Meat==           | —              | ==🟢some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🟢some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `NormalSandwich`
**NoBeef (paper):** ==🔴no==

---

### `meatloversandwich`

- **2 Pork:** `braised_pork`, `grilled_pork`
- **2 Beef:** `seared_beef`, `braised_beef` → Meat = 4
- **1 Nut:** `almond`
- **Cheese / Sauce / Vegetable / Seafood:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🔴some Vegetable==        |
| PowerSandwich   | —                 | ==🟢≥1 Beef, ≥2 Meat==    | ==🟢some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🔴some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `PowerSandwich`
**NoBeef (paper):** ==🔴no==  
_(Healthy: 2 Pork > max 1)_

---

### `mcsandwich`

- **1 Nut:** `macadamia`
- **2 Beef:** `roast_beef`, `braised_beef`
- **1 Pork:** `braised_pork` → Meat = 3
- **2 Cheese as `hasFilling` only:** `gouda`, `cheddar` → **not** `hasCheese`
- **Sauce / Vegetable / Seafood:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🔴some Vegetable==        |
| PowerSandwich   | —                 | ==🟢≥1 Beef, ≥2 Meat==    | ==🟢some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🔴some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `PowerSandwich`
**NoBeef (paper):** ==🔴no==  
_(`hasFilling` cheese ≠ `hasCheese some Cheese`)_

---

### `mixmeatsandwich`

- **1 Cheese (`hasCheese`):** `mozzarella`
- **1 Sauce:** `ranch_dressing`
- **1 Chicken / 1 Pork / 1 Beef:** `roast_chicken`, `grilled_pork`, `braised_beef` → Meat = 3
- **1 Leaf + 1 FruitVegetable:** `lettuce`, `tomato` → Veg = 2 · Leaf = 1
- **Nut / Seafood:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🟢some Cheese== | ==🟢some Meat==           | —              | ==🟢some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🟢≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🟢some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `NormalSandwich`, `ValueSandwich`
**NoBeef (paper):** ==🔴no==

---

### `mixvegsandwich`

- **2 Leaf:** `lettuce`, `spinach`
- **Other veg:** `artichoke`, `sweet_potato`, `kohlrabi`, `onion`, `tomato` → Veg = 7 · Leaf = 2
- **Meat / Cheese / Sauce / Nut / Beef / Pork / Seafood:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🟢≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🔴some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `VeggieSandwich`
**NoBeef (paper):** ==🟢yes==

---

### `proteinsandwich`

- **1 Cheese (`hasCheese`):** `gouda`
- **2 Chicken + 1 Pork:** `roast_chicken`, `sousvide_chicken`, `grilled_pork` → Meat = 3 · Beef = 0
- **3 Leaf:** `arugula`, `lettuce`, `spinach` → Veg = 3 · Leaf = 3
- **Sauce / Nut / Seafood:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🟢some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🟢some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `ValueSandwich`
**NoBeef (paper):** ==🟢yes==  
_(Veggie: Veg = 3 < 4 · Normal: no Sauce)_

---

### `seafoodsandwich`

- **2 Seafood:** `seared_fish`, `panseared_prawn` → Meat = 2
- **2 Leaf:** `lettuce`, `spinach`
- **2 FruitVegetable:** `cucumber`, `sweetcorn` → Veg = 4
- **Cheese / Sauce / Nut / Beef / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🟢≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🟢**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🟢some Vegetable==        |
| PowerSandwich   | —                 | ==🔴≥1 Beef, ≥2 Meat==    | ==🔴some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🔴≥3 Meat==             | —              | —                | ==🟢some Vegetable==        |
| HealthySandwich | —                 | ==🟢≥1 Seafood, ≤1 Pork== | —              | —                | ==🟢≥3 Vegetable==          |

**Inferred:** `HealthySandwich`, `VeggieSandwich`
**NoBeef (paper):** ==🟢yes==

---

### `superbeefsandwich`

- **3 Beef:** `braised_beef`, `seared_beef`, `roast_beef` → Meat = 3
- **1 Nut:** `walnut`
- **Cheese / Sauce / Vegetable / Seafood / Pork:** none

| Sandwich        | Cheese            | Meat                      | Nut            | Sauce            | Vegetable                   |
| --------------- | ----------------- | ------------------------- | -------------- | ---------------- | --------------------------- |
| VeggieSandwich  | —                 | —                         | —              | —                | ==🔴≥2 Leaf, ≥4 Vegetable== |
| NoBeefSandwich  | —                 | ==🔴**not** some Beef==   | —              | —                | —                           |
| NormalSandwich  | ==🔴some Cheese== | ==🟢some Meat==           | —              | ==🔴some Sauce== | ==🔴some Vegetable==        |
| PowerSandwich   | —                 | ==🟢≥1 Beef, ≥2 Meat==    | ==🟢some Nut== | —                | —                           |
| ValueSandwich   | ==🔴some Cheese== | ==🟢≥3 Meat==             | —              | —                | ==🔴some Vegetable==        |
| HealthySandwich | —                 | ==🔴≥1 Seafood, ≤1 Pork== | —              | —                | ==🔴≥3 Vegetable==          |

**Inferred:** `PowerSandwich`
**NoBeef (paper):** ==🔴no==

---

## Quick answer key

| Sandwich              | Inferred (reasoner) | NoBeef (paper only) |
| --------------------- | ------------------- | ------------------- |
| `buffsandwich`        | Power               | ==🔴no==            |
| `chickandvegsandwich` | Veggie              | ==🟢yes==           |
| `lightsandwich`       | Healthy, Veggie     | ==🟢yes==           |
| `lowcalsandwich`      | Healthy             | ==🟢yes==           |
| `lunchsandwich`       | Normal              | ==🔴no==            |
| `meatloversandwich`   | Power               | ==🔴no==            |
| `mcsandwich`          | Power               | ==🔴no==            |
| `mixmeatsandwich`     | Normal, Value       | ==🔴no==            |
| `mixvegsandwich`      | Veggie              | ==🟢yes==           |
| `proteinsandwich`     | Value               | ==🟢yes==           |
| `seafoodsandwich`     | Healthy, Veggie     | ==🟢yes==           |
| `superbeefsandwich`   | Power               | ==🔴no==            |

> [!note] Do **not** answer `NoBeefSandwich` as inferred
>
> `NoBeefSandwich ≡ Sandwich and not (hasFilling some Beef)`.  
> Under **OWA**, “no beef listed on the sheet” ≠ proven “no beef.” A normal OWL reasoner usually **will not** classify into `NoBeefSandwich` without a negative assertion or closure.  
> Put **yes** in the NoBeef column only as a paper observation — keep it **out** of the Inferred column.

> [!tip] When it **would** become NoBeef
>
> `≡` only defines the meaning. Classification still needs **proof** of `not (hasFilling some Beef)`. That becomes provable if you also have e.g.:
>
> - a **negative** assertion: this sandwich does **not** have beef, or
> - a **closure**: `hasFilling only {…listed fillers…}` (nothing else is possible)
>
> Then the reasoner can infer `NoBeefSandwich`.

> [!abstract] One-liner for the exam
>
> `≡` = definition. Classification still needs **proof**. For `not …`, “not written down” is **not** proof under OWA → **don’t answer NoBeef** as inferred.

---

## Why Protégé won’t show `NoBeefSandwich` (math / models)

Classification is **entailment**, not “looks true on the sheet.”

**Definition**

\[
\texttt{NoBeefSandwich} \equiv \texttt{Sandwich} \sqcap \neg(\exists\,\texttt{hasFilling}.\texttt{Beef})
\]

So \(x\) is classified as NoBeef only if the KB **entails**:

\[
\mathcal{K} \models \texttt{Sandwich}(x) \;\land\; \neg\exists y\,(\texttt{hasFilling}(x,y) \land \texttt{Beef}(y))
\]

**What you actually asserted** (e.g. `mixvegsandwich`)

\[
\texttt{hasFilling}(x, \texttt{lettuce}),\;
\texttt{hasFilling}(x, \texttt{tomato}),\; \ldots
\]

No beef triples. Under **OWA**, that only means:

\[
\text{“we do not know a beef filler”}
\quad\not\Rightarrow\quad
\text{“there is no beef filler”}
\]

Formally: there still exist models of \(\mathcal{K}\) where some unknown \(y\) is beef and \(\texttt{hasFilling}(x,y)\). In those models the \(\neg\exists\) fails. Entailment requires the formula in **every** model, so:

\[
\mathcal{K} \not\models \neg\exists y\,(\texttt{hasFilling}(x,y) \land \texttt{Beef}(y))
\]

Hence HermiT/Pellet will **not** put \(x\) in NoBeef.

**When math would force it**

You need axioms that kill every model with a beef filler, e.g.:

- negative: \(\neg\texttt{hasFilling}(x,b)\) for all beef \(b\), or
- closure: \(\texttt{hasFilling}(x) \sqsubseteq \{v_1,\ldots,v_n\}\) with no beef in that set

Then every model satisfies \(\neg\exists\ldots\texttt{Beef}\), so entailment holds and NoBeef appears.

**One line:** missing evidence ≠ proof of \(\neg\exists\); OWL only classifies what is true in **all** models.

Drink

- Tea
- Coffee
- Milk
- ExpensiveDrink equi any drinks hasPrice > 100 baht

### Individuals (instances)

| Individual  | Asserted type | Facts          |
| ----------- | ------------- | -------------- |
| `latte1`    | `Coffee`      | `hasPrice 180` |
| `espresso1` | `Coffee`      | `hasPrice 65`  |
| `matcha1`   | `Tea`         | `hasPrice 160` |

A. ExpensiveDrink ⊑ Drink and (hasPrice some xsd:float[> 150]) (manual)

B. ExpensiveDrink ≡ Drink and (hasPrice some xsd:float[> 150]) (auto-add)

- latte1
- matcha1
