
**Instructor:** Hutchatai Chanlekha  
**Sources:**
- `References/7-Inferred Class Hierarchy.pdf`
- `References/7-Inferred Class Hierarchy Exercise.pdf`
- `References/7-Menu Ontology Design Exercise.pdf`
- `References/7-Supermarket Ontology Design Exercise.pdf`

Week 7: reasoner classification (OWA + closure), then three design/classify exercises in the exam output format.

Salad and menu are done as exercise notes. SPARQL workshop problems (airports, cities, museums, Nobel, mountains, Thai PMs) sit as **Level 2** on [[6.1 - SPARQL Exam]].

## Outline

1. [[#1. Asserted vs inferred]]
2. [[#2. Why classify with a reasoner]]
3. [[#3. Primitive classes get no inferred children]]
4. [[#4. MyPizza and Open World]]
5. [[#5. Closure axiom]]
6. [[#6. `only` without `some`]]
7. [[#7. Exercise — salad inferred hierarchy]]
8. [[#8. Exercise — Thai menu ontology]]
9. [[#9. Exercise — GreenMart supermarket]]

---

## 1. Asserted vs inferred

A reasoner’s main service: test whether class A is a subclass of class B. Running that on every pair **computes the inferred class hierarchy**.

| Tree | Who built it |
| --- | --- |
| **Asserted** | you, by typing SubClass Of |
| **Inferred** | the reasoner, by subsumption |

Computing that tree = **classifying** the ontology (also checks inconsistencies).

- Protégé 4: Reasoner → **Classify…**
- Protégé 5: Reasoner → **Start reasoner**

---

## 2. Why classify with a reasoner

Benefit of OWL-DL: the machine maintains **multiple inheritance**. In large ontologies you cannot reliably keep “this class has many parents” by hand. The reasoner adds inferred subclasses (pizza example: several topping kinds appear **under** `VegetarianTopping` without you dragging them there). That keeps the ontology maintainable and cuts human error.

---

## 3. Primitive classes get no inferred children

> A reasoner will **never** place classes as subclasses of a **primitive** class (no necessary-and-sufficient conditions).

Why: matching φ is enough to enter A only when φ is **sufficient**. SubClass Of is necessary only — “members of A obey φ” does not mean “whoever obeys φ is in A.” Only **Equivalent To** (defined) classes collect inferred children.

---

## 4. MyPizza and Open World

Build `MyPizza` ⊑ `NamedPizza` with

```
hasTopping some AsparagusTopping
hasTopping some MushroomTopping
hasTopping some SpinachTopping
hasTopping some MozzarellaTopping
```

Those fillers are vegetarian. **MyPizza still does not classify under VegetarianPizza.**

VegetarianPizza on the slide is **defined**, e.g. Pizza and `not (hasTopping some FishTopping)` and `not (hasTopping some MeatTopping)` — or an `only` veg toppings form.

**Open World Assumption (OWA / OWR):** unsaid is **unknown**, not false. Until you say MyPizza has **no other** toppings, it **might** still have pepperoni. Missing meat ≠ no meat.

---

## 5. Closure axiom

To classify MyPizza as VegetarianPizza, add a **closure axiom** on `hasTopping`: a **universal (`only`)** whose filler is the **union of the existential fillers**.

```
hasTopping some AsparagusTopping
hasTopping some MushroomTopping
hasTopping some SpinachTopping
hasTopping some MozzarellaTopping
hasTopping only (AsparagusTopping or MushroomTopping or MozzarellaTopping or SpinachTopping)
```

Protégé: type `only` by hand, or right-click an existential → **Create closure axiom**.

---

## 6. `only` without `some`

A common error: MyPizza ⊑ NamedPizza with **only**

```
hasTopping only (Asparagus or Mushroom or Mozzarella or Spinach)
```

and **no** `some`. Universal includes **empty**: NamedPizzas that have only those toppings **or NamedPizzas with no toppings at all**. Pair `only` with `some` when the thing must exist.

---

---

## 9. Exercise — GreenMart supermarket

Domain (condensed): company with branches; unique branch code; each branch belongs to **exactly one** company. Five department types: Dry Food, Household Goods, Fresh Produce, Beverages, Personal Care. Every branch **must** have ≥1 Dry Food and ≥1 Household Goods; the other three optional; **only** these five types; each department belongs to exactly one branch. Each department offers **≥5** product categories. Products: Food (Dry / Fresh / Beverage) vs Non-Food (Household Goods / Personal Care); Household Cleaning ⊑ Household Goods Product. A department stocks **only** its matching product group; Household Goods **must** stock ≥1 cleaning product. Each product: exactly one department, one category, one name, one **non-negative** price.

**Tasks:** classes + hierarchy; object/data properties (domain/range); class descriptions (OWL restrictions).

```
Thing
    SupermarketCompany
    Branch
    Department
        DryFoodDepartment
        HouseholdGoodsDepartment
        FreshProduceDepartment
        BeverageDepartment
        PersonalCareDepartment
    ProductCategory
    Product
        FoodProduct
            DryFoodProduct
            FreshProduceProduct
            BeverageProduct
        NonFoodProduct
            HouseholdGoodsProduct
                HouseholdCleaningProduct
            PersonalCareProduct
```

| Domain | Property | Range | Characteristics |
| --- | --- | --- | --- |
| SupermarketCompany | hasBranch | Branch | inverse of belongsToCompany |
| Branch | belongsToCompany | SupermarketCompany | Functional |
| Branch | hasBranchCode | string | Functional |
| Branch | hasDepartment | Department | inverse of belongsToBranch |
| Department | belongsToBranch | Branch | Functional |
| Department | offersCategory | ProductCategory | — |
| Department | stocks | Product | inverse of stockedBy |
| Product | stockedBy | Department | Functional |
| Product | hasCategory | ProductCategory | Functional |
| Product | hasName | string | Functional |
| Product | hasPrice | decimal | Functional |

```
Branch  SubclassOf
    belongsToCompany exactly 1 SupermarketCompany
    hasBranchCode exactly 1 string
    hasDepartment some DryFoodDepartment
    hasDepartment some HouseholdGoodsDepartment
    hasDepartment only (DryFoodDepartment or HouseholdGoodsDepartment
                        or FreshProduceDepartment or BeverageDepartment
                        or PersonalCareDepartment)

Department  SubclassOf
    belongsToBranch exactly 1 Branch
    offersCategory min 5 ProductCategory

DryFoodDepartment  SubclassOf
    Department
    stocks only DryFoodProduct

HouseholdGoodsDepartment  SubclassOf
    Department
    stocks only HouseholdGoodsProduct
    stocks some HouseholdCleaningProduct

FreshProduceDepartment  SubclassOf
    Department
    stocks only FreshProduceProduct

BeverageDepartment  SubclassOf
    Department
    stocks only BeverageProduct

PersonalCareDepartment  SubclassOf
    Department
    stocks only PersonalCareProduct

Product  SubclassOf
    stockedBy exactly 1 Department
    hasCategory exactly 1 ProductCategory
    hasName exactly 1 string
    hasPrice exactly 1 decimal
    hasPrice some decimal [>=0]
```

Disjoint the five department types; Food vs Non-Food; the five product groups.

---

## Takeaways

- Classify = inferred tree. Only **defined** classes receive inferred children.
- OWA: `some` veg toppings ≠ vegetarian until **closure** `only (union of those some)`.
- `only` without `some` includes **nothing**.
- Exam salad: Equiv = parent. MUST not COULD. Five tricks: `some` open · `only`+disjoint closed · `min` only down · kind/disjoint-`some`s add · MeatTopping ≠ Meat.
- Menu: cooking-type classes + meat/spicy properties; dishes as individuals.
- GreenMart: numbers in the prose become `exactly` / `min` / `some` / `only` / `[>=0]`.
