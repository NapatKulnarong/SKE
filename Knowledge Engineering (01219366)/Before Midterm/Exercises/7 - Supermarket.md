
---
## Class Hierarchy

```
Thing
	SupermarketCompany
	Branch
    Department
	    DryFoodDepartment
	    HouseholdGoodsDepartment
	    FreshProduceDepartment
	    BeveragesDepartment
	    PersonalCareDepartment
	Product
		FoodProduct
			DryFoodProduct
			FreshProduceProduct
			BeveragesProduct
		NonFoodProduct
			HouseholdGoodsProduct
				HouseholdCleaningProduct
			PersonalCareProduct
	ProductCategory
```

---

## Properties

### Object Properties

| Domain     | Property        | Range              |
| ---------- | --------------- | ------------------ |
| Branch     | operatedBy      | SupermarketCompany |
| Branch     | hasDepartment   | Department         |
| Department | belongsToBranch | Branch             |
| Department | stocks          | Product            |
| Product    | stockedBy       | Department         |
| Product    | hasCategory     | ProductCategory    |
| Department | offerCategory   | ProductCategory    |

### Data Properties

| Domain  | Property      | Range   |
| ------- | ------------- | ------- |
| Branch  | hasBranchCode | string  |
| Product | hasName       | string  |
| Product | hasPrice      | decimal |

---

## Class Restrictions

### Branch

```
Branch
SubClassOf
	Thing
	operatedBy exactly 1 SupermarketCompany
	hasBranchCode exactly 1 string
	hasDepartment min 1 DryFoodDepartment
	hasDepartment min 1 HouseholdGoodsDepartment
	hasDepartment only
		(DryFoodDepartment or HouseholdGoodsDepartment or 
		 FreshProduceDepartment or BeveragesDepartment or 
		 PersonalCareDepartment)
```

### Department

```
Department
SubClassOf
	Thing
	belongsToBranch exactly 1 Branch
	offerCategory min 5 ProductCategory
	
```

### DryFoodDepartment

```
DryFoodDepartment
SubclassOf
    Department
    stocks only DryFoodProduct
```

(HouseholdGoodsDepartment, FreshProduceDepartment, BeveragesDepartment, PersonalCareDepartment follow the identical pattern — same shape, just swap the department and product names.)

### HouseholdGoodsDepartment gets one extra line:

```
HouseholdGoodsDepartment
SubclassOf
    Department
    stocks only HouseholdProduct
    stocks some HouseholdCleaningProduct
```

### Product:

```
Product
SubclassOf
    Thing
    stockedBy exactly 1 Department
    hasCategory exactly 1 ProductCategory
    hasName exactly 1 string
    hasPrice exactly 1 Decimal [>= 0]
```

and so on...

---









### Depa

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