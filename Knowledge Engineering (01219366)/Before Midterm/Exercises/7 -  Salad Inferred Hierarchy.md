
**What this section is:** a **paper exam**. You do **not** open Protégé. The two pictures + disjoint rows are the **question**. The 4-row table at the bottom is the **answer**. The bullets in between are the **working** (why each child sits under that parent).

**What they give you**

1. Asserted tree (yellow dots) — what you typed as SubClass Of.  
2. Restriction cards — `Equivalent To` = defined; `SubClass Of` = primitive.  
3. Disjoint rows — same row ⇒ cannot overlap.

**What you hand in** (their example format):

| Parent Class | Inferred subclasses |
| --- | --- |
| ClassA | ClassB, ClassC, ClassD |

Only **defined** classes (`Equivalent To`) go in the Parent column. Primitive salads (Beef Salad, Chicken Salad, …) never sit there — the reasoner will not invent children for them.

`Salad` already has `hasDressing some Dressing` and `hasVeggie some Vegetable` — every salad inherits those. `MeatTopping` ⊑ Topping, disjoint from `Meat`.

![[Screenshot 2026-09-24 at 19.09.02.png|527]]![[Screenshot 2026-09-24 at 19.09.47.png|522]]


**Disjoint (same row)**

- Dressing, Meat, Topping, Vegetable, Egg  
- CreamyDressing, LowCalDressing  
- Beef, Chicken, Seafood, Pork  
- Bean, HerbVeggies, RootVeggies, LettuceVeggies, Grain, MarrowVeggies, CruciferousVeggies  

---

### Exam room

Do **not** start from Beef Salad. Recite the tricks, then run the loop.

#### The 5 tricks (memorise this, not the 17×8 grid)

**MUST, not COULD.** A child sits under a parent only if every instance is already forced into the parent’s boxes.

| # | Trick | Remember as | Exam use |
| --- | --- | --- | --- |
| 1 | **`some` is open** | “at least one — maybe more” | `hasMix some Egg` ≠ no Meat. Missing `hasMix` ≠ no Meat (OWA). |
| 2 | **`only` + disjoint is closed** | “lid + lock” | `hasMix only Egg` + Egg ⊥ Meat ⇒ no Meat, no MeatTopping. `some` is not the lid. |
| 3 | **`min` only goes down** | “4 counts as 3, not the reverse” | `min 4 Vegetable` ⇒ Mix Veggie Salad. `min 3` ⇏ Super Veggie Salad. |
| 4 | **kind counts / disjoint `some`s add** | “Lettuce is a Vegetable; 3 siblings = 3” | `min 3 LettuceVeggies` ⇒ `min 3 Vegetable`. `min 4 Grain` ⇒ `min 4 Vegetable`. Bean+Grain+LettuceVeggies (disjoint) ⇒ min 3, **not** 4. |
| 5 | **label ≠ parent type** | “MeatTopping is Topping” | Beef+Pork+MeatTopping = 2 Meat + 1 Topping, not `min 3 Meat`. |

Two extras that fall out of 1–2:

- `only A` ⇒ `only (A or B)`. Reverse is false (Healthy Salad allows Chicken ⇒ not LowCal Salad).
- `only LowCalDressing` + Salad’s `some Dressing` + CreamyDressing ⊥ LowCalDressing ⇒ `some LowCalDressing`.

Grey out on every card the **exact** Salad lines: `hasDressing some Dressing`, `hasVeggie some Vegetable`. Keep any stronger line (`only`, `min`, `LowCalDressing`).

#### The loop (5 steps)

1. **Tick the 2nd line** of each salad card. `Equivalent To` = parent. `SubClass Of` = child only. Piles are not printed — you make them. Other Equivalent To salads still go in the 17 (Super Veggie Salad under Mix Veggie Salad).
2. **Write each parent’s leftover boxes** (after greying Salad defaults).
3. **Each parent × the other 17 salads.** Question: must every child-instance meet **every** box? Instant No if the card never mentions that property/`min`. Slow down only for `min` / `only` / disjoint (tricks 2–5). All 17 No ⇒ do not write that parent.
4. **Stuck?** Use the 5-trick table. Do not invent a 6th pass.
5. **Hand in** only parents that got at least one Yes.

This sheet’s 8 parents (from the grid, not a printed list): Mix Veggie Salad, Super Veggie Salad, Vegetarian Salad, Protein Salad, Grain Salad, Healthy Salad, Value Salad, LowCal Salad.

| Parent | Leftover boxes |
| --- | --- |
| Mix Veggie Salad | `hasVeggie min 3 Vegetable` |
| Super Veggie Salad | `hasVeggie min 4 Vegetable` |
| Vegetarian Salad | `not (hasMix some Meat)` **and** `not (hasMix some MeatTopping)` |
| Protein Salad | `hasMix some Chicken` **and** `hasMix min 3 Meat` |
| Grain Salad | `hasMix some Meat` **and** `hasVeggie min 4 Grain` |
| Healthy Salad | `hasMix some Egg` **and** `hasDressing only LowCalDressing` **and** `hasMix only (Chicken or Egg or Seafood)` **and** `hasVeggie min 3 Vegetable` |
| Value Salad | `hasMix some Meat` **and** `hasMix some Topping` |
| LowCal Salad | `hasDressing some LowCalDressing` **and** `hasMix only (Egg or Seafood)` |

Speed filter follows the **parent’s** boxes. Vegetarian Salad: only reason the `hasMix only …` cards; no `hasMix` = instant No (trick 1), `some` Meat = instant No. Mix Veggie Salad: only reason cards with veg `min` or several disjoint veg `some`.

Worked scan: **3a–3h**. In the room, only write the Yes names.

**3a. Parent = Mix Veggie Salad** · box: `hasVeggie min 3 Vegetable`

| Child                                                                                                                                        | What the card forces on veg                                  | Forces min 3 Vegetable?                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| Super Veggie Salad                                                                                                                           | `hasVeggie min 4 Vegetable`                                  | **Yes** — 4 ≥ 3                                                       |
| Grain Salad                                                                                                                                  | `hasVeggie min 4 Grain`                                      | **Yes** — Grain ⊑ Vegetable, so min 4 Grain ⇒ min 4 Vegetable ⇒ min 3 |
| Green Salad                                                                                                                                  | `hasVeggie min 3 LettuceVeggies`                             | **Yes** — LettuceVeggies ⊑ Vegetable                                  |
| Egg Salad                                                                                                                                    | `hasVeggie some Bean` + `some Grain` + `some LettuceVeggies` | **Yes** — those three are disjoint ⇒ min 3 Vegetable                  |
| Healthy Salad                                                                                                                                | `hasVeggie min 3 Vegetable`                                  | **Yes** — same box                                                    |
| Salad                                                                                                                                        | `hasVeggie some Vegetable`                                   | No — min 1 only                                                       |
| Vegetarian Salad                                                                                                                             | `hasVeggie some Vegetable`                                   | No — min 1 only                                                       |
| LowCal Salad                                                                                                                                 | `hasVeggie some Vegetable`                                   | No — min 1 only                                                       |
| Value Salad / Protein Salad / Beef Salad / Chicken Salad / Pork Salad / Cheesy Salad / NonVegetarianSalad / Power Meat Salad / Seafood Salad | only Salad’s `hasVeggie some Vegetable`                      | No — min 1 only                                                       |

Inferred under Mix Veggie Salad: **Super Veggie Salad, Grain Salad, Green Salad, Egg Salad, Healthy Salad**

**3b. Parent = Super Veggie Salad** · box: `hasVeggie min 4 Vegetable`

| Child | What the card forces on veg | Forces min 4 Vegetable? |
| --- | --- | --- |
| Grain Salad | `hasVeggie min 4 Grain` | **Yes** — min 4 Grain ⇒ min 4 Vegetable |
| Mix Veggie Salad | `min 3 Vegetable` | No — 3 ≱ 4 |
| Green Salad | `min 3 LettuceVeggies` | No — 3 ≱ 4 |
| Egg Salad | 3 disjoint veg `some` | No — that is min 3, not 4 |
| Healthy Salad | `min 3 Vegetable` | No |
| everyone else | `some Vegetable` | No |

Inferred under Super Veggie Salad: **Grain Salad**

**3c. Parent = Vegetarian Salad** · boxes: `not (hasMix some Meat)` **and** `not (hasMix some MeatTopping)`

| Child                                                                                                                        | What the card forces on mix                   | Both “not Meat” and “not MeatTopping”?                         |
| ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------------------------------- |
| Egg Salad | `hasMix only Egg` + `hasMix some Egg` | **Yes** — `only Egg` ⇒ every mix is Egg; Egg ⊥ Meat and ⊥ Topping ⇒ no Meat, no MeatTopping (rule 2) |
| Mix Veggie Salad / Super Veggie Salad / Green Salad / Grain Salad                                                            | no `hasMix` axiom                             | No — OWA, a member **might** still have Beef                   |
| Healthy Salad                                                                                                                | `hasMix only (Chicken or Egg or Seafood)`     | No — Chicken and Seafood **are** Meat                          |
| LowCal Salad                                                                                                                 | `hasMix only (Egg or Seafood)`                | No — Seafood is Meat                                           |
| Seafood Salad                                                                                                                | `hasMix some Seafood`                         | No — Seafood ⊑ Meat                                            |
| Beef Salad / Chicken Salad / Pork Salad / Cheesy Salad / NonVegetarianSalad / Power Meat Salad / Protein Salad / Value Salad | `hasMix some` Meat (or Beef / Chicken / Pork) | No — they **have** Meat                                        |

Inferred under Vegetarian Salad: **Egg Salad**

**3d. Parent = Protein Salad** · boxes: `hasMix some Chicken` **and** `hasMix min 3 Meat`

| Child | What the card forces on mix | Both boxes? |
| --- | --- | --- |
| Chicken Salad | `hasMix some Chicken` | No — that is min 1 Meat, not min 3 |
| Power Meat Salad | `some Beef` + `some Pork` + `some MeatTopping` | No — MeatTopping ≠ Meat (2 Meat, no Chicken) |
| Healthy Salad | `some Egg` + `only (Chicken or Egg or Seafood)` | No — Egg is not Chicken; does not force `some Chicken` or min 3 Meat |
| everyone else | no `min 3 Meat` | No |

Inferred under Protein Salad: **(none — skip this parent)**

**3e. Parent = Grain Salad** · boxes: `hasMix some Meat` **and** `hasVeggie min 4 Grain`

| Child | Grain count | Forces min 4 Grain **and** some Meat? |
| --- | --- | --- |
| Super Veggie Salad | `min 4 Vegetable` (not Grain) | No — Vegetable ≠ Grain |
| Egg Salad | `hasVeggie some Grain` | No — min 1 Grain, and mix is only Egg (Egg ⊥ Meat) |
| everyone else | no `min 4 Grain` | No |

Inferred under Grain Salad: **(none — skip this parent)**

**3f. Parent = Healthy Salad** · boxes: `hasMix some Egg` **and** `hasDressing only LowCalDressing` **and** `hasMix only (Chicken or Egg or Seafood)` **and** `hasVeggie min 3 Vegetable`

| Child | Missing box | All four? |
| --- | --- | --- |
| Egg Salad | dressing is `hasDressing some LowCalDressing`, not `only` | No — OWA, could also have CreamyDressing |
| Seafood Salad | no `hasMix some Egg`; veg only min 1 | No |
| LowCal Salad | no `some Egg`; veg only min 1 | No |
| Mix Veggie Salad / Green Salad / Super Veggie Salad | no Egg, no `only LowCalDressing` | No |
| everyone else | meat that is not Chicken/Egg/Seafood, or missing Egg | No |

Inferred under Healthy Salad: **(none — skip this parent)**

**3g. Parent = Value Salad** · boxes: `hasMix some Meat` **and** `hasMix some Topping`

| Child              | Meat?                         | Topping?                     | Both?   |
| ------------------ | ----------------------------- | ---------------------------- | ------- |
| Pork Salad         | `hasMix some Pork`            | `hasMix some MeatTopping`    | **Yes** |
| Power Meat Salad   | `some Beef` + `some Pork`     | `some MeatTopping`           | **Yes** |
| Cheesy Salad       | `hasMix exactly 1 Meat`       | `hasMix min 3 CheeseTopping` | **Yes** |
| Beef Salad         | `some Beef`                   | —                            | No      |
| Chicken Salad      | `some Chicken`                | —                            | No      |
| NonVegetarianSalad | `some Meat`                   | —                            | No      |
| Seafood Salad      | `some Seafood`                | —                            | No      |
| Protein Salad      | `some Chicken` + `min 3 Meat` | —                            | No      |
| Grain Salad        | `some Meat`                   | —                            | No      |
| Egg Salad          | mix is Egg (⊥ Meat)           | —                            | No      |
| everyone else      | no forced Meat + Topping pair |                              | No      |

Inferred under Value Salad: **Pork Salad, Power Meat Salad, Cheesy Salad**

**3h. Parent = LowCal Salad** · boxes: `hasDressing some LowCalDressing` **and** `hasMix only (Egg or Seafood)`

| Child | LowCalDressing? | mix only Egg or Seafood? | Both? |
| --- | --- | --- | --- |
| Egg Salad | `hasDressing some LowCalDressing` | `hasMix only Egg` ⊆ Egg or Seafood | **Yes** |
| Seafood Salad | `hasDressing only LowCalDressing` + Salad’s `some Dressing` ⇒ `some LowCalDressing` | `hasMix only Seafood` | **Yes** |
| Healthy Salad | `hasDressing only LowCalDressing` | `only (Chicken or Egg or Seafood)` | No — **Chicken** is allowed |
| everyone else | missing `some LowCalDressing` and/or mix not closed to Egg/Seafood | | No |

Inferred under LowCal Salad: **Egg Salad, Seafood Salad**

---

### Answer (what you write on the exam)

Yes rows from 3a–3h. Skip Protein Salad / Grain Salad / Healthy Salad.

| Parent Class | Inferred subclasses |
| --- | --- |
| Mix Veggie Salad | Super Veggie Salad, Grain Salad, Green Salad, Egg Salad, Healthy Salad |
| Super Veggie Salad | Grain Salad |
| Vegetarian Salad | Egg Salad |
| Value Salad | Pork Salad, Power Meat Salad, Cheesy Salad |
| LowCal Salad | Egg Salad, Seafood Salad |