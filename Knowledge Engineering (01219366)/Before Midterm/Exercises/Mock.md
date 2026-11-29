# Midterm Guide — questions

Source: `References/Midterm Guide.pdf` (6 pages, image-only). Wording reconstructed in full from the sheets. Time and score as printed.

Total: **180 minutes · 75 points**

---

## 1. Property characteristics and cardinality

From the details of the following properties/relations, define cardinality restriction (if any), and explain the characteristics of that property.

**Property characteristics:** Functional, Inverse functional, Transitive, Symmetric, Asymmetric, Reflexive, Irreflexive

**1.1** Object property to represent **isSpouseOf** relation between two people where one person is a spouse of another person.
- Symmetric — if A isSpouseOf B, then B isSpouseOf A
- Irreflexive — no one is their own spouse
- Functional (assuming monogamy) — each person has at most one spouse
- Inverse Functional — follows from ==symmetric + functional==
- Cardinality: maxCardinality 1

**1.2** Object property to represent **underOf** relation between any two objects where one is located under the other one.
- Transitive — A under B, B under C ⟹ A under C
- Asymmetric — if A under B, B is not under A
- Irreflexive — nothing is under itself
- Cardinality: none

**1.3** Object property to represent **fromWinery** relation between a bottle of wine and a winery that produced it.
- Functional — each bottle comes from exactly one winery
- Cardinality: maxCardinality 1 (or exactCardinality 1)

**1.4** Object property to represent **heavierThanOrEqualTo** relation between any two objects
- Reflexive — an object is always ≥ itself in weight
- Transitive — A≥B and B≥C ⟹ A≥C
- Cardinality: none

**1.5** Object property to represent **knownOf** relation between any two people where one person knows the other person.
- Irreflexive — depends on convention; typically excluded since "knowing yourself" isn't meaningful here, so treat as irreflexive
- Cardinality: none

Time: 18 minutes · Score: 10 points

---

## 2. Theory / what happens

Answer the following questions:

**2.1** What will happen if you define a set of classes (let’s say class A, B, C) as disjoint classes?

**Answer**
- No individual can belong to more than one of A, B, C at the same time
- If something is asserted as an instance of two of these classes, the ontology becomes inconsistent (a reasoner will flag it)
- Enforces ==mutual exclusivity== between the classes

---

**2.2** What could be the result if in your ontology, you have:

- Classes A and B, and classes C and D are subclasses of class A
- Class A and B are set as disjoint classes
- Class E with two universal restrictions:
  - `isConsistOf` only B
  - `isConsistOf` only C

**Answer**

```
Class A
	Class C
	Class D
Class B
```

A ⊥ B 
- Class C ⊥ Class B
- Class D ⊥ Class B

Since Class C ⊥ Class B, it's impossible for Class E to isConsistOf both Class B and Class C at the same time

--- 

**2.3** What is enumerated class? Give an example of the situation where the class should be enumerated.

**Answer**
- A class defined by explicitly listing all its members (using oneOf), rather than by properties/restrictions
- The set of instances is closed and fixed — nothing else can ever belong to it
- Example: 
	- DaysOfWeek = {Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday} 
      — there will never be an 8th day, so listing them directly makes more sense than defining by a restriction
---

**2.4** What will you do if you want to state that a thing that is a pumpkin pie is a pie that has pumpkin as its filling?

**Answer**
- Translation: Every pie that has pumpkin is a pumpkin pie
- Define PumpkinPie as an equivalent class (defined class), not just a subclass
- PumpkinPie ≡ Pie ⊓ (hasFilling some Pumpkin)
- This makes it a necessary and sufficient condition — a reasoner can then auto-classify any Pie with Pumpkin filling as a PumpkinPie, and vice versa

```
Thing
	Filling
	Pie
```

**Class Restriction**

```
PumpkinPie
EquivalentTo
	Pie
	and (hasFilling some Pumpkin)  
```

---

**2.5** Suppose that **isToppingOf** is an ==inverse functional property== with Topping as a domain and IceCream as a range. What will happen if you add property isToppingOf to an instance `pineapple` with value `ice-cream-1` (`pineapple --isToppingOf--> ice-cream-1`) and add isToppingOf to an instance `corn-flakes` with value `ice-cream-1`, where `pineapple` and `corn-flakes` are instances of Topping and `ice-cream-order1` is an instance of IceCream?

**Answer**
- Inverse functional = each range value (IceCream individual) can be linked from at most one subject
- pineapple —isToppingOf→ ice-cream-1
- corn-flakes —isToppingOf→ ice-cream-1
- Both point to the same IceCream individual → violates inverse functional unless pineapple and corn-flakes are the same individual
- Result: the reasoner will infer ==pineapple owl:sameAs corn-flakes==
- If they were declared as distinct individuals, this creates a direct inconsistency in the ontology

> [!tip] Inverse Functional
> A property P is inverse functional if: for a given object value, there is at most one subject that can have that value.
> 
> For our case, it means that IceCream can have at most 1 Topping


Time: 22 minutes · Score: 15 points

---

## 3. Design — solo singers and achievements

Design ontology about the solo singers and their achievements. The ontology must be able to answer the following questions:

- The songs they released, as well as the album of the songs
- The songs that they’ve collaborated (for example, John Legend featured in the song “Like I’m Gonna Lose You”)
- **Award winning:** the information about the award the singer received, including award name (such as MTV Awards, Grammy Awards, etc.), award category (such as Grammy Award for Best New Artist, MTV awards for Song of the Year, etc.), the work for which they received the award (such as song name or album name), and the year they received the award. For example, Taylor Swift won the Grammy Awards for Album of the Year in 2020 for the album Folklore; Billie Eilish won the Grammy Awards for Record of the Year in 2019 for the song Bad Guy; Dua Lipa won the Grammy Awards for Best New Artist in 2018
- **Award nomination:** the information about the award that they were nominated, including award name, award category, the work for which they were nominated, and the year of nomination. For example, Harry Styles was nominated for Grammy Award’s Best Pop Vocal Album in 2020 for his album Fine Line; Noah Cyrus was nominated for Grammy Award’s Best New Artist in 2020

**Remark:** Just design classes and properties of the classes. **DO NOT** write the property restrictions.

Please note that your answer for this question will be used again as a reference for the next question.


```
Thing
	Singer
	Song
	Album
	Award
	AwardCategory
	AwardRecord
		AwardWin
		AwardNomination
```


| Domain        | Property          | Range         |
| ------------- | ----------------- | ------------- |
| Singer        | releasedSong      | Song          |
| Song          | releasedBy        | Singer        |
| Album         | hasSong           | Song          |
| Song          | partOfAlbum       | Album         |
| Song          | hasFeaturedArtist | Singer        |
| Singer        | featuredInSong    | Song          |
| AwardRecord   | forAward          | Award         |
| AwardRecord   | forCategory       | AwardCategory |
| AwardRecord   | involvesSinger    | Singer        |
| AwardRecord   | forSong           | Song          |
| AwardRecord   | forAlbum          | Album         |
| AwardCategory | belongsToAward    | Award         |

|Domain|Property|Range|
|---|---|---|
|Singer|hasName|string|
|Song|hasTitle|string|
|Album|hasTitle|string|
|Award|hasName|string|
|AwardCategory|hasName|string|
|AwardRecord|hasYear|integer|

| CQ                        | Example                                      | DL Query                                                                                          | What it returns                                                                                                |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Q1a: songs released       | Taylor Swift's songs                         | `Song and (releasedBy value TaylorSwift)`                                                         | All Song individuals released by Taylor Swift                                                                  |
| Q1b: album of those songs | —                                            | Not a class query — read the `partOfAlbum`property value directly off each returned Song instance | The album each song belongs to                                                                                 |
| Q2: collaborations        | Songs John Legend featured in                | `Song and (hasFeaturedArtist value JohnLegend)`                                                   | Songs where John Legend is a featured artist (e.g. "Like I'm Gonna Lose You")                                  |
| Q3: award winning         | Taylor Swift's wins                          | `AwardWin and (involvesSinger value TaylorSwift)`                                                 | AwardWin instances for Taylor Swift — read `forAward`, `forCategory`, `forAlbum`/`forSong`, `hasYear` off each |
| Q3 (narrower)             | Which award + year for Folklore specifically | `AwardWin and (forAlbum value Folklore)`                                                          | The win record(s) tied to the album Folklore — gives award, category, year in one instance                     |
| Q4: award nomination      | Harry Styles' nominations                    | `AwardNomination and (involvesSinger value HarryStyles)`                                          | AwardNomination instances for Harry Styles — read the same four properties                                     |
| Q4 (narrower)             | Nominations in a specific category           | `AwardNomination and (forCategory value BestPopVocalAlbum)`                                       | All nominees for that specific award category, across singers                                                  |

Time: 40 minutes · Score: 14 points

---

## 4. Extend the singer ontology

If you want the ontology you designed for the previous item to be able to answer the following questions, do you need to add any concept or property to the designed ontology?

**4.1** What are the albums or songs that won the award in best movie soundtrack category, such as American Music Award for Top Soundtrack, Academy Award for Best Original Song, Academy Award for Best Original Score?

**Answer** No extension needed. `AwardCategory` and `AwardWin` (with `forCategory`, `forAlbum`/`forSong`) already support this query.

**4.2** Who is the main singer of the song that the singer in question featured in?

**Answer** Yes. Add `hasMainArtist` (Song → Singer) / inverse `isMainArtistOf`, since `hasFeaturedArtist` only captures the featured role, not the main performer.

**4.3** What is the genre of the song that won the singer the award?

**Answer** Yes. Add class `Genre` and property `hasGenre` (Song → Genre), since genre isn't represented anywhere in the original ontology.

If yes, please explain the ontology structure of the extended part with the supporting reason. If no, please explain your reason or how you can answer that question based on your original ontology.

Time: 25 minutes · Score: 9 points

---

## 5. Define pizza classes (restrictions)

Define the following classes in terms of properties and property restrictions.

**Restriction:** Cardinality restriction (min, max, exact), Universal restriction (allValuesFrom / only), Existential restriction (someValuesFrom / some), hasValue restriction

**All available classes**

```
Food
    Pizza
        NonVegetarianPizza
        KidPizza
        VeggiePizza
        HealthyPizza
        ThinandCrispyGoatCheesePizza
    PizzaBase
        DeepPanBase
        ThinandCrispyBase
    PizzaTopping
        SpicyHerb → Chilli, Pepper, Cajun, Paprika
        Meat     → Beef, Pork, Chicken, Sausage, Ham
        Seafood  → Fish, Prawn, Shellfish
        Cheese   → Mozzarella, Parmesan, GoatCheese, Gorgonzola
        Vegetable → Mushroom, Spinach, Carrot, Broccoli, Potato

Spiciness → Hot, Medium, Mild
```

**Available properties**

| Property | Domain | Value / Range |
| --- | --- | --- |
| hasBase | Pizza | PizzaBase |
| hasTopping | Pizza | PizzaTopping |
| hasSpicyLevel | Pizza | Spiciness |

You can create a new superclass whose subclasses consist of only available classes. For example, define a new class to refer to root vegetable, namely `RootVegetable`, which consists of Carrot and Potato.

**5.1** Define class **KidPizza**, which is a mild-spiciness pizza that contains at least cheese and ham.

```
KidPizza
EquivalentTo
	Pizza
	and (haveSpicyLevel value Mild)
	and (hasTopping some Cheese) 
	and (hasTopping value Ham)
```

**5.2** Define class **HealthyPizza**, which is a pizza that doesn’t contain meat and spicy herb, and for the cheese, it can have only one kind of cheese topping.

```
HealthyPizza
EquivalentTo
	Pizza
	and not (hasTopping some Meat) 
	and not (hasTopping some SpicyHerb) 
	and (hasTopping max 1 Cheese)
```

**5.3** Define class **ThinandCrispyMozzaPizza**, which is a thin and crispy base pizza that can contain any topping together with Mozzarella cheese and Mozzarella cheese only. (i.e. For cheese topping, this pizza can’t contain other kinds of cheese except mozzarella cheese.)

```
ThinandCrispyMozzaPizza 
EquivalentTo
    Pizza
    and (hasBase value ThinandCrispyBase)
    and (hasTopping max 1 Cheese)
    and (hasTopping value Mozzarella)
```

**5.4** Define class **VeggiePizza**, which is a pizza that doesn’t contain anything that comes from animal flesh (เนื้อสัตว์).

```
VeggiePizza 
EquivalentTo
    Pizza
    and not (hasTopping some Meat)
    and not (hasTopping some Seafood)
```

Time: 25 minutes · Score: 12 points

---

## 6. Faculty of Engineering, Kasetsart University

The excerpt below is the information about Faculty of Engineering, Kasetsart University. From the provided information, decide what should be the concepts (==classes==) and relations (==properties==), and represent them in a form of an ontology. Please also provide ==property restriction== and ==cardinality restriction== if they were stated in the excerpt. Please name the classes and properties appropriately. If you’re not sure that the names are clear enough, please provide the definition of that class/property.

The purpose of this ontology is to keep information about the **university** and **students**. In this university, normally, a **faculty** can have many **departments**, while a department can operate under only one faculty. Each department can have many **academic programs**. For example, Department of Computer Engineering has 5 academic programs, which are Doctoral degree in Computer Engineering, Master of Engineering in Computer Engineering, Master of Science in Information Technology, Bachelor of Engineering in Computer Engineering, and Bachelor of Engineering in Software and Knowledge Engineering. Academic programs can be classified into **3 types**, which are bachelor degree program, master degree program, and doctoral degree program.

Information that we want to keep about the students are their name, student ID, their academic program that they enrolled, their department and their faculty. Moreover, we want to keep track of the grade of each subject that the students registered, as well as their GPA (accumulated grade point average). Only people who are older than 17 years old can be applied as a student in this university.

Students are classified into 3 **groups**, which are undergraduate students, master students, and doctoral students. Undergraduate students are those that study in bachelor degree program. Master students are those that study in master degree program. Doctoral students are those that study in doctoral degree program. In this university, one student can study in only one academic program at a time.

Moreover, based on their GPA, students are also considered as normal students, probation students, retired students.

```
Thing
    Person
        Student
            UndergraduateStudent
            MasterStudent
            DoctoralStudent
    Faculty
    Department
    AcademicProgram
        BachelorProgram
        MasterProgram
        DoctoralProgram
    Subject
    SubjectRecord
```

**Object Properties**

| Domain          | Property            | Range           |
| --------------- | ------------------- | --------------- |
| Faculty         | hasDepartment       | Department      |
| Department      | belongsToFaculty    | Faculty         |
| Department      | hasProgram          | AcademicProgram |
| AcademicProgram | belongsToDepartment | Department      |
| Student         | enrolledIn          | AcademicProgram |
| AcademicProgram | enrolledBy          | Student         |
| SubjectRecord   | forStudent          | Student         |
| SubjectRecord   | forSubject          | Subject         |

**Data Properties**

|Domain|Property|Range|
|---|---|---|
|Person|hasAge|integer|
|Student|hasName|string|
|Student|hasStudentID|string|
|Student|hasGPA|decimal|
|SubjectRecord|hasGrade|string|
|Faculty|hasName|string|
|Department|hasName|string|
|AcademicProgram|hasName|string|
|Subject|hasName|string|

**Step 5: Class Restrictions (only what's explicitly stated)**

```
Department
SubClassOf
    Thing
    belongsToFaculty exactly 1 Faculty
```

_Directly from: "a department can operate under only one faculty."_

```
Student
SubClassOf
    Person
    hasAge some integer[>17]
    enrolledIn exactly 1 AcademicProgram
```

_"Only people older than 17 years old can be applied as a student" → the age facet restriction._  
_"One student can study in only one academic program at a time" → the `exactly 1` cardinality on `enrolledIn`._

```
AcademicProgram
SubClassOf
    Thing
    belongsToDepartment exactly 1 Department
```

_This one is not stated as explicitly as the faculty/department rule — it's inferred from the worked example (Computer Engineering's 5 programs all sit under one department). Flag this as a reasonable design assumption rather than a directly quoted restriction, in case your instructor wants you to distinguish "stated" vs "inferred."_

**Step 6: Defined classes (student type by program)**

```
UndergraduateStudent EquivalentTo Student and (enrolledIn some BachelorProgram)
MasterStudent        EquivalentTo Student and (enrolledIn some MasterProgram)
DoctoralStudent      EquivalentTo Student and (enrolledIn some DoctoralProgram)
```

_Same reasoning as `VegetarianDish` — don't hand-assert these types, derive them from the program the student is enrolled in._

**Step 7: Defined classes (student status by GPA)**

```
NormalStudent    EquivalentTo Student and (hasGPA some decimal[>=2.0])
ProbationStudent EquivalentTo Student and (hasGPA some decimal[>=1.5, <2.0])
RetiredStudent   EquivalentTo Student and (hasGPA some decimal[<1.5])
```

_The excerpt doesn't give exact GPA cutoffs, so these thresholds are placeholders — call this out explicitly in your answer, since a real KU policy would specify exact numbers (e.g. GPA < 1.5 triggers retirement) that you weren't given here._

**Step 8: Why SubjectRecord instead of a direct property**

If you tried `Student hasGrade string` directly, you'd lose track of _which subject_ that grade belongs to once a student has taken more than one course — same problem the `AwardWin` class solved for the singer ontology. `SubjectRecord` bundles `forStudent`, `forSubject`, and `hasGrade` into one instance per course-taken, so a query like "what grade did this student get in this subject" resolves cleanly instead of returning an ambiguous list.

Time: 50 minutes · Score: 15 points
