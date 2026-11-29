# Menu Ontology Design Exercise

![[Screenshot 2026-09-24 at 21.43.12.png|638]] ![[Screenshot 2026-09-24 at 21.43.37.png|394]]

==Icons: leafy = no meat; chicken; pig = pork; prawn; fish; chili = spicy.==

---

## Step 1: Scope and Competency Questions

- **Domain:** dishes on a Thai restaurant menu
- **Purpose:** help a customer decide what to order, given their constraints
- **Users:** customers, and restaurant staff who maintain the menu

|Question|What Ontology Must Know|
|---|---|
|1. I want to order <stir fried/soup/fried/spicy salad> dish, but I can't eat this certain meat. What should I order?|==dishCategory==, ==meatType==|
|2. I want to order <stir fried/soup/fried/spicy salad> dish, but I can't eat spicy food. What should I order?|==dishCategory==, ==isSpicy==|
|3. I want to eat this type of meat, what dishes should I order?|==meatType==|
|4. I am vegetarian, what can I order?|==meatType==|
|5. I am allergic to seafood, what can I order?|==meatType==|

Every question can be answered from three facts about a dish: its category, its meat, and whether it is spicy.

---

## Step 2: Reuse Existing Ontologies

Skipped: the menu is a small, self-contained domain.

---

## Step 3: Enumerate Terms

menu, dish, dish category, spicy salad dish, stir-fried dish, soup dish, fried dish, meat, chicken, pork, prawn, fish, seafood, no meat, vegetarian, spicy, allergy, customer, order, dish name

Individual dish names (ยำปลาทู, ต้มยำกุ้งน้ำข้น, …) are candidate individuals for Step 7.

---

## Step 4: Classes and Hierarchy

Approach: middle-out, starting from the central concepts `Dish` and `Meat`.

```
Thing
    Dish
        SpicySaladDish
        StirFriedDish
        SoupDish
        FriedDish
    Meat
        Seafood
        LandMeat
```

- The four dish subclasses are siblings on one cut (cooking method) and are disjoint.
- `Seafood` and `LandMeat` are siblings on one cut (where the meat comes from) and are disjoint. `Seafood` is needed because Q5 treats seafood as one category.
- Chicken, pork, prawn and fish are **not** classes. Each is one specific thing with no further members, so they are individuals (Step 7).
- Spicy is **not** a class. A dish can be soup and spicy, so putting `SpicyDish` beside `SoupDish` would mix two cuts (the Male/Student trap). It is a property.
- `customer`, `order`, `allergy` and `menu` are left out because no competency question needs them.

**Is-a test:** an instance of `StirFriedDish` is necessarily a `Dish`, and an instance of `Seafood` is necessarily `Meat`. This holds for every parent-child pair above.

---

## Step 5–6: Properties and Facets

| Domain | Property | Range   | Type   | Characteristics / Facets         |
| ------ | -------- | ------- | ------ | -------------------------------- |
| Dish   | hasMeat  | Meat    | object | Functional (max 1, zero allowed) |
| Dish   | isSpicy  | boolean | data   | Functional, exactly 1            |
| Dish   | hasName  | string  | data   | Functional, exactly 1            |

**Note:** ==**Functional**== = at most 1 value. `hasMeat` has no minimum because vegetarian dishes have no meat. "Exactly 1" = Functional + at least 1.

- All three properties attach to `Dish`, the most general class that always has them.
- Dish category needs no property; the four subclasses already represent it.
- `hasMeat` is an object property because `Meat` is a class and its values are individuals.
- Range is `Meat`, not a list of `Seafood, LandMeat`, because the children are already covered by is-a.

> [!tip] Remember! **Don't create a property if its value can be worked out from properties you already have. Express it as a defined class instead.**

### Defined classes (Equivalent To)

```
VegetarianDish   EquivalentTo  Dish and (not (hasMeat some Meat))
SeafoodFreeDish  EquivalentTo  Dish and (not (hasMeat some Seafood))
NonSpicyDish     EquivalentTo  Dish and (isSpicy value false)
```

These sit outside the hierarchy and are not subclasses of `Dish`. That is why there is no `isVegetarian` property: it can be derived from `hasMeat`.

---

## Step 7: Instances

```
Thing
    Dish
        SpicySaladDish
            # ยำหนังไก่ทอด
        StirFriedDish
            # ไก่ผัดเม็ดมะม่วง
            # หมูผัดพริกไทยดำ
            # ผัดผักบุ้งไฟแดง
        SoupDish
            # ต้มยำกุ้งน้ำใส
            # แกงจืดสาหร่ายผักกาดขาว
        FriedDish
            # ปลากะพงทอดน้ำปลา
    Meat
        Seafood
            # Fish
            # Prawn
        LandMeat
            # Pork
            # Chicken
```

`#` = individual (instance).

**Dish individuals**

Each dish is an instance of its category subclass. Property values come from the icons on the menu.

|Individual (hasName)|Class|hasMeat|isSpicy|
|---|---|---|---|
|ยำหนังไก่ทอด|SpicySaladDish|Chicken|true|
|ไก่ผัดเม็ดมะม่วง|StirFriedDish|Chicken|false|
|หมูผัดพริกไทยดำ|StirFriedDish|Pork|false|
|ผัดผักบุ้งไฟแดง|StirFriedDish|(none)|true|
|ต้มยำกุ้งน้ำใส|SoupDish|Prawn|true|
|แกงจืดสาหร่ายผักกาดขาว|SoupDish|(none)|false|
|ปลากะพงทอดน้ำปลา|FriedDish|Fish|false|

**Explanation**

- Each dish is an instance of one category subclass, and its meat is one of the shared meat individuals. All chicken dishes point to the same `Chicken`.
- Vegetarian dishes have no `hasMeat` value, which the facet (Functional, minimum 0) allows.
- Every dish has an `isSpicy` value, including `false`, because the facet is exactly 1.

**Check against the competency questions**

Each CQ is a Protégé **DL Query** (Manchester, tab = Instances). Swap the category class or the meat individual for other customers. SPARQL is unnecessary here: the class expression *is* the query.

| CQ | Example | DL Query | Instances returned |
|---|---|---|---|
| Q1 | stir-fried, no pork | `StirFriedDish and not (hasMeat value Pork)` | ไก่ผัดเม็ดมะม่วง, ผัดผักบุ้งไฟแดง |
| Q2 | stir-fried, no spicy | `StirFriedDish and (isSpicy value false)` | ไก่ผัดเม็ดมะม่วง, หมูผัดพริกไทยดำ |
| Q3 | I want chicken | `hasMeat value Chicken` | ยำหนังไก่ทอด, ไก่ผัดเม็ดมะม่วง |
| Q4 | vegetarian | `VegetarianDish` | ผัดผักบุ้งไฟแดง, แกงจืดสาหร่ายผักกาดขาว |
| Q5 | no seafood | `SeafoodFreeDish` | all dishes except ต้มยำกุ้งน้ำใส and ปลากะพงทอดน้ำปลา |

Q1 / Q2 use the category class plus a property (`hasMeat` or `isSpicy`). Q3 is `hasMeat` alone. Q4 / Q5 use the defined classes derived from `hasMeat`.

> [!warning] OWA on the leafy dishes
> A missing `hasMeat` is unknown, not “no meat.” To make Q1 / Q4 / Q5 actually return ผัดผักบุ้งไฟแดง and แกงจืดสาหร่ายผักกาดขาว, type those individuals `hasMeat only owl:Nothing` (same move as the pizza closure). Dishes that already have `hasMeat value Chicken` (etc.) plus Functional + `LandMeat` disjoint `Seafood` classify into `SeafoodFreeDish` without extra work.