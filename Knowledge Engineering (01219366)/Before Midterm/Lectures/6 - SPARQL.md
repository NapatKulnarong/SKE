
**Instructor:** Taneth R. (Ph.D.), AIRG, NECTEC *(slide spelling: “Tanerh”)*  
**Source:** `Knowledge Engineering (01219366)/References/6-SPARQL - Eng.pdf`

Workshop: query RDF / Wikidata. Nine slides — recap triples, what SPARQL is, Wikidata prefixes, statement vs qualifier, query-service UI, then DIY tasks.

**Exam dialect (instruction sheet, write-the-query drill):** [[6.1 - SPARQL Exam]]

## Outline

1. [[#1. Recap — triples and prefixes]]
2. [[#2. What SPARQL is]]
3. [[#3. Wikidata]]
4. [[#4. Prefix, URI, Label]]
    1. [[#4.1 Prefix]]
    2. [[#4.2 URI]]
    3. [[#4.3 Label]]
5. [[#5. LIMIT, ORDER BY]]
6. [[#6. Query service]]
7. [[#7. Do-it-yourself tasks]]
    1. [[#7.1 Airports in Asia]]
    2. [[#7.2 European cities]]
    3. [[#7.3 Museums]]
    4. [[#7.4 Nobel scientists]]
    5. [[#7.5 Mountains in Thailand]]
    6. [[#7.6 Prime Ministers of Thailand]]

---

## 1. Recap — triples and prefixes

Knowledge graphs are **triples**: `[subject]  predicate  [object]`.

Prefix + local name = the entity, e.g. `ex:` + `Alan` → `ex:Alan`.

**For example:**

```
[ex:Alan]          ex:studiesAt    [ex:UniversityA]
[ex:Bob]           ex:studiesAt    [ex:UniversityA]
[ex:UniversityA]   ex:locatedIn    [ex:Bangkok]
[ex:Alan]          ex:studies      [ex:ComScience]
[ex:Bob]           ex:studies      [ex:Linguistics]
[ex:ComScience]    ex:partOf       [ex:FacultyOfScience]
[ex:Linguistics]   ex:partOf       [ex:FacultyOfHumanities]
```

*(Slide also writes `ex:part of` on the ComScience row — same relation as `partOf`.)*

You query by matching **this graph pattern**, not table rows.

---

## 2. What SPARQL is

**SPARQL** = SPARQL Protocol and RDF Query Language.

It retrieves (and can manipulate) data in RDF KGs by ==patterns of relationships==, not SQL’s rows-and-columns.

The slide lists what it can do:

- select specific data
- uses variables to represent unknown values (`?x`)
- filter and sort
- join / combine information (extra triple patterns)
- aggregate: **COUNT, SUM, AVG**

---

## 3. Wikidata

Wikidata is a free, collaborative **knowledge graph** operated by the Wikimedia Foundation. It stores **structured information** about entities such as people, places, organisations, works, scientific concepts, and events.

Unlike Wikipedia, which primarily presents information written for humans, Wikidata stores information in a **machine-readable** form using structured statements.

---

## 4. Prefix, URI, Label

Three ways the same thing is written. Machine talks **URI**. You type **prefix + local name**. Humans read a **label**.

### 4.1 Prefix

- **What:** a short alias for a long namespace. `prefix + local name` = the thing (`wd:` + `Q869` → Thailand). Query Service already loads these; writing `PREFIX` makes it explicit.
- **Five Wikidata prefixes — not five names for the same thing.** Each lands on a **different node**:

| Prefix | You are pointing at | When to use |
| ------ | ------------------- | ----------- |
| `wd:`  | a **thing** (Q-item) | subject or object that is a person / place / office — `wd:Q869` Thailand, `wd:Q76` Obama |
| `wdt:` | a **simple fact** (truthy / preferred value) | one cell, one value, no extras — capital, gender, country |
| `p:`   | the **statement node** of that fact | you need dates, salary, “which term” — extras hanging on the *link* |
| `ps:`  | the **main value** on that statement | after `p:`, read the job / prize / capital from `?st` |
| `pq:`  | a **qualifier** on that statement | after `p:`, read start, end, place, amount — usually a *different* P |

**Pick in this order:**

1. Naming a **thing**? → `wd:Q…`
2. Question is just “what is X’s Y”? → `wdt:P…`
3. Question also asks **when / which / how much / where on that fact**? → drop `wdt:`. Walk `p:P…` to `?st`, then `ps:P…` (same P as `p:`) for the value, `pq:P…` for the extras.

```
simple:   wd:Q76  --wdt:P39-->  wd:Q11696     Obama is President

full:     wd:Q76  --p:P39-->  ?st
                               |--ps:P39-->  wd:Q11696   the job
                               |--pq:P580->  2009        start
                               `--pq:P582->  2017        end
```

**Trap:** `wd:Q76 p:P39 ?x` does **not** bind President. `?x` is the statement blob. `wdt:P39` binds the office; `p:` only gets you to `?st`.

```sparql
PREFIX wd:  <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?capital WHERE {
  wd:Q869 wdt:P36 ?capital.   # thing + simple fact → Bangkok
}
```

Need start/end of a job? Same P, different prefixes — see 4.2 Obama query (`p:` / `ps:` / `pq:`).

### 4.2 URI

- **What:** the real, unique ID on the web. Prefix is only a nickname for the front half.
- **Shape:** entities `Q` + number (`Q869` Thailand, `Q1861` Bangkok, `Q76` Obama). Predicates `P` + number (`P36` capital, `P39` position held).
- **Q vs P:** Q = **thing** (noun). P = **relation** (how two Qs link). A P only makes sense *between* two Qs.

```
 Q869     ——P36——►  Q1861
Thailand  capital  Bangkok
 thing    relation  thing
```

Same triple: **subject (Q) — predicate (P) — object (usually Q)**. `P39` is not Obama and not “US President” — it is the **job-link**.

- **Says:** two writings, same resource. `wd:Q869` = `<http://www.wikidata.org/entity/Q869>`.

```sparql
SELECT ?capital WHERE {
  <http://www.wikidata.org/entity/Q869>
    <http://www.wikidata.org/prop/direct/P36> ?capital.
}
```

Same result as 4.1 (Bangkok). This is the URI form; 4.1 is that URI with prefixes.

**Direct fact vs full statement** — same P, different prefix on the URI:

![[Screenshot 2026-09-24 at 18.20.25.png|337]]

`wd:` + `wdt:` = “Obama **is** President” (one value). `p:` + `ps:` + `pq:` = “**was** President **from 2009 to 2017**”. Dates hang off the link, not off the person.

```sparql
SELECT ?start ?end WHERE {
  wd:Q76 p:P39 ?st.
  ?st ps:P39 wd:Q11696;
      pq:P580 ?start.
  OPTIONAL { ?st pq:P582 ?end. }
}
```

### 4.3 Label

`?xLabel` is **not** a Wikidata property and **not** a variable you look up. The slide’s `?x` just means “whatever you named the item.”

SPARQL only finds the **ID**. Humans cannot read IDs. Query Service has a cheat: copy-paste one `SERVICE` block, then ask for a second column whose name is your variable **plus the word `Label`**.

| You named the thing | ID column (you matched this) | Name column (service fills this) |
| ------------------- | ---------------------------- | -------------------------------- |
| `?x` | `?x` = `wd:Q869` | `?xLabel` = `Thailand` |
| `?airport` | `?airport` = `wd:Q1113306` | `?airportLabel` = `Suvarnabhumi Airport` |
| `?city` | `?city` = `wd:Q1861` | `?cityLabel` = `Bangkok` |

**Recipe (do this every time you want readable names):**

1. Match the item as usual: `?airport wdt:P31 wd:Q1248784`.
2. In `SELECT`, write `?airport` **and** `?airportLabel` — same letters, then `Label` with a capital L. Not `?airportName`. Not `?label`.
3. Paste this block inside `WHERE` (do not change it):

```sparql
SERVICE wikibase:label {
  bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
}
```

That is the whole mechanism. No triple for the name. The service scans `SELECT`, sees `?airport` + `?airportLabel`, and writes the human name in.

```sparql
SELECT ?item ?itemLabel WHERE {
  BIND(wd:Q869 AS ?item)          # you only set ?item
  SERVICE wikibase:label { }      # service sets ?itemLabel
}
```

Without the `SERVICE`, `?itemLabel` is blank. Without `?itemLabel` in `SELECT`, you only see `http://www.wikidata.org/entity/Q869`. Never filter `?item = "Thailand"` — that string is the label, not the item.

*(Slide writes `"AUTO_LANGUAGE], en"` with a missing `[`. Working form: `"[AUTO_LANGUAGE],en,th"`.)*

---

## 5. LIMIT, ORDER BY

**How many rows:** `LIMIT 20`, `LIMIT 100`

**Sort:** `ORDER BY DESC(?x)` or `ORDER BY ASC(?x)`

---

## 6. Query service

Slide 8 is the two surfaces you use:

- **Item page** — human view of statements (example: Chao Phraya / แม่น้ำเจ้าพระยา: instance of river, image, mouth = Gulf of Thailand, labels in Thai).
- **[Wikidata Query Service](https://query.wikidata.org)** — SPARQL editor (play button runs the query). The page you query is the same graph the item page shows.

### You do not memorize Q / P numbers

Nobody knows `Q1248784` = airport. The exam / workshop tests **the pattern**, not the encyclopedia. IDs are **looked up**.

**Two kinds of “variable” — only one is secret:**

| What | Who picks it | Example |
| ---- | ------------ | ------- |
| `?airport`, `?pop`, `?st` | **you.** Any name. `?x` works. | nickname for “unknown value” |
| `?airportLabel` | you, but the suffix `Label` is magic | see 4.3 |
| `Q1248784`, `P625` | **Wikidata.** You look them up. | the real IDs |

**How you find an ID (2 minutes, every query):**

1. Open an **example item** the question is about — search “Suvarnabhumi”, “Doi Inthanon”, “Thaksin” on [wikidata.org](https://www.wikidata.org).
2. Read the English row names: *instance of*, *country*, *coordinate location*, *elevation*, *position held*. Those are the **P**s. Click the property → URL ends with `P625`, `P17`, `P39`.
3. Click the **value** (*airport*, *Thailand*, *Prime Minister of Thailand*) → URL ends with `Q1248784`, `Q869`, `Q12376089`.
4. In Query Service, type `wd:Thai` or `wdt:coord` — **autocomplete** inserts the Q/P. You never type the number from memory.
5. Qualifiers (start time, point in time) are the small grey extra fields **under** a statement on that same item page → those become `pq:P580`, `pq:P585`.

**What you actually have to know:** `wd:` thing, `wdt:` simple fact, `p:`/`ps:`/`pq:` when the item page shows extras under the statement. `FILTER` / `OPTIONAL` / `ORDER BY` / `LIMIT`. The Q/P table below is a **lookup dump for this homework**, not a list to recite.

---

## 7. Do-it-yourself tasks

Paste into [Query Service](https://query.wikidata.org). Skills: geo, `FILTER`, `OPTIONAL`, `p`/`ps`/`pq`, dates, `ORDER BY`, `LIMIT`.

**Do not copy the \`\`\`sparql fence.** WDQS error `Encountered: "\`"` = you pasted the markdown wrapper. Start at `#defaultView` or `SELECT`.

**Questions (slide 9):**

1. Find airports in Asia and display their geographic coordinates. Visualize the results on a map.
2. Find cities in Europe with a population greater than 1 million. Sort from highest to lowest population and return a maximum of 100 cities.
3. Find museums around the world and display their genre and established date as optional.
4. Find scientists who received a Nobel Prize after 2000. Display the scientist's name, nationality, Nobel Prize received, and the year the prize was received. Sort the results by the award year from earliest to latest.
5. Find mountains in Thailand with an elevation greater than 1,000 meters. For each mountain, display its name and elevation. Also display the province or administrative area where the mountain is located, if this information is available (optional). Sort the results by elevation from highest to lowest.
6. Find people who have held the position of Prime Minister of Thailand. Display their name, start date, end date if available, how many days they were in office, age at the start of their term, and age at the end of their term. Sort by start date from earliest to latest.

`P31/wdt:P279*` = instance of this class **or a subclass**. `DISTINCT` because one item can match several subclass paths.

IDs below = **looked up** from item pages / autocomplete for these six questions (see §6). Not things you are expected to already know.

| ID | Means | ID | Means |
| -- | ----- | -- | ----- |
| `Q1248784` | airport | `P31` | instance of |
| `Q515` | city | `P17` | country |
| `Q33506` | museum | `P30` | continent |
| `Q901` | scientist | `P625` | coordinates |
| `Q7191` | Nobel Prize | `P1082` | population |
| `Q8502` | mountain | `P136` | genre |
| `Q5` | human | `P571` | inception |
| `Q48` | Asia | `P106` | occupation |
| `Q46` | Europe | `P27` | citizenship |
| `Q869` | Thailand | `P2044` | elevation |
| `Q12376089` | PM of Thailand | `P131` | admin area |
| `P166` | award received | `P585` | point in time |
| `P39` | position held | `P580` / `P582` | start / end |
| `P569` | date of birth | | |

### 7.1 Airports in Asia

**Q:** Find airports in Asia and display their geographic coordinates. Visualize the results on a map.

`wd:` + `wdt:` only. `#defaultView:Map` flips the result to the **map** tab. `P625` is required or nothing plots.

```sparql
#defaultView:Map
SELECT DISTINCT                          # unique rows only (one airport can match several subclass paths)
  ?airport                               # the airport item (URI / Q-number)
  ?airportLabel                          # human name — NOT a triple; SERVICE fills this (see 4.3)
  ?coord                                 # lat/long — required or the map is empty
WHERE {
  ?airport wdt:P31/wdt:P279* wd:Q1248784; # instance of airport, or a subclass of airport
           wdt:P17 ?country;             # that airport's country (; = same subject ?airport)
           wdt:P625 ?coord.              # that airport's coordinates
  ?country wdt:P30 wd:Q48.               # that country is in Asia
  SERVICE wikibase:label {               # turn ?airport → ?airportLabel
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".  # UI lang, then en, then th
  }
}
```

**What each line does**

- `#defaultView:Map` — Query Service comment, not SPARQL. Tells the UI to plot `?coord` instead of a table. Must be the first line.
- `SELECT DISTINCT ?airport ?airportLabel ?coord` — columns to return. `DISTINCT` drops duplicate rows when one airport matches several subclass paths.
- **`?airportLabel` is not a third triple.** You never write `?airport ??? ?airportLabel`. Bind `?airport` (the Q-item). Name a variable `?` + `airport` + `Label`. `SERVICE wikibase:label` sees that suffix and puts “Suvarnabhumi Airport” in it. Without the `SERVICE`, that column is blank. Without `?airportLabel` in `SELECT`, you only see the ugly URI.
- `?airport wdt:P31/wdt:P279* wd:Q1248784` — `?airport` is instance of airport **or** a subclass (`P279*` = walk subclass-of zero or more times). Path `/` = “then”. Simple fact → `wdt:`.
- `; wdt:P17 ?country` — same subject (`?airport`). Country of the airport. Semicolon = keep subject, new predicate.
- `; wdt:P625 ?coord` — coordinate. Without this, Map view is empty. Required, not `OPTIONAL`.
- `?country wdt:P30 wd:Q48` — that country’s continent is Asia. Filter “in Asia” via the country, not via the airport (most airports have no `P30`).
- `SERVICE wikibase:label { … "[AUTO_LANGUAGE],en,th" }` — attach human names. Try UI language, then English, then Thai.

**Why this prefix:** only things + simple facts. No dates on the airport-link → no `p:`/`ps:`/`pq:`.

### 7.2 European cities

**Q:** Find cities in Europe with a population greater than 1 million. Sort from highest to lowest population and return a maximum of 100 cities.

`FILTER` pop, `ORDER BY DESC`, `LIMIT 100`. Same prefix pattern as 7.1.

```sparql
SELECT DISTINCT                          # unique rows (subclass path can duplicate a city)
  ?city                                  # the city item
  ?cityLabel                             # human name — SERVICE fills this
  ?pop                                   # population number
WHERE {
  ?city wdt:P31/wdt:P279* wd:Q515;       # instance of city, or a subclass of city
        wdt:P17 ?country;                # that city's country
        wdt:P1082 ?pop.                  # that city's population
  ?country wdt:P30 wd:Q46.               # that country is in Europe
  FILTER(?pop > 1000000)                 # keep only pop > 1 million (not a triple)
  SERVICE wikibase:label {               # turn ?city → ?cityLabel
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
  }
}
ORDER BY DESC(?pop)                      # highest population first (after WHERE)
LIMIT 100                                # first 100 rows after that sort
```

**What each line does**

- Same skeleton as 7.1: thing (`?city`) → instance of city (or subclass) → its country → that country is in Europe (`wd:Q46`).
- `wdt:P1082 ?pop` — population (truthy / preferred number). Simple fact → `wdt:`.
- `FILTER(?pop > 1000000)` — drop cities at or under 1 million. `FILTER` is a boolean on already-bound variables, not a triple.
- `ORDER BY DESC(?pop)` — highest population first. `DESC` = descending. Must come **after** the `}` of `WHERE`.
- `LIMIT 100` — keep only the first 100 rows **after** sorting. Without `ORDER BY`, `LIMIT` is just “any 100”.
- `DISTINCT` — Istanbul etc. can match several `P31/P279*` paths; without it you get the same city five times.

**Why this prefix:** still `wd:` + `wdt:`. Population is one cell, one value — no qualifiers needed.

### 7.3 Museums

**Q:** Find museums around the world and display their genre and established date as optional.

`OPTIONAL` so a museum with no genre / no date still appears. Slide has no cap — drop `LIMIT` if you want all (WDQS may timeout).

```sparql
SELECT DISTINCT                          # unique rows
  ?museum                                # the museum item
  ?museumLabel                           # human name — SERVICE fills this
  ?genreLabel                            # genre name — SERVICE fills from ?genre
  ?established                           # founded date (may be empty)
WHERE {
  ?museum wdt:P31/wdt:P279* wd:Q33506.   # must be a museum (required — no museum, no row)
  OPTIONAL { ?museum wdt:P136 ?genre. }  # genre IF listed; missing → row still kept
  OPTIONAL { ?museum wdt:P571 ?established. }  # founded date IF listed; missing → still kept
  SERVICE wikibase:label {               # fills ?museumLabel and ?genreLabel
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
  }
}
LIMIT 200                                # timeout guard; slide has no cap — delete to fetch all
```

**What each line does**

- `?museum wdt:P31/wdt:P279* wd:Q33506` — must be a museum. This triple is **required**; no museum → no row.
- `OPTIONAL { ?museum wdt:P136 ?genre. }` — genre if present. If missing, `?genre` / `?genreLabel` stay empty and the museum **stays**.
- `OPTIONAL { ?museum wdt:P571 ?established. }` — founded date, same rule. Two `OPTIONAL`s are independent: can have genre only, date only, both, or neither.
- No country filter — “around the world”.
- `LIMIT 200` — WDQS timeout guard. Slide does not ask for a cap; delete this line to fetch all.

**Trap:** writing `?museum wdt:P136 ?genre` *without* `OPTIONAL` turns genre into a required fact. Museums with no genre vanish.

**Why this prefix:** genre and inception are simple facts. `OPTIONAL` changes *whether the triple is required*, not which prefix you use.

### 7.4 Nobel scientists

**Q:** Find scientists who received a Nobel Prize after 2000. Display the scientist's name, nationality, Nobel Prize received, and the year the prize was received. Sort the results by the award year from earliest to latest.

Award **year** hangs on the statement → `p:` / `ps:` / `pq:P585`, not `wdt:P166`.

```sparql
SELECT DISTINCT
  ?scientist                             # the person
  ?scientistLabel                        # name — SERVICE fills this
  ?nationalityLabel                      # citizenship name — SERVICE fills from ?nationality
  ?prizeLabel                            # which Nobel — SERVICE fills from ?prize
  (YEAR(?when) AS ?year)                 # calendar year of the award, as its own column
WHERE {
  ?scientist wdt:P31 wd:Q5;              # must be a human
             wdt:P106/wdt:P279* wd:Q901; # occupation = scientist or subclass (physicist, …)
             p:P166 ?st.                 # walk to the AWARD STATEMENT (not the prize)
  ?st ps:P166 ?prize.                    # main value of that statement = which prize
  ?prize wdt:P279* wd:Q7191.             # that prize is a Nobel (or subclass of Nobel)
  ?st pq:P585 ?when.                     # qualifier: when this award was given
  FILTER(YEAR(?when) > 2000)             # keep only awards after 2000
  OPTIONAL { ?scientist wdt:P27 ?nationality. }  # citizenship IF listed
  SERVICE wikibase:label {               # fills all the *Label columns
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
  }
}
ORDER BY ASC(?year) ?scientistLabel      # earliest year first; same year → A–Z by name
```

**What each line does**

- `?scientist wdt:P31 wd:Q5` — must be a human.
- `wdt:P106/wdt:P279* wd:Q901` — occupation is scientist **or** a subclass (physicist, chemist, …). `/` then `*` as in 7.1.
- `p:P166 ?st` — walk to the **award statement**, not the prize. `wdt:P166` would give the prize but **cannot carry a year**.
- `?st ps:P166 ?prize` — main value of that statement = which prize (Physics, Chemistry, …).
- `?prize wdt:P279* wd:Q7191` — that prize is a Nobel (or subclass of Nobel Prize). Drops non-Nobel awards the same person has.
- `?st pq:P585 ?when` — qualifier **point in time** on *this* award. Year hangs on the link, not on the person.
- `FILTER(YEAR(?when) > 2000)` — keep awards after 2000. `YEAR()` pulls the calendar year from a date.
- `(YEAR(?when) AS ?year)` in `SELECT` — show that year as its own column.
- `OPTIONAL { ?scientist wdt:P27 ?nationality. }` — citizenship if listed.
- `ORDER BY ASC(?year) ?scientistLabel` — earliest award first; same year → alphabetical name.

**Why `p:` here:** “after 2000” is a **when** on the award. Same P number, three roles: `p:P166` → statement, `ps:P166` → prize, `pq:P585` → date.

### 7.5 Mountains in Thailand

**Q:** Find mountains in Thailand with an elevation greater than 1,000 meters. For each mountain, display its name and elevation. Also display the province or administrative area where the mountain is located, if this information is available (optional). Sort the results by elevation from highest to lowest.

Same shape as 7.2: `FILTER` + `OPTIONAL` province + `ORDER BY DESC`.

```sparql
SELECT DISTINCT
  ?mountain                              # the mountain item
  ?mountainLabel                         # name — SERVICE fills this
  ?elev                                  # elevation in metres
  ?provinceLabel                         # admin area name — SERVICE fills from ?province (may be empty)
WHERE {
  ?mountain wdt:P31/wdt:P279* wd:Q8502;  # instance of mountain, or a subclass
            wdt:P17 wd:Q869;             # country is Thailand (fixed Q, not a ?variable)
            wdt:P2044 ?elev.             # elevation
  FILTER(?elev > 1000)                   # keep only taller than 1000 m
  OPTIONAL { ?mountain wdt:P131 ?province. }  # province/district IF listed
  SERVICE wikibase:label {               # fills ?mountainLabel and ?provinceLabel
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
  }
}
ORDER BY DESC(?elev)                     # tallest first
```

**What each line does**

- `?mountain wdt:P31/wdt:P279* wd:Q8502` — mountain or subclass (peak, volcano, …).
- `wdt:P17 wd:Q869` — country is Thailand. Object is a fixed `wd:`, not a `?variable`, because the question names the country.
- `wdt:P2044 ?elev` — elevation in metres (Wikidata’s usual unit for this property).
- `FILTER(?elev > 1000)` — drop anything at or under 1000 m. Same idea as pop > 1 million in 7.2.
- `OPTIONAL { ?mountain wdt:P131 ?province. }` — admin area (province / district) if present. `P131` is “located in”, not always a changwat — slide allows that.
- `ORDER BY DESC(?elev)` — tallest first. No `LIMIT` — slide does not cap the list.

**Why this prefix:** name, height, country are simple facts. Province is optional **data**, still `wdt:`.

### 7.6 Prime Ministers of Thailand

**Q:** Find people who have held the position of Prime Minister of Thailand. Display their name, start date, end date if available, how many days they were in office, age at the start of their term, and age at the end of their term. Sort by start date from earliest to latest.

Obama pattern. `wdt:P39` only says “is/was PM”. Start, end, days, age need the **statement**. One person, two terms → two rows.

```sparql
SELECT
  ?pm                                    # the person
  ?pmLabel                               # name — SERVICE fills this
  ?start                                 # term start
  ?end                                   # term end (empty if still in office)
  ?days                                  # days in office (computed below)
  ?ageStart                              # age at start (computed below)
  ?ageEnd                                # age at end, or age today if sitting (computed below)
WHERE {
  ?pm p:P39 ?st.                         # walk to the POSITION STATEMENT (?st is NOT the job)
  ?st ps:P39 wd:Q12376089;               # that statement's job = PM of Thailand
      pq:P580 ?start.                    # qualifier: start of THIS term (required)
  OPTIONAL { ?st pq:P582 ?end. }         # qualifier: end of THIS term, if finished
  OPTIONAL { ?pm wdt:P569 ?birth. }      # date of birth (on the person, not the statement)

  BIND(COALESCE(?end, NOW()) AS ?endOrNow)           # no end → use today
  BIND(?endOrNow - ?start AS ?days)                  # WDQS: date − date = days in office
  BIND(YEAR(?start) - YEAR(?birth) AS ?ageStart)     # age at start ≈ year − year
  BIND(YEAR(?endOrNow) - YEAR(?birth) AS ?ageEnd)    # age at end (or today)

  SERVICE wikibase:label {               # turn ?pm → ?pmLabel
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,th".
  }
}
ORDER BY ASC(?start)                     # earliest term first
```

**What each line does**

- `?pm p:P39 ?st` — person has a **position-held statement**. `?st` is the blob, **not** the job title. `wdt:P39` would stop at “is/was PM” and lose start/end.
- `?st ps:P39 wd:Q12376089` — that statement’s main value = Prime Minister of Thailand. Drops other jobs the same person held.
- `pq:P580 ?start` — qualifier start time. Required (no `OPTIONAL`) so a term without a start is dropped.
- `OPTIONAL { ?st pq:P582 ?end. }` — end time if the term finished. Sitting PM → `?end` empty.
- `OPTIONAL { ?pm wdt:P569 ?birth. }` — date of birth on the **person**, not on the statement.
- `BIND(COALESCE(?end, NOW()) AS ?endOrNow)` — if `?end` is unbound, use today’s datetime. Lets you still compute days / age for the current PM.
- `BIND(?endOrNow - ?start AS ?days)` — WDQS treats `dateTime − dateTime` as **days**. That is “how many days in office”.
- `BIND(YEAR(?start) - YEAR(?birth) AS ?ageStart)` — age at start ≈ year of start minus year of birth (exam-level; ignores month/day).
- `BIND(YEAR(?endOrNow) - YEAR(?birth) AS ?ageEnd)` — age at end, or age **today** if still in office.
- `ORDER BY ASC(?start)` — earliest term first. One person, two terms → **two rows** (two `?st`). That is correct.

**Why `p:` here:** days and ages hang on **this term**, not on the person. Same P: `p:P39` statement, `ps:P39` the office, `pq:P580`/`pq:P582` the extras. `pq:` uses *different* P numbers (start/end), not `P39`.

---

## Takeaways

- SPARQL matches **triples** with `?variables`, not SQL tables.
- Prefix pick: `wd:` = thing; `wdt:` = simple fact; need extras on that fact → `p:` to `?st`, `ps:` value, `pq:` qualifier. `p:P39 ?x` is **not** the office.
- `SERVICE wikibase:label` fills `?xLabel`; then `ORDER BY` / `LIMIT`.
- Direct `wdt:` loses start/end; PM/president questions need the statement node.
