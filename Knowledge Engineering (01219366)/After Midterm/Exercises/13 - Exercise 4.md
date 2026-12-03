# Solutions — Ex 13.4 Homework design sketch (JJJ hotels)

**Exercise:** [[13 - Exercise 4|13 - Exercise 4]]  
**PDF:** `13-Ex4-Homework-ออกแบบ ontology.pdf`

Open-ended homework: one coherent design (not the only correct OWL). Screenshots of the brief:

![[13/ex4_page_1.png|650]]

![[13/ex4_page_2.png|650]]

---

## 1. Multiple cuts on `Restaurant` (don’t mix facets)

```text
Restaurant
  ├─ (service type — disjoint partition)
  │    Bar | BuffetRestaurant | AlaCarteRestaurant
  ├─ (ethnic — optional; not covering)
  │    EthnicRestaurant → Italian | French | Indian | Chinese | Japanese | Thai
  └─ (size — prefer DEFINED from seats, not asserted siblings only)
       SmallRestaurant | MediumRestaurant | LargeRestaurant
```

| Cut          | Pattern                                                                                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Service type | Value partition: disjoint + covering under `ServiceTypeRestaurant` **or** three disjoint subclasses of `Restaurant` if every restaurant has exactly one service type |
| Ethnic       | **Not** covering — some restaurants are not ethnic (`Restaurant` and not `EthnicRestaurant`)                                                                         |
| Size         | Defined from data property `numberOfSeats`                                                                                                                           |

**Size (paste Equivalent To)**

```text
SmallRestaurant  ≡ Restaurant and (numberOfSeats some xsd:integer[< 20])
MediumRestaurant ≡ Restaurant and (numberOfSeats some xsd:integer[>= 20, <= 60])
LargeRestaurant  ≡ Restaurant and (numberOfSeats some xsd:integer[> 60])
```

![[13/ex4_sol_small_restaurant_equiv.png]]

![[13/ex4_sol_medium_restaurant_equiv.png]]

![[13/ex4_sol_large_restaurant_equiv.png]]

![[13/ex4_sol_restaurant_size_prop.png]]

---

## 2. People: chefs & wait-staff

```text
Person
  Chef
    ExecutiveChef
    SousChef
    PastryChef
    LineCook
    PantryChef
    SauceChef
    PreparationChef
      ButcherChef | FishChef | VegetableChef
  WaitStaff
```

### Key axioms

| Requirement                            | Model                                                                                                |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Sous chef age &gt; 35                  | `SousChef ⊑ age some xsd:integer[> 35]` (or defined ≡)                                               |
| Exactly 1 executive chef / restaurant  | `Restaurant ⊑ hasExecutiveChef exactly 1 ExecutiveChef` (+ functional inverse if useful)             |
| Chef works in only one restaurant      | `worksAt` Functional on `Chef` (or `Chef ⊑ worksAt exactly 1 Restaurant`)                            |
| Wait-staff: many restaurants / shifts  | Use `Shift` + `hasWaitStaff` (below); not a Functional chef-style `worksAt` alone                    |
| Wait-staff nationality = hotel country | property chain / restriction: wait-staff `hasNationality` same as `Restaurant → inHotel → inCountry` |

### Wait-staff shift (n-ary via `Shift`)

OWL properties are only **binary**: one subject → one object. That is fine for chefs:

```text
worksAt(AnnChef, RestaurantA) ← 2 places; enough if they only ever work there
```

Wait-staff facts need **more than 2 places in one fact**, e.g.:

> On **Mon lunch**, **Restaurant A** is staffed by **Ann** and **Bob**.

| Piece        | Role in the fact |
| ------------ | ---------------- |
| Mon lunch    | which time slot  |
| Restaurant A | where            |
| Ann, Bob     | who              |

That is **3+ arguments for one row** → **n-ary**. You cannot stuff “Mon lunch + Restaurant A + Ann” into a single `worksAt(Ann, RestaurantA)` without losing the slot (and you cannot hang “max 5 wait-staff on a small restaurant’s shift” on the person).

**Fix:** turn the **row** into an individual (the hub), then hang binary links off it:

```text
Spreadsheet row                          OWL
─────────────────                        ─────────────────────────────
Mon lunch | RestA | Ann, Bob     →       Shift_s1  (the hub individual)
                                         Shift_s1 atRestaurant RestA
                                         Shift_s1 hasWaitStaff Ann
                                         Shift_s1 hasWaitStaff Bob
```

Same pattern as `RecipeItem` (recipe + ingredient + quantity) or `AwardReceipt` (person + award + year): **one fact, many columns → one hub class**.

```text
Shift
  atRestaurant → Restaurant   (Functional)  D: Shift, R: Restaurant
  hasWaitStaff → WaitStaff    (many)        D: Shift, R: WaitStaff


# mental path: Restaurant --> Shift --> Staff  (Shift = bridge)
# OWL arrows: both leave Shift (hub), not Restaurant
```

![[13/ex4_shift_bridge.svg|680]]

| Role | In the model |
| --- | --- |
| which slot | the `Shift` individual itself (Mon lunch) |
| where | 1 `Restaurant` via `atRestaurant` (Functional) |
| who | 1+ `WaitStaff` via `hasWaitStaff` (many) |

One fact = **1 Shift + 1 Restaurant + N WaitStaff**. Each OWL edge is still binary; the n-ary part is that they share one hub.

One `Shift` = one restaurant + one time slot. Same wait-staff on several shifts covers multi-restaurant work.

**Protégé order (set this first, then the min/max axioms):**

1. **Classes** under `Thing`: `Shift` (one shift slot at one restaurant).  
   Subclasses: `SmallRestaurantShift`, `MediumRestaurantShift`, `LargeRestaurantShift`.
2. **Object properties**
   - `atRestaurant`: Shift → Restaurant (**Functional**: one restaurant per shift)
   - `hasWaitStaff`: Shift → WaitStaff (not functional; many staff on one shift)
3. **Then** paste cardinality on the size-specific shift classes:

```text
SmallRestaurantShift  ⊑ hasWaitStaff max 5 WaitStaff
MediumRestaurantShift ⊑ hasWaitStaff min 5 WaitStaff  and  hasWaitStaff max 12 WaitStaff
LargeRestaurantShift  ⊑ hasWaitStaff min 13 WaitStaff
```

4. **Tie shift size to restaurant size** (pick one):
   - Defined: e.g. `SmallRestaurantShift ≡ Shift and (atRestaurant some SmallRestaurant)`, or  
   - Assert the shift’s type by hand when you create individuals.

![[13/ex4_small_resta_two_shifts.svg|680]]

Concrete: **RestA** is `SmallRestaurant` with **2** shifts (`Shift_s1`, `Shift_s2`). Each is a `SmallRestaurantShift`, so **each** must obey `hasWaitStaff max 5` on its own (not 5 total for the whole day).

Wait-staff at multiple restaurants: same person on **several** `Shift` individuals (do **not** make wait-staff `worksAt` Functional). Chefs keep Functional `worksAt`.

Without steps 1–2, the min/max lines have nowhere to hang.

![[13/ex4_sol_souschef_age.png]]

![[13/ex4_sol_exec_chef_exactly1.png]]

![[13/ex4_sol_worksat_functional.png]]

![[13/ex4_sol_small_restaurant_shift.png]]

![[13/ex4_sol_atrestaurant_functional.png]]

---

## 3. Ethnic chef education & imported ingredients

No `Cuisine` class. Ethnic subclasses (`ItalianRestaurant`, …) already name the cuisine; chefs use `graduatedInCuisineCountry` → `Country`.

**Chosen model:** use `originCountry` on ingredients you care about (paper’s “country of origin” + LocalDish). Import = supplier company in **that same** country. Assert origins only where needed; not on every taxonomy leaf.

**Protégé order (do in this sequence):**

1. **Create class `Country`** under `Thing`.  
   Add individuals: `Italy`, `France`, `India`, `China`, `Japan`, `Thailand`, … (match your ethnic subclasses).
2. **Create class `Company`** under `Thing` (importer / supplier).  
   Create `Ingredient` now if you do not have it yet (full tree in §5).
3. **Create object properties** (Domains → Ranges):

| Property | Domain → Range | Notes |
| --- | --- | --- |
| `graduatedInCuisineCountry` | Chef → Country | cuisine’s country (no `Cuisine` class) |
| `hasChef` | Restaurant → Chef | if not already created |
| `originCountry` | Ingredient → Country | paper’s country of origin; also LocalDish |
| `importedFrom` | Ingredient → Company | supplier |
| `locatedIn` | Company → Country | company site |

4. **Wire ethnic chef rule** on each ethnic subclass (no Cuisine hop):

```text
ItalianRestaurant  ⊑ hasChef only (graduatedInCuisineCountry value Italy)
FrenchRestaurant   ⊑ hasChef only (graduatedInCuisineCountry value France)
IndianRestaurant   ⊑ hasChef only (graduatedInCuisineCountry value India)
ChineseRestaurant  ⊑ hasChef only (graduatedInCuisineCountry value China)
JapaneseRestaurant ⊑ hasChef only (graduatedInCuisineCountry value Japan)
ThaiRestaurant     ⊑ hasChef only (graduatedInCuisineCountry value Thailand)
```

Paste under **SubClass Of** for each class. (`only` = all chefs must have trained in that cuisine’s country; OWA still allows “unknown” unless you close the world with individuals.)

5. **Wire imported local ingredient** (Thai basil example)

Do **not** treat one `importedFrom → ThaiHerbCo` fact as “the only exporter.” The paper only requires: supplier is **some** company **in Thailand**. Prefer a **class restriction with `some`**; use a named company only as an optional demo individual.

**A. Class for the ingredient** (Entities → Classes)

1. Create `ThaiBasil` under `Ingredient` (or Seasoning / Vegetable).
2. Paste under **SubClass Of** (not Equivalent To). 

```text
originCountry value Thailand and importedFrom some (Company and locatedIn value Thailand)
```

Do **not** put these in **Equivalent To** unless you intentionally want every ingredient that satisfies both to be classified as `ThaiBasil`. For the homework rule, **SubClass Of** is enough.

Meaning: Thai basil originates in Thailand, and is imported from **at least one** company located in Thailand. Keep `importedFrom` **not** Functional.

**B. Optional demo individuals** (only to show a concrete supplier; add more companies if you want)

| Individual | Types | Property assertions |
| --- | --- | --- |
| `Thailand` | `Country` | |
| `ThaiHerbCo` | `Company` | `locatedIn` → `Thailand` |
| `ThaiHerbCo2` | `Company` | `locatedIn` → `Thailand` (second supplier; proves “not only one”) |
| `basilLot1` | `ThaiBasil` | `importedFrom` → `ThaiHerbCo` |
| `basilLot2` | `ThaiBasil` | `importedFrom` → `ThaiHerbCo2` |

Lots / batches can name different companies; the **class** axiom still allows any Thai company.

**C. Optional property chain** (infer origin from company path)

On object property **`originCountry`** → **SuperProperty Of (Chain)** → `importedFrom` then `locatedIn`  
i.e. `importedFrom o locatedIn` ⊑ `originCountry`

Then a lot with only `importedFrom` + company’s `locatedIn` can get **inferred** `originCountry`. If you already put `originCountry value Thailand` on the class (step A), the chain is extra / for the write-up.

> [!tip] `some` vs one named company
> - **Class:** `importedFrom some (Company and locatedIn value Thailand)` = correct reading of the paper.
> - **One individual** `ThaiBasil importedFrom ThaiHerbCo` = one example link only; fine for a screenshot, wrong if read as “sole exporter.”

```text
Chef --graduatedInCuisineCountry--> Country
EthnicRestaurant --hasChef--> Chef
ThaiBasil ⊑ originCountry value Thailand
ThaiBasil ⊑ importedFrom some (Company and locatedIn value Thailand)
```

![[13/ex4_sol_country_individuals.png]]

![[13/ex4_sol_company_individuals.png]]

![[13/ex4_sol_importedfrom_property.png]]

![[13/ex4_sol_chinese_restaurant_chef.png]]

![[13/ex4_sol_thaibasil.png]]


---

## 4. Dish defined classes

**New class:** create **`DishMenu`** under `Thing` (base for menu dishes; name can be `DishType` if you prefer).  
Cheesy / Beef / Seafood / Local are **defined subclasses** of `DishMenu` (`≡`, like Small/Medium/Large), not a hand-asserted partition like service type.

**Protégé order:**

1. **Classes:** `DishMenu` under `Thing`.  
   Under it: `CheesyDish`, `BeefDish`, `SeafoodDish`, `LocalDish`.
2. **Also need** (if missing): `Cheese` ⊑ `DairyProduct`, `WagyuBeef` ⊑ `Beef`, `Seafood` under Meat; props below.
3. **Object properties:**

| Property | Domain → Range | Notes |
| --- | --- | --- |
| `hasIngredient` | DishMenu → Ingredient | not Functional |
| `hasMainProtein` | DishMenu → Ingredient | beef dishes |
| `hasMainIngredient` | DishMenu → Ingredient | seafood / local “main” |

4. **Paste under Equivalent To** (defined classes; use ≡ so the reasoner classifies dishes):

```text
CheesyDish  ≡ DishMenu and (hasIngredient min 3 Cheese)
BeefDish    ≡ DishMenu and (hasMainProtein some WagyuBeef)
SeafoodDish ≡ DishMenu and (hasIngredient min 3 Seafood) and (hasMainIngredient some Seafood)
```

“More than two kinds” ≈ `min 3` distinct fillers (use different cheese / seafood individuals).

**LocalDish** (needs restaurant→hotel→country; sketch):

```text
LocalDish ≡ DishMenu and (hasMainIngredient some (originCountry some Country))
```

Full “same country as this restaurant’s hotel” usually needs a property chain or per-hotel examples in the write-up; asserting main ingredient `originCountry` = hotel country on individuals is enough for homework.

```text
DishMenu
  CheesyDish   (≡ …)
  BeefDish     (≡ …)
  SeafoodDish  (≡ …)
  LocalDish    (≡ …)
```

---

## 5. Ingredient taxonomy

```text
Ingredient
  Meat
    Beef | Pork | Poultry | Seafood | ProcessedMeat
  Vegetable   (+ subclasses you choose)
  Fruit
  DairyProduct   (fix “Diary” typo)
  Seasoning
  Carb
  Egg
```

Add `WagyuBeef ⊑ Beef` for beef dishes.  
Cheese under `DairyProduct` (and usable in cheesy dishes).
![[13/ex4_sol_ingredient_cheese.png]]

![[13/ex4_sol_beefdish.png]]

![[13/ex4_sol_cheesydish.png]]

![[13/ex4_sol_localdish.png]]

![[13/ex4_sol_seafooddish.png]]

![[13/ex4_sol_hasingredient.png]]

---

## 6. Final class hierarchy (Protégé)

As implemented (`DishMenu` = dish base; ≡ marks defined classes). Size classes also appear under `Size` and as direct children of `Restaurant` (normal when they have two parents).

![[13/ex4_sol_final_hierarchy.png|344]]

```text
owl:Thing
  Company
  Country
  DishMenu
    BeefDish          (≡)
    CheesyDish        (≡)
    LocalDish         (≡)
    SeafoodDish       (≡)
  Ingredient
    Carb
    DairyProduct
      Cheese
    Egg
    Fruit
    Meat
      Beef
        WagyuBeef
      Pork
      Poultry
      ProcessedMeat
      Seafood
    Seasoning
    ThaiBasil
    Vegetable
  Person
    Chef
    WaitStaff
  Restaurant
    EthnicRestaurant
      ChineseRestaurant
      FrenchRestaurant
      IndianRestaurant
      ItalianRestaurant
      JapaneseRestaurant
      ThaiRestaurant
    LargeRestaurant   (≡)
    MediumRestaurant  (≡)
    ServiceType
      AlaCarteRestaurant
      BarRestaurant
      BuffetRestaurant
    Size
      LargeRestaurant   (≡)
      MediumRestaurant  (≡)
      SmallRestaurant   (≡)
    SmallRestaurant   (≡)
  Shift
    LargeRestaurantShift   (≡)
    MediumRestaurantShift  (≡)
    SmallRestaurantShift   (≡)
```

> [!tip] Expand under `Chef`
> The tree above matches the screenshot. Chef subtypes (Executive / Sous / …) and PreparationChef children may sit under `Chef` but were collapsed here.

---

## 7. Suggested object / data properties (core)

| Property | Domain → Range | Notes |
| --- | --- | --- |
| `numberOfSeats` | Restaurant → integer | size definitions |
| `worksAt` | Chef → Restaurant | functional |
| `hasExecutiveChef` | Restaurant → ExecutiveChef | exactly 1 |
| `hasChef` | Restaurant → Chef | |
| `inHotel` | Restaurant → Hotel | |
| `hotelInCountry` | Hotel → Country | |
| `hasNationality` | WaitStaff → Country | |
| `graduatedInCuisineCountry` | Chef → Country | cuisine’s country; not a Cuisine class |
| `hasIngredient` | DishMenu → Ingredient | |
| `hasMainProtein` | DishMenu → Ingredient | |
| `hasMainIngredient` | DishMenu → Ingredient | |
| `originCountry` | Ingredient → Country | country of origin + LocalDish |
| `importedFrom` | Ingredient → Company | supplier; must sit in origin country |
| `locatedIn` | Company → Country | company country |

---

## 8. Deliverable checklist

1. Hierarchy with **three restaurant cuts** handled cleanly  
2. Chef taxonomy + age / functional worksAt / exactly-1 executive  
3. `Shift` + `atRestaurant` / `hasWaitStaff` + size min/max for wait-staff  
4. Defined Small/Medium/Large + Cheesy/Beef/Seafood/Local dishes  
5. Ingredient tree including meat subtypes  
6. Short note: what OWL can / can’t count (shifts, “kinds of cheese”) and any SWRL extras  

This is a **design sketch** — implement in Protégé as far as the course requires; prioritize clear cuts, cardinalities, and defined classes over modeling every chain perfectly.
