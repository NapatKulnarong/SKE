# Solutions — Ex 13.3 Inferred instances

**Exercise:** [[13 - Exercise 3|13 - Exercise 3]]  
**PDF:** `13-Ex3-โจทย์ inferred instance.pdf`

![[13/ex3_page_1.png|650]]

![[13/ex3_page_2.png|650]]

---

## OWA note (`NoBeefSandwich`)

```text
NoBeefSandwich ≡ Sandwich and not (hasFilling some Beef)
```

Under **Open World**, “no beef asserted” ≠ “proven no beef.”  
A normal OWL reasoner usually **does not** classify into `NoBeefSandwich` without negative property assertions / closure.

Below: **✓ reasoner (positive ≡)** vs **(~) paper “looks like no beef”** only.

---

## Classification table

| Individual | Inferred defined classes (typical reasoner) | Notes |
| --- | --- | --- |
| `buffsandwich` | **PowerSandwich** | nut + ≥1 beef + ≥2 meat; veg only 2 |
| `chickandvegsandwich` | **VeggieSandwich** | ≥2 leaf, ≥4 veg; chicken not beef (~ NoBeef) |
| `lightsandwich` | **HealthySandwich**, **VeggieSandwich** | seafood + ≥3 veg + ≤1 pork; ≥2 leaf + ≥4 veg |
| `lowcalsandwich` | **HealthySandwich** | seafood + 3 veg + 0 pork; only 3 veg → not Veggie |
| `lunchsandwich` | **NormalSandwich** | cheese + sauce + meat + veg; only 1 meat |
| `meatloversandwich` | **PowerSandwich** | almond + beef + ≥2 meat; no cheese/veg |
| `mcsandwich` | **PowerSandwich** | macadamia + beef + meats; cheddar/gouda are **fillings**, not `hasCheese` |
| `mixmeatsandwich` | **NormalSandwich**, **ValueSandwich** | cheese+sauce+meat+veg; ≥3 meat |
| `mixvegsandwich` | **VeggieSandwich** | ≥2 leaf, ≥4 veg; no meat (~ NoBeef) |
| `proteinsandwich` | **ValueSandwich** | cheese + veg + 3 meat; **no sauce** → not Normal |
| `seafoodsandwich` | **HealthySandwich**, **VeggieSandwich** | seafood + ≥3 veg; ≥2 leaf + ≥4 veg (~ NoBeef) |
| `superbeefsandwich` | **PowerSandwich** | walnut + ≥1 beef + ≥2 meat |

---

## Worked counts (quick)

### `buffsandwich` → Power
Fillings: 3× Beef, macadamia (Nut), carrot+sweet_potato (RootVegetable).  
Power: Nut ✓, Beef≥1 ✓, Meat≥2 ✓.

### `lightsandwich` → Healthy + Veggie
Seafood: seared_fish · Pork: 1 · Veg: arugula, lettuce (leaf), cucumber, tomato = 4 · Leaf = 2.

### `mcsandwich` → Power only
Nut + beefs + pork.  
`gouda`/`cheddar` via **hasFilling** do **not** fire `hasCheese some Cheese`.

### `mixmeatsandwich` → Normal + Value
Cheese + sauce + lettuce/tomato + chicken/pork/beef (3 Meat).

### `proteinsandwich` → Value only
gouda + 2 leaf + chicken/pork/chicken (3 Meat). Missing `hasSauce` → not Normal.

---

## Exam-style one-liners

| Sandwich | Answer |
| --- | --- |
| buff | Power |
| chickandveg | Veggie |
| light | Healthy, Veggie |
| lowcal | Healthy |
| lunch | Normal |
| meatlover | Power |
| mc | Power |
| mixmeat | Normal, Value |
| mixveg | Veggie |
| protein | Value |
| seafood | Healthy, Veggie |
| superbeef | Power |

*(Add NoBeef only if the question ignores OWA / allows closed-world reading.)*
