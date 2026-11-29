
**Course:** KE (Knowledge Engineering) · Kasetsart University  
**Lecturer:** Hutchatai Chanlekha  
**Source:** `After Midterm/References/11-Ontology Design Pattern_new.pdf`  
**Exercise:** `After Midterm/References/11-ontology design exercise-Award.pdf`

> Reusable **solutions** to recurring ontology design problems — same idea as software design patterns, but for **OWL** (Web Ontology Language) / conceptual modeling.

**Catalogue:** [ontologydesignpatterns.org](http://ontologydesignpatterns.org/) · Gangemi & Presutti (2009) · Gangemi ISWC2016 tutorial

---

## 📍 Roadmap

| Part | Topic                                    | Slides       |
| ---- | ---------------------------------------- | ------------ |
| 1    | What / why ODP; catalogue of types       | 2–5          |
| 2    | Presentation ODPs (naming, annotation)   | 6–8          |
| 3    | Structural ODPs (logical, architectural) | 9–14         |
| 4    | Reasoning & correspondence ODPs          | 15–20        |
| 5    | Lexico-syntactic ODPs                    | 21           |
| 6    | Content ODPs (CPs) — main focus          | 22–34        |
| 7    | Sample CP catalogue entries              | 35–41        |
| 8    | Creating & using CPs                     | 42–48        |
| 9    | Music-domain worked example              | 49–50        |
| 10   | Award exercise (data + SPARQL tasks)     | exercise PDF |

---

# PART 1: What is an ODP?

## 1.1 Definition

- **ODP** — Ontology Design Pattern = a **reusable successful solution** to a **recurrent** ontology design problem

| Software analogy (literal) | Ontology |
| --- | --- |
| Design pattern for a recurrent coding problem | ODP for a recurrent modeling problem |
| Small, documented, reuse instead of inventing again | Small ontology fragment + rationale + how to reuse |

## 1.2 Why bother?

- Many design problems share the **same shape** of solution  
- Need support for **reuse on the design side** (not only instance data)  
- One way: **small ontologies** with explicit design rationale + reengineering practice  

## 1.3 Types of ODP (deck list)

| Family | Subtypes | Plain job |
| --- | --- | --- |
| **Structural** | Logical, Architectural | How the ontology is built (logic tricks / overall shape) |
| **Correspondence** | Re-engineering, Alignment (Mapping) | Connect or transform models |
| **Content (CP)** | — | Domain building blocks (classes/properties for a use case) |
| **Reasoning** | classification, subsumption, … | Steer what a reasoner should do |
| **Presentation** | Naming, Annotation | Human readability |
| **Lexico-Syntactic** | — | NL phrase shapes ↔ ontology patterns |

![[11/odp_type_taxonomy.png|520]]

> [!tip] What to remember first
> - **CP** = Content ODP — the main “Lego brick” for domain modeling  
> - Logical ODP = content-free OWL trick (e.g. n-ary)  
> - Presentation = names/comments for humans  

---

# PART 2: Presentation ODPs

> Deal with **usability / readability** for humans; help people evaluate and select patterns.

## 2.1 Naming ODPs

- Conventions for names of **namespaces, files, ontology elements**
- Boost human readability

**Namespace example (deck):**

- Org base URI → e.g. `http://www.fao.org`
- Ontology directory → `http://www.fao.org/ontologies/`
- Encode **versioning** either in the name or in the directory

**Clearer example (same Naming ODP, different org):**
Suppose you build an MCU hero ontology for KE lab:

| Piece | Example IRI / name |
| --- | --- |
| Your base | `http://www.ku.ac.th` |
| Ontology folder | `http://www.ku.ac.th/ontologies/` |
| This ontology | `http://www.ku.ac.th/ontologies/mcu/2024/` |
| A class | `http://www.ku.ac.th/ontologies/mcu/2024#Person` |
| A property | `http://www.ku.ac.th/ontologies/mcu/2024#hasSibling` |

What the Naming ODP asks you to do:

1. Pick **one stable base** you “own” (school / project URI)  
2. Put ontologies under a clear path (`…/ontologies/…`)  
3. Put **version** in path or name (`…/2024/` or `mcu-v2`)  
4. Name classes/properties in readable local names (`Person`, not `c1`)

## 2.2 Annotation ODPs

- Conventions for **annotation properties** — extra text/metadata so humans can understand the ontology  
- Does **not** change what the reasoner infers (unlike Logical / Content ODPs)  
- Deck examples:
  - `rdfs:label` on each class/property (meaningful display name)  
  - `rdfs:comment` for rationale of ontology / elements  

Pattern habit: **every** important class/property gets a label (+ comment when the reason isn’t obvious).

## Summary

| Presentation ODP | In one line                                                   |
| ---------------- | ------------------------------------------------------------- |
| **Naming**       | Name it clearly (stable, readable URI / local name)           |
| **Annotation**   | Explain it clearly (`rdfs:label` / `rdfs:comment` for humans) |

---

# PART 3: Structural ODPs

## 3.1 Logical ODPs

**In one line:** OWL can’t say what you need in one shot → rebuild it from OWL’s allowed pieces.

- **Problem:** you need a feature OWL does not have directly (e.g. a 5-way relation)
- **Solution:** combine OWL pieces (class, property, restriction, …) into a known recipe = Logical ODP
- **About:** the **OWL language**, not “pizza” / “music” vocabulary
- **Reuse:** same recipe in any domain (music, awards, food, …)
- **Effect:** reasoner can still classify / check consistency (may cost more compute)

> [!tip] Logical ODP vs Content CP
> - **Logical** = *how* to encode in OWL (no domain words)  
> - **Content CP** = *what* domain brick to import (`Person`, `Song`, …)  
> - n-ary → situation class = Logical; Time Indexed Person Role catalogue = Content using that idea  
\

![[11/odp_structural_logical_architectural.png|598]]
### Two kinds

- **Logical macro:** named shortcut for a repeated OWL recipe — e.g. mix `allValuesFrom` + `someValuesFrom`
- **Transformation:** turn a non-OWL shape into OWL pieces — e.g. n-ary → situation + binaries (§3.2)

## 3.2 Transformation: n-ary relation → OWL

- Same problem as [[8.2 - First-Order Logic II - Natural Language → FOL#^n-ary-reification|Lec 8.2 — n-ary reification]]: OWL does **not** have native n-ary relations (only binaries).
- **n-ary**: a relation with 3+ participants (not just subject–object).

### Example

| Layer | Content |
| --- | --- |
| **Concrete scenario** | “Chad Smith was the drum player of Red Hot Chili Peppers when they recorded Stadium Arcadium from Sep 2004 to Dec 2005.” |
| **Abstract scenario** | person plays musician role in band for album during time interval |
| **n-ary relation** | `PlaySituation(person, musicianrole, band, album, timeinterval)` |

**With OWL Ontology**: These facts are independent:
![[11/odp_nary_independent_facts.png|371]]

**Solution**: reify the situation as a class

>**Reify**: turn the whole n-ary “row” into an object (a class instance) that all roles point to.

![[11/odp_nary_playsituation_owl_transform.png|539]]

| Element         | Role                          |
| --------------- | ----------------------------- |
| `PlaySituation` | OWL class for the n-ary “row” |
| `personPlaying` | PlaySituation → Person        |
| `playRole`      | PlaySituation → MusicianRole  |
| `inBand`        | PlaySituation → Band          |
| `forAlbum`      | PlaySituation → Album         |
| `recordingTime` | PlaySituation → TimeInterval  |

## 3.3 Architectural ODPs

- Affect the **overall shape** of the ontology (“how it should look”)  
- Aim to constrain ***"how the ontology should look like"***
- Emerged as design choices motivated by specific needs, e.g. computational complexity constraints.
- Useful as **reference** **documentation** for those initially approaching the design of an ontology.

**Two types**:
- **Internal**: Only certain Logical ODPs allowed when designing
- **External**: Meta-level setup, e.g. **modular** ontology network (modules)

---

# PART 4: Reasoning & Correspondence ODPs

## 4.1 Reasoning ODPs

**In one line:** Logical ODPs used **for a reasoning goal** (not “glue many Logical ODPs = Reasoning ODP”).
- **Logical ODP**: How to encode something in OWL
- **Reasoning ODP**: Apply that encoding so the **reasoner** does a specific job

Examples of those **results**:
- **Classification** — put individuals into classes  
- **Subsumption** — decide subclass / is-a links  
- **Inheritance** — pass properties down the hierarchy  

When declared on an ontology, a Reasoning ODP also:
- Tells you the **state** of the ontology  
- Lets a system choose **which reasoning** to run for queries / evaluation  

> [!tip] Slogan
> - Logical = *can OWL say this?*  
> - Reasoning = *what should the reasoner compute from it?*  

## 4.2 Correspondence ODPs

![[11/odp_correspondence_alignment_reengineering.png|528]]

| Subtype                      | Job                                                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Alignment / Mapping ODPs** | Semantic associations between **two existing** ontologies **without** changing element types (e.g. still `owl:Class`) |
| **Re-engineering ODPs**      | Transform a conceptual model (even **non-ontological**) into a **new** ontology                                       |

### Alignment relations

Basic mapping relations: **equivalence**, **containment**, **overlap**  
(+ negatives: not equivalent, not contained, disjoint / not overlap)

### Re-engineering subtypes

| Pattern | Job |
| --- | --- |
| **Schema re-engineering** | e.g. non-OWL-DL metamodel → OWL-DL ontology |
| **Refactoring** | OWL-DL → OWL-DL, **changing types** of elements (e.g. binary object property → n-ary via Logical ODP) |

---

# PART 5: Lexico-Syntactic ODPs

- Linguistic structures / word-order schemas  
- Generalize meaning of NL phrases  
- Useful to link NL sentences to simple **Logical** / **Content** ODPs  

Example idea: an English pattern like “X is a kind of Y” → cue for a subclass / taxonomy pattern.

---

# PART 6: Content ODPs (CPs)

> Main “building block” patterns for **domain content**.

## 6.1 What a CP is

- Small, motivated ontologies used as **building blocks**  
- Mediate between **use cases (problem types)** and **design solutions**  
- Instantiations of **Logical ODPs** — but **content-dependent** (real vocabulary)  
- Affect only the ontology region for that modeling problem  
- Reused via **specialization, extension, composition**  

| | Logical ODP | Content CP |
| --- | --- | --- |
| Vocabulary | often empty | domain terms (Person, Song, …) |
| Job | “how to say it in OWL” | “what domain piece to reuse” |
| Analogy | **V** — verb-like (*how* / recipe) | **N** — noun-like (*what* / named brick) |

## 6.2 Usefulness

Why bother with CPs:
- **Build faster:** import small CP bricks, then specialize / expand for your project  
- **Merge easier:** two ontologies that reused the **same** CPs share structure → mapping is simpler  
- **Also helps:** evaluate coverage, split into modules, …  

## 6.3 Catalogue entry fields

| Field | Meaning |
| --- | --- |
| Name / Also known as | Pattern identity |
| **Intent** | Generic use case the CP addresses |
| **Competency questions** | Typical queries an expert would ask; the CP’s KB should support them |
| Scenarios | NL requirements the pattern can model |
| Diagram | UML-style view of the pattern |
| Elements | Classes / relations and their roles |
| Consequences | Benefits / trade-offs |
| Known uses | Real ontologies using it |
| Extracted / re-engineered from | Source ontology or schema |
| Related patterns | Specialization / generalization / composition / companions |
| Building block | Implementation URI (OWL file for SW) |

Catalogue: http://ontologydesignpatterns.org

## 6.4 Generic Use Case (GUC)

- Recurrent problem = **domain** + **use case (task)**  
- Same domain → many use cases; same use case → many domains  
- CP must encode both; catalogue needs **GUC** = generalization of example use cases  
- Organize GUCs from generic → specific  
  - Generic: “Which objects take part in a certain event?”  
  - Specific: “What protein is involved in the Jack/Stat biochemical pathway?”  
- Capture requirements with **competency questions**  

### Generic competency questions (deck)

| Question shape | Example domains |
| --- | --- |
| Who does what, when and where? | production / event reports, schedules |
| Which objects take part in an event? | resource allocation, pathways |
| What are the parts of something? | components, warehouse |
| What’s an object made of? | drug / food composition |
| What’s the place of something? | GIS, resource allocation |
| What technique / method is used? | instructions, know-how DB |
| Which tasks to achieve a goal? | planning, workflow |
| How did that phenomenon happen? | diagnostics, physical models |

## 6.5 CP ↔ competency questions

- Ontology should cover **all and only** conceptualizations needed to answer its competency questions  
- Each CP addresses a **specific set** of those questions  

## 6.6 General characteristics of CPs

| Trait                   | Meaning                                                                      |
| ----------------------- | ---------------------------------------------------------------------------- |
| Computational           | Language-independent ideally; OWL encoding needed to reuse as blocks         |
| Small & autonomous      | Typically **2–10 classes** + relations; composition manages complexity       |
| Hierarchical            | Specialize / generalize elements                                             |
| Inference-enabling      | e.g. sibling disjoints, domain/range, universal restrictions                 |
| Cognitively relevant    | Compact, intuitive visualization of the core notion                          |
| Linguistically relevant | Often match NL “frames” (e.g. FrameNet) — validate / lexicalize / reengineer |
| Best-practice           | Documents a modeling best practice                                           |

---

# PART 7: Sample CP catalogue entries

## 7.1 Information Realization CP

- http://ontologydesignpatterns.org/wiki/Submissions:Information_realization  
- From Dolce+DnS UltraLite  
- **Intent:** information objects ↔ physical realizations  

| Element | Role |
| --- | --- |
| InformationObject | Poem, song, formula, text — independent of medium |
| InformationRealization | Printed book, track, file, … |
| realizes / isRealizedBy | Links realization ↔ information object |

**Competency questions:** What realizations of this info object? What info objects does this physical object realize?

## 7.2 Time Indexed Person Role CP

- http://ontologydesignpatterns.org/wiki/Submissions:Time_indexed_person_role  
- **Intent:** time indexing for person–role relations  

| Element | Role |
| --- | --- |
| Person, Role, TimeInterval, Entity | Participants |
| TimeIndexedPersonRole | Situation that binds person + role + time |
| hasRole / isRoleOf | Entity ↔ Role |
| isSettingFor / hasSetting | Situation ↔ related entities |

Example: “I was the director between 2000 and 2005” → one situation setting for me + director role + that interval.

## 7.3 Other samples (deck links)

| CP | Intent (deck) |
| --- | --- |
| [DigitalVideo](http://ontologydesignpatterns.org/wiki/Submissions:DigitalVideo) | Digital video files, codecs, containers |
| [NewsReportingEvent](http://ontologydesignpatterns.org/wiki/Submissions:NewsReportingEvent) | (catalogue entry) |
| [Computer_System](http://ontologydesignpatterns.org/wiki/Submissions:Computer_System) | Hardware/software view of computer systems |

---

# PART 8: Creating & using CPs

## 8.1 Operations

| Operation | Meaning | Example |
| --- | --- | --- |
| **Import** | Include CP; keep its inferences; **cannot** modify imported elements | Pull in Time Indexed Person Role as-is |
| **Specialization** | After import, add **narrower** subclasses / subproperties of CP elements | CP has `Role` → you add `MusicianRole ⊑ Role` |
| **Generalization** | Import + make **at least one** element **wider** than a CP element | CP has only `MusicianRole` → you add `Role` with `MusicianRole ⊑ Role` |
| **Composition** | Associate classes/properties across CPs | Link Information Realization’s objects to TIPR’s Person/Role |
| **Expansion** | Add new classes/properties/axioms the CP doesn’t cover | Add `Band` + `memberOf` beyond the imported CPs |

## 8.2 Four ways to **create** a CP

![[11/ontology-content-patterns.png|540]]

1. Re-engineer from other data models (DB schemas, thesauri, lexica, …)  
2. Specialize / compose other CPs  
3. Extract a fragment from a reference ontology  
4. Combine extraction + specialization/generalization + expansion  

## 8.3 How to **reuse** a CP

1. **Selection** — find CP whose **Intent (GUC)** matches your use case (search + evaluate)  
2. **Application** — import / specialize / compose / expand  

### Match Intent ↔ local use case

| Match | Plain meaning | What to do |
| --- | --- | --- |
| **Precise / redundant** | Intent covers the use case | **Import** |
| **Broader** | Intent more general than you need | Import then **specialize** (if no tighter CP) |
| **Narrower** | Intent too specific | **Generalize** to local needs |
| **Partial** | Covers only a piece | **Partition** use case; import several CPs and **compose** |

---

# PART 9: Example — music industry fragment

## Competency questions

1. Which **recordings** of a certain **song** exist in our archive?  
2. Who played a certain **musical role** in a given **band** during a certain **period**?

## Pattern selection

| Question | Need | CP | Match type (deck) |
| --- | --- | --- | --- |
| 1 | Distinguish song vs recording | Information Realization | **Broader** |
| 2 | Person + role + time (+ band) | Time Indexed Person Role | **Partial + broader** |

Also reuse **TimeInterval**; optionally [CollectionEntity](http://ontologydesignpatterns.org/wiki/Submissions:CollectionEntity) for band membership.

## Application steps (deck)

| Step | Action                                                                                                  |
| ---- | ------------------------------------------------------------------------------------------------------- |
| 1    | **Import + compose** Information Realization (ir) + Time Indexed Person Role (tipr) + TimeInterval (tv) |
| 2    | Specialize: `Song` ⊑ `ir:InformationObject`                                                             |
| 3    | Specialize: `Recording` ⊑ `ir:InformationRealization`                                                   |
| 4    | Reuse `tipr:Person`; specialize `MusicianRole` ⊑ `tipr:Role`                                            |
| 5    | Add `Band`; add `memberOf` with domain `Person`, range `Band`                                           |
| 6    | Reuse `tv:TimeInterval`                                                                                 |

---

# PART 10: Award exercise (full)

**Source:** `After Midterm/References/11-ontology design exercise-Award.pdf`

### Setting

Data about awards in the entertainment industry. Each record = person + award name + category + year + movie/series. Data below are **examples**, not complete industry data.

### Data table

| Person | Award | Category | Year | Movie/Series |
| --- | --- | --- | --- | --- |
| Frances McDormand | Academy Award | Best Actress | 2021 | Nomadland |
| Chloé Zhao | Academy Award | Best Director | 2021 | Nomadland |
| Anthony Hopkins | Academy Award | Best Actor | 2021 | The Father |
| Daniel Kaluuya | Academy Award | Best Supporting Actor | 2021 | Judas and the Black Messiah |
| Frances McDormand | Academy Award | Best Actress | 1996 | Fargo |
| Tom Hank | Golden Globe Award | Best Actor | 1994 | Philadelphia |
| Tom Hank | Academy Award | Best Actor | 1995 | Forrest Gump |
| Robert Zemeckis | Academy Award | Best Director | 1995 | Forrest Gump |
| Clint Eastwood | Academy Award | Best Director | 1992 | Unforgiven |
| Clint Eastwood | Academy Award | Best Director | 2004 | Million Dollar Baby |
| Clint Eastwood | Academy Award | Best Picture | 1992 | Unforgiven |
| Matt Damon | Academy Award | Best Screenplay | 1998 | Good Will Hunting |
| Matt Damon | Golden Globe Award | Best Screenplay | 1998 | Good Will Hunting |
| Ben Affleck | Academy Award | Best Screenplay | 1998 | Good Will Hunting |
| Robin Williams | Academy Award | Best Supporting Actor | 1998 | Good Will Hunting |
| Matt Damon | Critics Choice Award | Breakthrough Artist | 1998 | Good Will Hunting |
| Matt Damon | Blockbuster Entertainment Award | Favorite Actor | 1999 | Good Will Hunting |
| Ben Affleck | BAFTA Award | Best Director | 2013 | Argo |
| Ben Affleck | Critics Choice Award | Best Director | 2013 | Argo |
| Chris Terrio | Academy Award | Best Screenplay | 2013 | Argo |
| Kevin Costner | Golden Globe Award | Best Actor | 2023 | Yellowstone |
| Kevin Costner | Academy Award | Best Director | 1990 | Dances with Wolves |
| Jack Nicholson | Academy Award | Best Actor | 1998 | As Good as It Gets |
| Jack Nicholson | Golden Globe Award | Best Actor | 1975 | Chinatown |
| Meryl Streep | Academy Award | Best Supporting Actress | 1979 | Kramer vs. Kramer |
| Dustin Hoffman | Academy Award | Best Actor | 1979 | Kramer vs. Kramer |
| Meryl Streep | Academy Award | Best Actress | 2011 | The Iron Lady |
| Melissa Leo | Academy Award | Best Supporting Actress | 2011 | The Fighter |
| Christian Bale | Academy Award | Best Supporting Actor | 2011 | The Fighter |
| Dustin Hoffman | Academy Award | Best Actor | 1989 | Rain Man |

*Deck spelling: “Tom Hank” (not Hanks); “Forest Gump” appears in the SPARQL example text while the table uses “Forrest Gump” — keep source wording.*

### Modeling for the solution (n-ary / situation)

Each table row → one `AwardReceipt` (situation), not independent binaries:

| Property | Points to |
| --- | --- |
| `receivedBy` | Person |
| `awardName` | Award (e.g. Academy Award) |
| `category` | Category (e.g. Best Director) |
| `year` | xsd:gYear / integer |
| `forWork` | Movie/Series |

Assume prefixes:

```sparql
PREFIX : <http://example.org/awards#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
```

Persons/works/awards identified by URI; human-readable name via `rdfs:label` (or use the local name).

### Task + solutions

Write **SPARQL** queries for:

#### 1) All awards from a certain movie

**Ask:** awards linked to work **Forrest Gump**.

**Solution (SPARQL):**

```sparql
SELECT ?personLabel ?awardLabel ?categoryLabel ?year ?workLabel
WHERE {
  ?r a :AwardReceipt ;
     :forWork ?work ;
     :receivedBy ?person ;
     :awardName ?award ;
     :category ?category ;
     :year ?year .
  ?work rdfs:label "Forrest Gump" .
  ?person rdfs:label ?personLabel .
  ?award rdfs:label ?awardLabel .
  ?category rdfs:label ?categoryLabel .
  ?work rdfs:label ?workLabel .
}
ORDER BY ?year ?personLabel
```

**Answer (from the given data):**

| Person | Award | Category | Year | Movie/Series |
| --- | --- | --- | --- | --- |
| Tom Hank | Academy Award | Best Actor | 1995 | Forrest Gump |
| Robert Zemeckis | Academy Award | Best Director | 1995 | Forrest Gump |

---

#### 2) All awards a certain person received

**Ask:** awards for **Matt Damon**.

**Solution (SPARQL):**

```sparql
SELECT ?personLabel ?awardLabel ?categoryLabel ?year ?workLabel
WHERE {
  ?r a :AwardReceipt ;
     :receivedBy ?person ;
     :awardName ?award ;
     :category ?category ;
     :year ?year ;
     :forWork ?work .
  ?person rdfs:label "Matt Damon" .
  ?person rdfs:label ?personLabel .
  ?award rdfs:label ?awardLabel .
  ?category rdfs:label ?categoryLabel .
  ?work rdfs:label ?workLabel .
}
ORDER BY ?year ?awardLabel
```

**Answer (from the given data):**

| Person | Award | Category | Year | Movie/Series |
| --- | --- | --- | --- | --- |
| Matt Damon | Academy Award | Best Screenplay | 1998 | Good Will Hunting |
| Matt Damon | Golden Globe Award | Best Screenplay | 1998 | Good Will Hunting |
| Matt Damon | Critics Choice Award | Breakthrough Artist | 1998 | Good Will Hunting |
| Matt Damon | Blockbuster Entertainment Award | Favorite Actor | 1999 | Good Will Hunting |

---

#### 3) All awards in a certain category

**Ask:** category **Best Director** (any award show).

**Solution (SPARQL):**

```sparql
SELECT ?personLabel ?awardLabel ?categoryLabel ?year ?workLabel
WHERE {
  ?r a :AwardReceipt ;
     :receivedBy ?person ;
     :awardName ?award ;
     :category ?category ;
     :year ?year ;
     :forWork ?work .
  ?category rdfs:label "Best Director" .
  ?person rdfs:label ?personLabel .
  ?award rdfs:label ?awardLabel .
  ?category rdfs:label ?categoryLabel .
  ?work rdfs:label ?workLabel .
}
ORDER BY ?year ?personLabel
```

**Answer (from the given data):**

| Person | Award | Category | Year | Movie/Series |
| --- | --- | --- | --- | --- |
| Kevin Costner | Academy Award | Best Director | 1990 | Dances with Wolves |
| Clint Eastwood | Academy Award | Best Director | 1992 | Unforgiven |
| Robert Zemeckis | Academy Award | Best Director | 1995 | Forrest Gump |
| Clint Eastwood | Academy Award | Best Director | 2004 | Million Dollar Baby |
| Ben Affleck | BAFTA Award | Best Director | 2013 | Argo |
| Ben Affleck | Critics Choice Award | Best Director | 2013 | Argo |
| Chloé Zhao | Academy Award | Best Director | 2021 | Nomadland |

---

#### 4) All persons who received a certain award in a certain category

**Ask:** **Academy Award** + **Best Director**.

**Solution (SPARQL):**

```sparql
SELECT ?personLabel ?awardLabel ?categoryLabel ?year ?workLabel
WHERE {
  ?r a :AwardReceipt ;
     :receivedBy ?person ;
     :awardName ?award ;
     :category ?category ;
     :year ?year ;
     :forWork ?work .
  ?award rdfs:label "Academy Award" .
  ?category rdfs:label "Best Director" .
  ?person rdfs:label ?personLabel .
  ?award rdfs:label ?awardLabel .
  ?category rdfs:label ?categoryLabel .
  ?work rdfs:label ?workLabel .
}
ORDER BY ?year ?personLabel
```

**Answer (from the given data):**

| Person | Award | Category | Year | Movie/Series |
| --- | --- | --- | --- | --- |
| Kevin Costner | Academy Award | Best Director | 1990 | Dances with Wolves |
| Clint Eastwood | Academy Award | Best Director | 1992 | Unforgiven |
| Robert Zemeckis | Academy Award | Best Director | 1995 | Forrest Gump |
| Clint Eastwood | Academy Award | Best Director | 2004 | Million Dollar Baby |
| Chloé Zhao | Academy Award | Best Director | 2021 | Nomadland |

> [!tip] Modeling link to this lecture
> - Award rows are **n-ary** → `AwardReceipt` situation (Logical ODP / reification), not four independent binaries  
> - Q1–Q4 = competency questions your ontology + SPARQL must answer  
> - Q3 vs Q4: Q3 filters **category only**; Q4 filters **award name ∧ category** (no BAFTA / Critics Choice in Q4)  

---

# ✅ Cheat Sheet

| Need | Pattern family |
| --- | --- |
| Name it clearly / explain it clearly | Presentation — **Naming** / **Annotation** |
| Language can’t say X (e.g. n-ary) | Logical / Transformation |
| Overall modular shape | Architectural |
| Domain building block | **Content CP** |
| Link two ontologies | Alignment |
| Transform legacy model | Re-engineering |
| NL cue → pattern | Lexico-Syntactic |

**CP reuse loop:** select by Intent ↔ competency questions → import → specialize / compose / expand.

**N-ary rule:** don’t leave independent binaries — reify a **situation** class (same idea as FOL event reification in [[8.2 - First-Order Logic II - Natural Language → FOL#^n-ary-reification|8.2]]).
