# [Homework] Design ontology — JJJ hotel restaurants

**Course:** Knowledge Engineering (01219366)  
**Source:** `After Midterm/References/13-Ex4-Homework-ออกแบบ ontology.pdf`  
**Type:** design homework (build / sketch an ontology)  
**Solution sketch:** [[Solutions/13 - Exercise 4|Solutions / Ex 4]]

---

## Page 1

![[13/ex4_page_1.png|900]]

### Restaurants of the JJJ hotel chain

- Three **service types**: Bar, Buffet restaurant, à la carte restaurant.
- Can also be classified by **ethnic cuisine**: Italian, French, Indian, Chinese, Japanese, Thai.  
  **Not all** restaurants are ethnic restaurants.
- Categorized by **number of seats**:
  - &lt; 20 → small-size restaurant  
  - 20–60 → medium-size restaurant  
  - &gt; 60 → large-scale restaurant  

### Chefs

Categories:

- Executive Chef  
- Sous Chef  
- Pastry Chef  
- Line Cook  
- Pantry Chef  
- Sauce Chef  
- Preparation chefs  
  - Butcher Chef  
  - Fish Chef  
  - Vegetable Chef  

Constraints:

- Sous chefs must be **older than 35**.  
- **Exactly one** executive chef per restaurant.  
- Each chef works in **only one** restaurant.  

### Wait-staff

- Work in **shifts**; can work in **multiple** restaurants (example: morning A, evening B).  
- Small restaurant: **≤ 5** wait-staff per shift.  
- Medium: **5–12** wait-staff per shift.  
- Large: **≥ 13** wait-staff per shift.  
- All wait-staff share the **nationality of the country** where the restaurant’s hotel is located.

---

## Page 2

![[13/ex4_page_2.png|900]]

- Chefs at **ethnic** restaurants must graduate from a culinary school of **that cuisine’s country** (e.g. Italian restaurant → graduated in Italy).  
- **Imported local ingredients** come from a local company in the ingredient’s **country of origin** (e.g. Thai basil → company in Thailand).  

### Featured dish types (defined-style)

- **Cheesy dishes:** menu items with **more than two kinds of cheese** as ingredients.  
- **Beef dishes:** menus whose **main protein** is **wagyu beef**.  
- **Seafood dishes:** **more than two kinds of seafood** as ingredients **and** seafood as **main** ingredient.  
- **Local dishes:** **main ingredients** from the country where the restaurant’s hotel is located.  

### Ingredient categories

- Meat → Beef, Pork, Poultry, Seafood, Processed meat  
- Vegetable *(add subclasses if useful)*  
- Fruit *(…)*  
- Dairy product *(…)*  
- Seasoning *(…)*  
- Carb *(…)*  
- Egg *(…)*  

---

## What you need to do

Design an ontology (classes, properties, restrictions / defined classes) that captures the knowledge above. Typical deliverable: Protégé file + short design notes / hierarchy sketch.

> [!tip] Design reminders
>
> - Multiple **cuts** on Restaurant (service type vs ethnic vs size) → don’t force one exclusive tree; use facets / parallel classifications / defined classes for size from seat count.  
> - **N-ary** for wait-staff shifts (person + restaurant + time interval).  
> - Functional / qualified cardinality for “one executive chef.”  
> - Defined classes for Cheesy / Beef / Seafood / Local dishes and for Small/Medium/Large by seats.
