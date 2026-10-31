Absolutely. I’d make the scenario deliberately **ambiguous enough that students cannot simply map department → subdomain → bounded context**. The key is that the organizational structure is based on one axis, while the business capabilities and models are based on another.

Below is a self-contained case you can give students first, followed by a **teacher's answer key**.

---

# Strategic DDD Case Study: University Platform

## Part 1 — Context and Problem

### The University

**Global University** is a large international university with approximately 80,000 students.

It offers undergraduate, master's, and doctoral programs, both on campus and online.

Over the last few years, the university has grown significantly and has reorganized its technology and business departments.

The current organizational structure is:

```text
Global University
│
├── Undergraduate Division
│
├── Postgraduate Division
│
├── Online Education Division
│
├── Student Services Division
│
└── Finance Division
```

Each division has considerable autonomy and has its own product and engineering teams.

For example:

### Undergraduate Division

Responsible for everything related to undergraduate students:

* undergraduate admissions
* course enrollment
* student schedules
* exams
* grades
* tuition information
* student notifications

### Postgraduate Division

Responsible for:

* master's admissions
* master's enrollment
* thesis management
* exams
* grades
* tuition information
* student notifications

### Online Education Division

Responsible for:

* online program enrollment
* online course access
* online exams
* grades
* online payments
* notifications

The university originally built separate software systems for each division.

As a result, the technology landscape currently looks roughly like this:

```text
Undergraduate Division
        │
        └── Undergraduate Platform

Postgraduate Division
        │
        └── Postgraduate Platform

Online Education Division
        │
        └── Online Platform
```

However, the university has started experiencing significant problems.

---

## The Problems

The same concepts exist in multiple systems.

For example, all three platforms have something called a **Student**.

But they behave differently.

The Undergraduate system defines a student as:

> A person enrolled in at least one undergraduate program.

The Postgraduate system defines a student as:

> A person admitted to a postgraduate program.

The Online system defines a student as:

> A person with access to at least one online course.

The systems also have different concepts of **Enrollment**.

In the Undergraduate system:

> Enrollment means registering for a course during an academic semester.

In the Online system:

> Enrollment means purchasing access to an online course.

In the Postgraduate system:

> Enrollment is associated with joining a program and registering for its modules.

The university therefore has three different implementations of concepts such as:

* Student
* Enrollment
* Course
* Assessment
* Payment
* Notification

This has led to duplicated functionality and increasing integration problems.

---

# Organizational Reorganization

The university's management now wants to reorganize again.

Instead of organizing around education divisions, they want to organize around **student journeys**.

The proposed organization is:

```text
Global University
│
├── Recruitment & Admissions
│
├── Learning Experience
│
├── Assessment
│
├── Student Administration
│
└── Finance
```

The intention is that each department should be responsible for a particular part of the student's experience **across all types of students**.

For example:

### Recruitment & Admissions

Responsible for:

* attracting applicants
* applications
* admissions
* offers
* acceptance

### Learning Experience

Responsible for:

* courses
* learning materials
* course access
* schedules
* student progress

### Assessment

Responsible for:

* exams
* assignments
* grading
* assessment rules
* academic results

### Student Administration

Responsible for:

* student records
* enrollment administration
* program administration
* certificates

### Finance

Responsible for:

* tuition
* invoices
* payments
* refunds

The university expects the new structure to result in something like:

```text
Recruitment & Admissions
        │
        ├── Undergraduate
        ├── Postgraduate
        └── Online

Learning Experience
        │
        ├── Undergraduate
        ├── Postgraduate
        └── Online

Assessment
        │
        ├── Undergraduate
        ├── Postgraduate
        └── Online

Student Administration
        │
        ├── Undergraduate
        ├── Postgraduate
        └── Online

Finance
        │
        ├── Undergraduate
        ├── Postgraduate
        └── Online
```

The CTO asks your DDD team to perform a **Strategic DDD exercise**.

---

# Questions for Students


## Question 0 — Organization vs subdomain vs BC
Explain the distinction between:

* organizational department
* subdomain
* bounded context

## Question 1 — Identify the Subdomains

What are the likely **subdomains** of Global University?

For each subdomain:

1. Give it a name.
2. Explain the business problem/capability it represents.
3. Classify it as:

    * Core
    * Supporting
    * Generic

---

## Question 2 — Identify the Bounded Contexts

Propose the likely **Bounded Contexts**.

Explain the reasoning behind and how would you identify and refine the bounded contexts.

---

## Question 3 — Should There Be One Bounded Context per Department?

The CTO proposes:

> "We now have five departments, so let's create five bounded contexts: Admissions, Learning, Assessment, Student Administration and Finance."

Do you agree?

Why or why not?

---

## Question 4 — What Should Happen to "Student"?

The word **Student** currently has several meanings.

Should the university create a single canonical `Student` model shared by the entire organization?

Explain your reasoning.


---

## Question 5 — Stewardship of Bounded Context?

Define Stewardship and explain how would you decide the stewardship of the software.


---

# Teacher's Answer Key


Original organization: Optimized around customer segments (Undergraduate, Postgraduate, Online).
New organization: Optimized around business capabilities (Admissions, Learning, Assessment, etc.).
The reorganization doesn't create the subdomains. 
It makes the organizational structure more closely reflect the business capabilities that already exist.

Each software service (Undergraduate, postgraduate, online) has its own definition of concepts like Student, enrollment, etc...
this points to think that each service holds a bounded context with its ubiquitous language.
But, at the same time, it's said that there are functionality duplication between systems and
this open the door to interpret that bounded context can be re assessed.

Looks like multiple Subdomains will be served by few Bounded Context


## 1. Likely Subdomains
Key: Subdomains are business capabilities and those not change with the organization structure.

A strong answer would probably identify something like:

| Subdomain                 | Strategic classification              | Why                                                                         |
| ------------------------- | ------------------------------------- | --------------------------------------------------------------------------- |
| Recruitment & Admissions  | Supporting/Core depending on strategy | Acquiring and admitting students                                            |
| Learning Experience       | **Core**                              | Central to delivering the university's educational value                    |
| Assessment                | **Core**                              | Determines academic evaluation and outcomes                                 |
| Student Administration    | Supporting                            | Necessary to operate the university but usually not its main differentiator |
| Finance                   | Supporting / Generic                  | Important but unlikely to differentiate the university                      |
| Identity & Authentication | Generic                               | Commodity capability                                                        |
| Notifications             | Generic                               | Commodity capability                                                        |
| Payments                  | Generic                               | Often commodity infrastructure/service                                      |

The important thing is that **students should justify the classification** rather than merely label everything related to students as Core.
Ex: For an elite university Recruitment & Admissions can be core.
There is also no universally correct classification. For example, an online university could consider its Learning Experience highly differentiating while a certification institution might consider Assessment part of its core competitive advantage.

---

# 2. Likely Bounded Contexts

Key: Looks like Undergraduate, Postgraduate and Online are bounded context because each have its own definition of the same entity,
but at the same time there are duplication so we can do some Event Storming to re assess the bounded contexts

We have to check if the duplicated functionality belongs to one of the existing bounded context or if we will have to extract it to a new one.

# 3. Department ≠ Bounded Context

The correct answer is **no**.

The organizational department is an organizational concept, a boundary around people.

A bounded context is a **model boundary**.

They can align, but they don't have to.


# 4. Student

There should **not necessarily be one universal Student model**.

The same person can therefore appear as different concepts in different contexts.

This is not duplication that must automatically be eliminated.

It can be **intentional model separation**.

A particularly good answer might say:

> "Student" is a shared identity/person concept, but that doesn't imply that every context should share the same `Student` domain object.

---


# 5. Stewardship / Ownership

DDD does **not** say:

> One bounded context = one team.

Instead:

> A bounded context needs clear stewardship, and the organizational structure should support that stewardship.

Each BC should have it team and its costumers would be the different departments.  
