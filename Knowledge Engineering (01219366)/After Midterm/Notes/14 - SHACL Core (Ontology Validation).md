**Course:** KE (Knowledge Engineering) · Kasetsart University  
**Lecturer:** Hutchatai Chanlekha  
**Source:** `After Midterm/References/14-SHACL_cut.pdf`

> **SHACL** checks whether an RDF **data graph** obeys rules written in a **shapes graph**. You get a **validation report** — not rewritten data.

**Playground:** https://shacl.org/playground/  
**Spec (deck ≈ §1.4–§4.8.3):** https://www.w3.org/TR/shacl/

---

## Learning outcomes

| | You should be able to… |
| --- | --- |
| **READ** | Point to shapes graph, data graph, focus node, value node, and a validation result |
| **WRITE** | Build a `sh:NodeShape` with nested property shapes and Core constraints |
| **TEST** | Run validation, read why something failed, fix data or shape |

---

## 📍 Roadmap

| Part | Topic |
| --- | --- |
| 1 | Mental model — one tiny example end-to-end |
| 2 | Anatomy of a shape (targets, path, focus vs value) |
| 3 | Reading the validation report |
| 4 | Constraint families (with tiny examples) |
| 5 | Course exercise (`Course1` / `Course2`) |
| 6 | Traps that trip people up |
| A | Constraint cheat sheet (lookup only) |

---

# PART 1: Mental model

- OWL/RDFS say what *can* be true. 
- **SHACL says what *must* be true** for your data to be accepted (forms, APIs, quality checks).

Two RDF graphs go in; a report comes out:

```text
Data graph  +  Shapes graph  →  SHACL validator  →  Validation report
```

>**Analogy**: กระดาษคำตอบ + เฉลย

![[shacl_workflow.png|658]]

> [!warning] SHACL does not repair
> The validator only **detects** problems. It does not insert missing triples or rewrite values.

### Running example

![[shacl_example.png|668]]

| Person | Age | Email   | Result                     |
| ------ | --- | ------- | -------------------------- |
| Ann    | 24  | present | **conforms**               |
| Ben    | 16  | missing | fails **both** constraints |

**Core idea**: *“who do we check?” → “what values do we look at?” → “what must be true about them?”*

---

# PART 2: Anatomy of a shape

## 2.1 Node shape vs property shape

| Kind | Type | Checks… |
| --- | --- | --- |
| **Node shape** | `sh:NodeShape` | the **focus node** itself (no `sh:path`) |
| **Property shape** | usually nested with `sh:property` | **value nodes** reached from the focus node via `sh:path` |

Person example:
- `ex:PersonShape` is a **node shape** targeting people.
- The blank nodes under `sh:property` are **property shapes** for `ex:age` and `ex:email`.

All constraints on one shape are **AND** — every one must hold.

## 2.2 Focus node vs value node

![[shacl_focus_node_paths.svg|572]]

- **Focus node** = the node currently under a shape (e.g. `ex:Ben` under `ex:PersonShape`).
- **Value nodes** = what you get by walking `sh:path` from that focus node.
- Property-shape constraints apply to those **value nodes**, not to the focus node directly.

## 2.3 Targets — who gets checked first?

A target picks the **initial** focus nodes for a shape.

**Sample data**:

```turtle
ex:Ann a ex:Person ;
  ex:age 24 ;
  ex:email "ann@example.org" .

ex:Ben a ex:Person ;
  ex:age 16 .

ex:Course1 a ex:Course ;
  ex:instructor ex:TeacherA .

ex:TeacherA a ex:Teacher .
# note: TeacherA has no ex:age triple
```

> `a` is Turtle shorthand for `rdf:type` (“is an instance of”).

| Target | Picks | Focus nodes from the sample |
| --- | --- | --- |
| `sh:targetClass ex:Person` | every SHACL instance of that class *(most common in this course)* | `ex:Ann`, `ex:Ben` |
| `sh:targetNode ex:Ann` | named nodes you list | `ex:Ann` only |
| `sh:targetSubjectsOf ex:age` | subjects of triples with that predicate | `ex:Ann`, `ex:Ben` (`TeacherA` not included — no `ex:age`) |
| `sh:targetObjectsOf ex:instructor` | objects of triples with that predicate | `ex:TeacherA` |

Nested shapes (`sh:node`, nested `sh:property`) can validate nodes that were **never** listed as a target — they are reached from a parent focus node.

## 2.4 Paths — how you walk to values

For this course you almost always need a **single predicate**:

```turtle
sh:path ex:age
```

Less common (know the names; look up syntax when needed):

| Path | Idea |
| --- | --- |
| Sequence | follow several properties in order |
| Alternative | any of several properties |
| Inverse | walk a property **backward** |
| `zeroOrMore` / `oneOrMore` / `zeroOrOne` | repeat / optional steps |

## 2.5 Severity and messages

![[14/shacl_severity_and_messages.png|588]]

| Property | Use |
| --- | --- |
| `sh:severity` | `sh:Violation` (default), `sh:Warning`, or `sh:Info` |
| `sh:message` | human text copied into results |
| `sh:deactivated true` | turn a shape off without deleting it |

`sh:name`, `sh:description`, `sh:order`, `sh:group`, `sh:defaultValue` are **UI/docs helpers** — they do not drive Core pass/fail by themselves.

**Example**:

![[shacl_shapes_data_report.svg|792]]

- **Datatype (Warning):** the value is typed `xsd:anyURI`, but shape `_:b1` requires `xsd:string`. Since the types differ, the check fails, and the shape's `sh:severity sh:Warning` makes it a warning.
- **maxLength (Violation):** `http://toomanycharacters` is 24 characters, but shape `_:b2` allows at most 10. This shape has no severity set, so it defaults to a violation.

---

# PART 3: Reading the validation report

A report answers two questions:
1. Overall: did **anything** fail? → `sh:conforms true|false`
2. Per failure: **which node**, **which path**, **which constraint**, **what value**?

**Example**:

```turtle
[ a sh:ValidationReport ;
  sh:conforms false ;
  sh:result [
    a sh:ValidationResult ;
    sh:focusNode ex:Ben ;
    sh:resultPath ex:age ;
    sh:value 16 ;
 
    sh:resultSeverity sh:Violation ;
  ]
] .
```

When debugging: 
- start from `sh:focusNode` + `sh:resultPath` + `sh:sourceConstraintComponent`
- then decide whether to fix the **data** or loosen/tighten the **shape**.

> [!warning] Severity trap
> In SHACL Core, **any** result (including `sh:Warning`) makes `sh:conforms` **false**. “Warning” is a label, not a soft pass.

---

# PART 4: Constraint families (learn by question)

You do **not** need to memorize every keyword first. Ask what you want to enforce, then pick the family.

### “Does this property exist / how many values?”

```turtle
sh:path ex:email ;
sh:minCount 1 ;   # at least one
sh:maxCount 1 ;   # at most one
```

Without `minCount`, other constraints are **optional** — if the property is absent, there are no value nodes to fail datatype/range/pattern.

### “What kind of value is allowed?”

```turtle
sh:datatype xsd:integer ;     # literal type (exact; xsd:int ≠ xsd:integer)
sh:class ex:Teacher ;         # IRI/blank node instance of a class
sh:nodeKind sh:IRI ;          # IRI / BlankNode / Literal / combos
```

### “Is the number / string in range?”

```turtle
sh:minInclusive 1 ; sh:maxInclusive 6 ;
# numeric value must be ≥ 1 and ≤ 6 (e.g. course credits)

sh:pattern "^AI-[0-9]{3}$" ;
# string must match regex: starts with AI-, then exactly 3 digits (e.g. AI-101)
# ^ = start, $ = end, [0-9]{3} = three digits

sh:minLength 3 ; sh:maxLength 50 ;
# string length (character count) must be between 3 and 50 inclusive
```

### “Must values come from a fixed set?” vs “must this exact term appear?”

| Need                                           | Constraint                            |
| ---------------------------------------------- | ------------------------------------- |
| Every value ∈ {A, B}                           | `sh:in ( A B )`                       |
| At least one value **exactly** `A` (extras OK) | `sh:hasValue A`                       |
| Property required **and** from a set           | `sh:minCount 1` **and** `sh:in ( … )` |

```turtle
# level must be one of these (and, with minCount, must exist)
sh:path ex:level ;
sh:minCount 1 ;
sh:in ( ex:Undergraduate ex:Graduate ) .
```

### “Compare two properties on the same node”

```turtle
sh:path ex:discountPrice ;
sh:lessThanOrEquals ex:listPrice .   # every discount ≤ every list price
```

Also: `sh:equals`, `sh:disjoint`, `sh:lessThan`.

### “Combine / nest shapes”

| Keyword                                   | Meaning                                                    | Example                                                                                                                               |
| ----------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `sh:node Shape`                           | each value must conform to that **node** shape             | `ex:address` values must satisfy `ex:AddressShape` (e.g. must have a city)                                                            |
| `sh:property [ … ]`                       | nested property shape (the usual nesting)                  | Inside `ex:PersonShape`: `sh:property [ sh:path ex:age ; sh:minInclusive 18 ]`                                                        |
| `sh:and` / `sh:or` / `sh:xone` / `sh:not` | logical combine of shapes                                  | `sh:or ( ex:StudentShape ex:StaffShape )` → value must fit **at least one**; `sh:xone` → **exactly one**; `sh:not` → must **not** fit |
| `sh:closed true`                          | forbid unexpected properties (plus `sh:ignoredProperties`) | Person may only have listed paths (e.g. name/age); extra `ex:salary` → violation (unless ignored)                                     |

Full keyword list → **Appendix A**. For exams/labs, cardinality + datatype/class + range/pattern + `sh:in` / `sh:hasValue` cover almost everything.

---

# PART 5: Course exercise

**Tool:** https://shacl.org/playground/

The playground opens with a Person/Bob **demo**. For this exercise: set **both** panes to **Turtle**, replace the demo text, click **Update** on each pane, then read the **Validation Report**.

### Spot problems before writing shapes

| Course | Likely issues |
| --- | --- |
| `Course1` | OK if `TeacherA` is a `Teacher` and code matches the pattern |
| `Course2` | no `courseCode`; credits `8` (if max is 6); level `Unknown` not in allowed set; `TeacherB` may not be typed as `Teacher` |

### Shapes Graph

```turtle
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ex: <http://example.com/ns#> .

ex:CourseShape a sh:NodeShape ;
  sh:targetClass ex:Course ;

  sh:property [
    sh:path ex:courseCode ;
    sh:minCount 1 ;
    sh:datatype xsd:string ;
    sh:pattern "^AI-[0-9]{3}$" ;
  ] ;

  sh:property [
    sh:path ex:credits ;
    sh:datatype xsd:integer ;
    sh:minInclusive 1 ;
    sh:maxInclusive 6 ;
  ] ;

  sh:property [
    sh:path ex:instructor ;
    sh:minCount 1 ;
    sh:class ex:Teacher ;
  ] ;

  sh:property [
    sh:path ex:level ;
    sh:minCount 1 ;
    sh:in ( ex:Undergraduate ex:Graduate ) ;
  ] .
```

### Data Graph 

```turtle
@prefix ex: <http://example.com/ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:TeacherA a ex:Teacher .

ex:Course1 a ex:Course ;
  ex:courseCode "AI-101" ;
  ex:credits 3 ;
  ex:level ex:Undergraduate ;
  ex:instructor ex:TeacherA .

ex:Course2 a ex:Course ;
  ex:credits 8 ;
  ex:level ex:Unknown ;
  ex:instructor ex:TeacherB .
```

### Expected report

| Focus | Outcome |
| --- | --- |
| `ex:Course1` | conforms (`TeacherA` is a `Teacher`, code/credits/level OK) |
| `ex:Course2` | **4** violations — see below |

![[14/shacl_course2_validation_report.png]]

#### The 4 `Course2` errors explained

**1. `ex:courseCode` — `MinCountConstraintComponent`**

- Shape: `sh:minCount 1` → at least one course code required  
- Data: `Course2` has **no** `ex:courseCode` triple  
- Why fail: missing required property  
- Fix data: add e.g. `ex:courseCode "AI-102" ;` (must also match the pattern)

**2. `ex:credits` — `MaxInclusiveConstraintComponent`**

- Shape: `sh:maxInclusive 6` (and `minInclusive 1`) → credits must be 1…6  
- Data: `ex:credits 8`  
- Why fail: `8 > 6`  
- Fix data: change credits to a value ≤ 6 (e.g. `3`)

**3. `ex:instructor` — `ClassConstraintComponent`**

- Shape: `sh:class ex:Teacher` → every instructor value must be an instance of `ex:Teacher`  
- Data: `ex:instructor ex:TeacherB`, but only `ex:TeacherA a ex:Teacher` is asserted — **`TeacherB` has no type**  
- Why fail: `TeacherB` is not known to be a `Teacher`  
- Fix data: add `ex:TeacherB a ex:Teacher .`

**4. `ex:level` — `InConstraintComponent`**

- Shape: `sh:in ( ex:Undergraduate ex:Graduate )` → level must be one of those two IRIs  
- Data: `ex:level ex:Unknown`  
- Why fail: `ex:Unknown` is **not** in the allow-list  
- Fix data: use `ex:Undergraduate` or `ex:Graduate`

After fixing all four and re-running, `sh:conforms` should become `true`.

---

# PART 6: Common traps

1. **Optional by default** — `sh:datatype` / range / `sh:pattern` alone do **not** require the property. Add `sh:minCount 1` when it must exist.
2. **Exact terms** — `sh:in` and `sh:hasValue` match precise RDF terms, not “looks like the same number/string.”
3. **Exact datatypes** — `"23"^^xsd:int` fails `sh:datatype xsd:integer` (no silent conversion).
4. **Not repair** — the report points; you (or another tool) fix the graph.
5. **Warnings still fail conformance** — Core `sh:conforms` is false if any result exists.

---

# ✅ One-page recap

```text
Who?     target  →  focus nodes
What?    sh:path →  value nodes
Rules?   constraints (AND)
Out?     report: conforms? + focus/path/component/value
```

| Confused? | Use |
| --- | --- |
| Must the property exist? | `sh:minCount 1` |
| Every value from a fixed list? | `sh:in ( … )` |
| This exact value must appear? | `sh:hasValue …` |
| Nested structure on a value? | `sh:node` / nested `sh:property` |

**Pipeline:** write shape → validate → read focus + path + component → fix data or shape → repeat.

---

# Appendix A — Constraint cheat sheet

Lookup only. Prefer Part 4 while learning.

### Value type

| Constraint | Requires |
| --- | --- |
| `sh:class` | value is instance of a class |
| `sh:datatype` | literal of that datatype |
| `sh:nodeKind` | IRI / BlankNode / Literal (or combo) |

### Cardinality

| Constraint | Requires |
| --- | --- |
| `sh:minCount` | ≥ N values (`0` = no minimum) |
| `sh:maxCount` | ≤ N values |

### Value range (literals)

| Constraint | Requires |
| --- | --- |
| `sh:minExclusive` / `sh:minInclusive` | value `>` / `≥` bound |
| `sh:maxExclusive` / `sh:maxInclusive` | value `<` / `≤` bound |

### String-based

| Constraint | Requires |
| --- | --- |
| `sh:minLength` / `sh:maxLength` | string length bounds |
| `sh:pattern` | regex match |
| `sh:languageIn` | allowed language tags |
| `sh:uniqueLang` | no two values share the same language tag |

### Property pair (same focus node)

| Constraint | Requires |
| --- | --- |
| `sh:equals` | value set equals another property’s |
| `sh:disjoint` | value sets disjoint |
| `sh:lessThan` / `sh:lessThanOrEquals` | each value `<` / `≤` all objects of other property |

### Logical

| Constraint | Requires |
| --- | --- |
| `sh:not` | does **not** conform to given shape |
| `sh:and` | conforms to **all** listed shapes |
| `sh:or` | conforms to **≥ 1** listed shape |
| `sh:xone` | conforms to **exactly one** listed shape |

### Shape-based / other

| Constraint | Requires |
| --- | --- |
| `sh:node` | value conforms to a node shape |
| `sh:property` | nested property shape(s) |
| `sh:qualifiedValueShape` + min/max | count of values that match a shape |
| `sh:closed` (+ `sh:ignoredProperties`) | only listed properties allowed |
| `sh:hasValue` | **≥ 1** value equals the given term |
| `sh:in` | **every** value is in the given list |

### Prefixes (deck)

| Prefix | Namespace |
| --- | --- |
| `sh:` | `http://www.w3.org/ns/shacl#` |
| `ex:` | `http://example.com/ns#` |
| `rdf:` / `rdfs:` / `xsd:` | usual W3C namespaces |
