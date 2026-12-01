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

| Cut | Pattern |
| --- | --- |
| Service type | Value partition: disjoint + covering under `ServiceTypeRestaurant` **or** three disjoint subclasses of `Restaurant` if every restaurant has exactly one service type |
| Ethnic | **Not** covering — some restaurants are not ethnic (`Restaurant` and not `EthnicRestaurant`) |
| Size | Defined from data property `numberOfSeats` |

**Size (paste Equivalent To)**

```text
SmallRestaurant  ≡ Restaurant and (numberOfSeats some xsd:integer[< 20])
MediumRestaurant ≡ Restaurant and (numberOfSeats some xsd:integer[>= 20, <= 60])
LargeRestaurant  ≡ Restaurant and (numberOfSeats some xsd:integer[> 60])
```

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

| Requirement | Model |
| --- | --- |
| Sous chef age &gt; 35 | `SousChef ⊑ age some xsd:integer[> 35]` (or defined ≡) |
| Exactly 1 executive chef / restaurant | `Restaurant ⊑ hasExecutiveChef exactly 1 ExecutiveChef` (+ functional inverse if useful) |
| Chef works in only one restaurant | `worksAt` Functional on `Chef` (or `Chef ⊑ worksAt exactly 1 Restaurant`) |
| Wait-staff: many restaurants / shifts | **Do not** use a single binary `worksAt` only — use n-ary (below) |
| Wait-staff nationality = hotel country | property chain / restriction: wait-staff `hasNationality` same as `Restaurant → inHotel → inCountry` |

### Wait-staff shift = n-ary (L11 ODP)

```text
ShiftAssignment
  forWaitStaff → WaitStaff
  forRestaurant → Restaurant
  onDate / startTime / endTime   (data props)
```

Cardinality of wait-staff **per shift** is hard in pure OWL (counting distinct staff on assignments). Practical homework options:

- Document as SWRL / application constraint, **or**  
- Simplified: `Shift` individual linked to restaurant + `hasWaitStaff max/min …` on that shift, with size-specific subclasses of `Shift` / restaurant.

Example sketch:

```text
SmallRestaurantShift  ⊑ hasWaitStaff max 5 WaitStaff
MediumRestaurantShift ⊑ hasWaitStaff min 5 WaitStaff  and  hasWaitStaff max 12 WaitStaff
LargeRestaurantShift  ⊑ hasWaitStaff min 13 WaitStaff
```

(Tie shift to restaurant size via defined classes / chains.)

---

## 3. Ethnic chef education & ingredient origin

```text
Chef --graduatedIn--> Country
Restaurant --servesCuisine--> Cuisine   (ItalianCuisine, …)
Cuisine --ofCountry--> Country
Ingredient --originCountry--> Country
Company --locatedIn--> Country
Ingredient --importedFrom--> Company
```

| Rule | Sketch |
| --- | --- |
| Ethnic restaurant chefs graduate in cuisine country | For each cuisine class, e.g. Italian restaurant: `hasChef only (graduatedIn value Italy)` or role-chain / defined restriction linking cuisine→country |
| Imported local ingredient from company in origin country | `importedFrom some (Company and locatedIn sameAs originCountry)` — often needs property chain `importedFrom o locatedIn` aligned with `originCountry`, or SWRL |

Keep the **example** level (Thai basil → Thailand) as individuals + chains in the write-up if full OWL is heavy.

---

## 4. Dish defined classes

```text
MenuItem
  hasIngredient → Ingredient
  hasMainProtein / hasMainIngredient → Ingredient   (separate props help “main”)
```

| Dish type | Equivalent To (sketch) |
| --- | --- |
| CheesyDish | `MenuItem and (hasIngredient min 3 Cheese)` — “more than two kinds” ≈ min 3 distinct cheeses (OWL counts fillers; ensure cheeses are different individuals) |
| BeefDish | `MenuItem and (hasMainProtein some WagyuBeef)` |
| SeafoodDish | `MenuItem and (hasIngredient min 3 Seafood) and (hasMainIngredient some Seafood)` |
| LocalDish | main ingredient’s `originCountry` = hotel’s country (chain through restaurant→hotel→country) |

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

---

## 6. Suggested object / data properties (core)

| Property | Domain → Range | Notes |
| --- | --- | --- |
| `numberOfSeats` | Restaurant → integer | size definitions |
| `worksAt` | Chef → Restaurant | functional |
| `hasExecutiveChef` | Restaurant → ExecutiveChef | exactly 1 |
| `hasChef` | Restaurant → Chef | |
| `inHotel` | Restaurant → Hotel | |
| `hotelInCountry` | Hotel → Country | |
| `hasNationality` | WaitStaff → Country | |
| `graduatedIn` | Chef → Country | |
| `hasIngredient` | MenuItem → Ingredient | |
| `hasMainProtein` | MenuItem → Ingredient | |
| `originCountry` | Ingredient → Country | |
| `importedFrom` | Ingredient → Company | |

---

## 7. Deliverable checklist

1. Hierarchy with **three restaurant cuts** handled cleanly  
2. Chef taxonomy + age / functional worksAt / exactly-1 executive  
3. ShiftAssignment (or documented n-ary) for wait-staff  
4. Defined Small/Medium/Large + Cheesy/Beef/Seafood/Local dishes  
5. Ingredient tree including meat subtypes  
6. Short note: what OWL can / can’t count (shifts, “kinds of cheese”) and any SWRL extras  

This is a **design sketch** — implement in Protégé as far as the course requires; prioritize clear cuts, cardinalities, and defined classes over modeling every chain perfectly.
