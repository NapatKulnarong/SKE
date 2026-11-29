
**Course:** KE (Knowledge Engineering) · Kasetsart University  
**Guest / deck author:** Taneth R. · Ontology and Knowledge Graph Research Team, NECTEC  
**Source:** `After Midterm/References/10-Inference_KU_SWRL.pdf`  
**Lab ontology:** `After Midterm/References/10-MCU_Onto_Exp.rdf`

> Add **IF–THEN rules** on top of OWL so a reasoner can invent new facts / classifications. Main language: **SWRL** — Semantic Web Rule Language.

Links back: [[9 - Logical Inference (FOL) — Modus Ponens & Chaining#PART 7: SWRL|Lec 9 — SWRL as Horn-like rules]] · [[12.1 - More on designing ontology#^owa|OWA (12.1)]]

---

## 📍 Roadmap

| Part | Topic                                            | Slides    |
| ---- | ------------------------------------------------ | --------- |
| 1    | Where we are; Semantic Web stack                 | 2–3       |
| 2    | Rules, RuleML, what SWRL is                      | 4–7       |
| 3    | Inference engine + IF–THEN form                  | 8–11      |
| 4    | SWRL in Protégé (Pellet, SNAP)                   | 12–14, 16 |
| 5    | Exercise (MCU kinship + hero classes)            | 15        |
| 6    | Built-ins + design notes (chaining, no negation) | 17–18     |

---

# PART 1: Context

## 1.1 What you already know (deck)

- Ontology design / development in **Protégé**  
- Ontology as a graph in **OWL** & **RDF**  
- **SPARQL** — query language for RDF/OWL graphs  
- Wiki data query service  

## 1.2 Semantic Web stack

![[10/swrl_semantic_web_stack.png|615]]

- Rules sit beside ontologies in the stack (**Rule / RIF** layer next to **OWL**), under unifying logic / proof. 
- **SWRL** is the rule language used in this course with OWL.

| Acronym | Meaning |
| --- | --- |
| **RDF** | Resource Description Framework — triple graph data model |
| **OWL** | Web Ontology Language — classes, properties, individuals |
| **SPARQL** | Query language for RDF |
| **RIF** | Rule Interchange Format (W3C rules layer in the stack diagram) |
| **SWRL** | Semantic Web Rule Language — rules over OWL components |

---

# PART 2: Rules and SWRL

## 2.1 Why rules still matter

May look old-fashioned; still common and reliable:

| Domain | Example |
| --- | --- |
| Engineering | Diagnosis rules |
| Commerce | Business rules |
| Law | Legal reasoning |
| Language | Grammar rules |
| Internet | Access authentication |

## 2.2 RuleML

- **RuleML** — Rule Markup Language: publish / share rule bases on the Web  
- Goal: rule **interoperation** across industry standards  
- Builds a hierarchy of rule sublanguages on XML, RDF, OWL  
- Standard = **SWRL**

## 2.3 What is SWRL?

- Intended rule language of the Semantic Web  
- Every rule is expressed with **OWL components** only:

| Component | Role in rules |
| --- | --- |
| Classes | e.g. `Mammal(?x)` |
| Properties | e.g. `has_production(?x, Fetus)` |
| Individuals | named constants in atoms |

## 2.4 SWRL characteristics

- Rules can live **in** the ontology or in a **separate** file  
- Run with built-in reasoners / Protégé inference engines, e.g.:
	- **Pellet**: used in this class
	- Bossam
	- R2ML
	- HermiT: OWL reasoner; SWRL support varies by setup

---

# PART 3: Inference engine and rule form

## 3.1 Inference engine / reasoner

- A system that applies logical rules to a KB to **deduce new information**.
- Main components of **expert systems**:
	- **KB**: Stored facts about world (Ontology / OWL)
	- **Inference**: Logical rules that deduce new knowledge / solutions (SWRL)
	
![[10/expert_system_horizontal.svg|673]]
AI → generate rules → transform into inference rules.

## 3.2 IF–THEN shape

```text
IF  <logical expression>   THEN  <logical expression>
      Condition part                 Result part
```

In SWRL:

```text
logical_expression  →  logical_expression
```

Same spirit as Horn Modus Ponens: **body → head**.

### Classification example (deck)

English:

> IF an animal has production type as a fetus  
> THEN that animal is a mammal

SWRL:

```text
Animal(?x) ∧ has_production(?x, Fetus) → Mammal(?x)
```

## 3.3 What rules are for

| Kind | Idea | Deck examples |
| --- | --- | --- |
| **New fact** (relation) | Combine known facts → new property | parent + male → father; sibling + female + lower age → younger sister |
| **Classification** | Put individual into a class | animal + eats meat → carnivore; human + >100M USD → billionaire |

---

# PART 4: SWRL in Protégé

## 4.1 Practical constraints (deck)

| Rule | Meaning |
| --- | --- |
| Reasoner = **Pellet** (in this lab) | Select under Reasoner menu |
| Target entity must **already exist** | To infer `Father`, class/property `Father` must be in the ontology first |
| Normal **SPARQL** ≠ inferred graph | Asserted axioms only |
| Need **SNAP** SPARQL | Query **inferred** facts (after reasoner) |

## 4.2 Enable Pellet

![[10/swrl_protege_pellet.png|600]]

- Install / check plugins if needed: **File → Check for plugins…**  
- **Reasoner → Pellet** (then Start / synchronize as usual)  

## 4.3 Querying after rules

| Tool | Sees |
| --- | --- |
| Normal SPARQL | Only axioms in the **original** ontology |
| **SNAP SPARQL** | Ontology **plus** rule / reasoner results |

---

# PART 5: Exercise (MCU ontology)

**Ontology file:** `After Midterm/References/10-MCU_Onto_Exp.rdf`

Write SWRL that infers kinship relations + hero classes. Properties/classes to fill already exist in the ontology **except** where noted (create those).

---

## 5.1 Tutorial — do this in Protégé

### A. Open and prepare

1. Open `10-MCU_Onto_Exp.rdf` in Protégé.
2. **Register `mcu` so SWRL can save rules** (required — SWRL does not use a prefix until it is saved into the ontology):
   - **Active Ontology** → **Ontology prefixes** → add  
     `mcu` → `http://www.semanticweb.org/bonus/ontologies/2019/8/MCU_Relation#` (keep the `#`)
   - **File → Save** (or Save as)
   - **Close the ontology and open it again** (or restart Protégé)
   - Confirm `mcu` still appears under Ontology prefixes, then open **SWRLTab**
3. **Reasoner → Pellet** (install via **File → Check for plugins…** if missing). Keep **Show inferences** checked.
4. Browse **Entities** so you know what already exists.
5. Open the **SWRL Tab** (Window → Tabs → SWRL Tab if needed).

All exercise rules below use the **`mcu:`** prefix.

### B. How to add one rule

1. SWRL Tab → **New** → type the rule → OK.
2. Syntax: `^` = AND, `->` = THEN, `?x` = variable, `mcu:` on ontology names, `swrlb:` on built-ins.

### C. Make inferences appear (important)

**If you use the SWRLTab Control panel (Drools)** — writing the rule alone does nothing. Press in order:

1. **OWL+SWRL→Drools**
2. **Run Drools**
3. **Drools→OWL**

Then open the individual again. Inferred object properties show in **yellow/orange**.

**If you rely on Pellet only:** after saving rules, **Reasoner → Stop** then **Start** (or synchronize). Pellet must be the active reasoner.

### D. Why `hasElderBrother` often “won’t show” on Loki

Your rule needs `hasBrother(?x,?y)`, but the file **never asserts** `hasBrother` — only `hasSibling`. And sibling is **one-way**:

- Thor → `hasSibling` Loki ✅  
- Loki → Thor ❌ (not asserted)  
- `hasSibling` is **not** `owl:SymmetricProperty`

So for Loki to get `hasElderBrother` Thor you need **all** of:

1. Symmetry (or assert Loki → Thor yourself)  
2. `hasSibling` + `man` → `hasBrother`  
3. Then elder rule  
4. Then run Drools (or restart Pellet)

### E. Facts already in the file

| Asserted | Examples |
| --- | --- |
| `hasSibling` (one direction) | Thor→Loki; Wanda↔Pietro; Clint↔Natasha |
| `hasChild` | Tony→Morgan; Clint→Lila; Scott→Cassie; EdwardStark→Tony |
| Ages | Pietro/Wanda **24**; Thor **2100** > Loki **2000** |
| Habitat / powers | Loki: Asgard, IllusionMagic, MagicBeam |

`hasChild` / `hasParent` are inverse — after reasoning, children get `hasParent`.

---

## 5.2 Prerequisite rules (do these first)

Gender values in the RDF are **plain literals** (even though the property range says `xsd:string`). Use the typed form from lab — bare `"Male"` often **does not match**:

```text
mcu:Person(?p) ^ mcu:hasGender(?p, "Male"^^rdf:PlainLiteral) -> mcu:man(?p)
mcu:Person(?p) ^ mcu:hasGender(?p, "Female"^^rdf:PlainLiteral) -> mcu:woman(?p)

mcu:hasSibling(?x, ?y) -> mcu:hasSibling(?y, ?x)

mcu:hasSibling(?x, ?y) ^ mcu:man(?y) -> mcu:hasBrother(?x, ?y)
mcu:hasSibling(?x, ?y) ^ mcu:woman(?y) -> mcu:hasSister(?x, ?y)
```

Then your elder rule can fire:

```text
mcu:hasBrother(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:greaterThan(?ay, ?ax) -> mcu:hasElderBrother(?x, ?y)
```

**Expect on Loki:** `hasElderBrother` Thor (after Drools→OWL).  
**Expect on Thor:** `hasYoungerBrother` Loki (with the younger rule).

---

## 5.3 Rules for relations — how-to each

### 1. `hasElderBrother`

**Meaning:** `?y` is a brother of `?x` and is **older**.

```text
mcu:hasBrother(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:greaterThan(?ay, ?ax) -> mcu:hasElderBrother(?x, ?y)
```

(or inline `mcu:hasSibling(?x,?y) ^ mcu:man(?y) ^ …`)

**Expect:** Loki → `hasElderBrother` Thor (2100 > 2000).

### 2. `hasElderSister`

```text
mcu:hasSister(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:greaterThan(?ay, ?ax) -> mcu:hasElderSister(?x, ?y)
```

### 3. `hasYoungerBrother`

```text
mcu:hasBrother(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:lessThan(?ay, ?ax) -> mcu:hasYoungerBrother(?x, ?y)
```

**Expect:** Thor → `hasYoungerBrother` Loki.

### 4. `hasYoungerSister`

```text
mcu:hasSister(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:lessThan(?ay, ?ax) -> mcu:hasYoungerSister(?x, ?y)
```

### 5. `hasTwin` (sibling **and** same age)

```text
mcu:hasSibling(?x, ?y) ^ mcu:hasAge(?x, ?ax) ^ mcu:hasAge(?y, ?ay) ^ swrlb:equal(?ax, ?ay) -> mcu:hasTwin(?x, ?y)
```

**Expect:** Wanda ↔ Pietro (both 24).

### 6. `hasUncle`

Parent’s brother:

```text
mcu:hasParent(?x, ?p) ^ mcu:hasBrother(?p, ?u) -> mcu:hasUncle(?x, ?u)
```

### 7. `hasAunt`

Parent’s sister:

```text
mcu:hasParent(?x, ?p) ^ mcu:hasSister(?p, ?a) -> mcu:hasAunt(?x, ?a)
```

**Expect:** Lila (`hasParent` Clint) + Clint `hasSister` Natasha → Lila `hasAunt` Natasha.

### 8. `hasGrandFather`

Parent’s father:

```text
mcu:hasParent(?x, ?p) ^ mcu:hasFather(?p, ?g) -> mcu:hasGrandFather(?x, ?g)
```

If only `hasParent` is inferred the other way, you can use:

```text
mcu:hasParent(?x, ?p) ^ mcu:hasParent(?p, ?g) ^ mcu:man(?g) -> mcu:hasGrandFather(?x, ?g)
```

**Expect:** Morgan → Tony → EdwardStark.

### 9. `hasNephew`

Sibling’s son (male child):

```text
mcu:hasSibling(?x, ?s) ^ mcu:hasChild(?s, ?c) ^ mcu:man(?c) -> mcu:hasNephew(?x, ?c)
```

(or `hasSon` if you infer sons from `hasChild` + `man`)

### 10. `hasNiece`

Sibling’s daughter:

```text
mcu:hasSibling(?x, ?s) ^ mcu:hasChild(?s, ?c) ^ mcu:woman(?c) -> mcu:hasNiece(?x, ?c)
```

**Expect:** Natasha → `hasNiece` Lila (Clint’s daughter).

---

## 5.4 Rules for classes — how-to each

Create the class under **Classes** first if the name is missing (`lasershooter`, `powerhouse`, `trickster`, `earthling`, `sweettalker`, `martial_artist`). Existing: `longlivedperson`, `flyer`, `asgardian`, `beamshooter` (related to lasers).

### 1. `longlivedperson` — age **> 100**

```text
mcu:Person(?x) ^ mcu:hasAge(?x, ?a) ^ swrlb:greaterThan(?a, 100) -> mcu:longlivedperson(?x)
```

**Expect:** Thor, Loki, Steve (120), Thanos, …

### 2. `sweettalker`

Deck does **not** define it. Pick a clear trait from the data (ask instructor if unsure). One workable choice: non-killers:

```text
mcu:Person(?x) ^ mcu:loveKilling(?x, false) -> mcu:sweettalker(?x)
```

(Create class `sweettalker` first.)

### 3. `flyer` — has some **Flight** power (includes SelfFlight / EquipmentFlight)

```text
mcu:Person(?x) ^ mcu:hasPower(?x, ?p) ^ mcu:Flight(?p) -> mcu:flyer(?x)
```

**Expect:** Tony (`JetBooster`), Wanda (`MagicFlight`), Thor (`MjölnirSpin`), …

### 4. `lasershooter` — has a **BeamShoot** power

Create class if needed (ontology already has `beamshooter`; exercise name is `lasershooter`):

```text
mcu:Person(?x) ^ mcu:hasPower(?x, ?p) ^ mcu:BeamShoot(?p) -> mcu:lasershooter(?x)
```

**Expect:** Tony (`ProtonCannon`), Wanda/Loki (`MagicBeam`), …

### 5. `powerhouse` — has **super physical power**

```text
mcu:Person(?x) ^ mcu:hasPower(?x, ?p) ^ mcu:SuperPhysicalPower(?p) -> mcu:powerhouse(?x)
```

**Expect:** Thor, Steve, Thanos, Pietro (`SuperSpeed` typed under SuperPhysicalPower), …

### 6. `trickster` — can use **illusion magic**

```text
mcu:Person(?x) ^ mcu:hasPower(?x, mcu:IllusionMagic) -> mcu:trickster(?x)
```

**Expect:** Loki.

### 7. `earthling` — lives on Earth

```text
mcu:Person(?x) ^ mcu:habitatAt(?x, mcu:Earth) -> mcu:earthling(?x)
```

### 8. `asgardian` — lives on Asgard

```text
mcu:Person(?x) ^ mcu:habitatAt(?x, mcu:Asgard) -> mcu:asgardian(?x)
```

**Expect:** Thor, Loki.

### 9. `martial_artist` — *create class* — has a **MartialArt** power

```text
mcu:Person(?x) ^ mcu:hasPower(?x, ?p) ^ mcu:MartialArt(?p) -> mcu:martial_artist(?x)
```

**Expect:** Natasha (`HandToHandCombat`), Clint (`SwordPlay`), Thanos, …

---

## 5.5 Checklist after writing rules

1. Start **Pellet**.
2. Open e.g. `LokiOdinson`, `WandaMaximoff`, `LilaBarton`, `MorganStark`, `TonyStark` — look for inferred orange properties/types.
3. If nothing appears: wrong prefix (use `mcu:`), wrong literal (need `"Male"^^rdf:PlainLiteral`), missing prerequisite rule, or Drools/Pellet not run.
4. Use **SNAP SPARQL** if you need to query inferred triples.

> [!tip] Deck reminders
> - Chain simple rules; don’t one-shot everything  
> - No “not has …” patterns under OWA  

---

# PART 6: Noted — built-ins and design

## 6.1 Matching and data comparisons

- Match via **object properties**, `subClassOf`, classes / instances  
- **Datatype** built-in style commands (deck):

| Type | Comparisons |
| --- | --- |
| Int / Integer / float | `greaterThan`, `lessThan`, `equal` |
| String | `matches`, `contains` |
| Boolean | check true / false |

## 6.2 Design notes

| Note | Meaning |
| --- | --- |
| Rules can be **chained** | Output of one rule feeds another |
| Prefer **simple + chainable** | Reuse: define `Woman` → `Sister` / `Daughter` → `Niece` / `Aunt` |
| **No negation querying** in this style of ontological inference | Cannot rely on “not has …” |
| **OWA** — Open World Assumption | Unknown ≠ false; anything else may still be true |

Bad pattern (deck):

```text
not hasCar(?item, ?car) → carless_person(?item)
```

> Must be specific by what one **has**, not what one **has not**.

---

# ✅ Cheat Sheet

| Idea | One line |
| --- | --- |
| SWRL | OWL atoms in `body → head` rules |
| Engine | Applies rules to ontology → new facts / types |
| Pellet | Lab reasoner for SWRL in Protégé |
| SNAP | SPARQL over **inferred** graph |
| Chain rules | Small reusable steps beat one giant rule |
| OWA | Don’t define classes by absence of facts |

**Pipeline:** assert OWL facts → write SWRL → run Pellet → inspect inferred hierarchy / SNAP query.
