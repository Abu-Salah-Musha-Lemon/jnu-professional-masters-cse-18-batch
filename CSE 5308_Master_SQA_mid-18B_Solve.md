<div align="center">
  
# **Jagannath University**

### **Department of Computer Science and Engineering**
M.Sc. in Computer Science and Engineering (Professional)
**3rd Semester Midterm Examination (18B)**<br>
**Course Title:** Software Quality Assurance and Testing
**Course Code:** CSE 5308<br>
**Time:** 1 Hour &emsp; **Total Marks:** 20
<hr>

**Instructions:** Answer any 2 of the following questions.

</div>

## **Question 1**

**a.** Write down the difference between CPM and PERT networks. **[4]**

**b.** Consider the following project, which needs to be scheduled properly. The second and third columns of the table show the duration of each task and task dependency. Draw the activity network using the table given below. **[6]**

| Activity | Duration (days) | Immediate Predecessors |
| -------- | --------------- | ---------------------- |
| T1       | 5               | –                      |
| T2       | 10              | –                      |
| T3       | 15              | T1, T2                 |
| T4       | 16              | T2, T3                 |
| T5       | 18              | T3, T2                 |
| T6       | 10              | T3, T5                 |
| T7       | 13              | T4, T6                 |
| T8       | 10              | T7, T6                 |

## **Question 2**

**a.** What is FTR? Write down the difference between bugs, errors and defects. **[3]**

**b.** Assume that 30 errors have been introduced in the requirements model and that each error will be multiplied by a factor of 3:1 into design, and an additional 20 design errors are introduced. These are then amplified 4:1 into code, where an additional 40 errors are introduced.
Assume further that all unit testing will find 30 percent of all errors, integration will find 40 percent of the remaining errors, and validation tests will find 50 percent of the remaining errors. No reviews are conducted. How many errors will be released to the field? **[7]**

## **Question 3**

**a.** What is software quality? Write down the different ways the quality can be viewed. **[5]**

**b.** Write down the difference between prevention costs, appraisal costs and failure costs. **[5]**

> **Study copy:** All three questions are transcribed and solved below.

### Table of Contents
- [Question 1 — CPM vs. PERT & Activity Network Diagram](#question-1)
  - [Q1(a). Difference between CPM and PERT Networks](#q1a-difference-between-cpm-and-pert-networks-4-marks)
  - [Q1(b). Activity Network Diagram](#q1b-activity-network-diagram-6-marks)
- [Question 2 — FTR & Field Error Calculation](#question-2)
  - [Q2(a). FTR and the Difference between Errors, Defects and Bugs](#q2a-ftr-and-the-difference-between-errors-defects-and-bugs-3-marks)
  - [Q2(b). Calculation of Errors Released to the Field](#q2b-calculation-of-errors-released-to-the-field-7-marks)
- [Question 3 — Software Quality & Cost of Quality](#question-3)
  - [Q3(a). Software Quality and Different Quality Perspectives](#q3a-software-quality-and-different-quality-perspectives-5-marks)
  - [Q3(b). Difference between Prevention, Appraisal and Failure Costs](#q3b-difference-between-prevention-appraisal-and-failure-costs-5-marks)

---


------------------------------------------------------------------------
# Question 1

## Q1(a). Difference between CPM and PERT Networks [4 Marks]

**Critical Path Method (CPM)** is a project scheduling technique that uses a single, deterministic duration estimate for each activity. It identifies the critical path—the longest-duration path through the project network—and is commonly used when activity durations are reasonably predictable.

**Program Evaluation and Review Technique (PERT)** is a project scheduling technique designed for projects with uncertain activity durations. It uses three time estimates—optimistic, most likely, and pessimistic—to calculate an expected activity duration.

| Basis | CPM | PERT |
| :--- | :--- | :--- |
| **Full form** | Critical Path Method | Program Evaluation and Review Technique |
| **Time estimates** | One time estimate per activity | Three time estimates per activity |
| **Nature** | Deterministic | Probabilistic |
| **Main emphasis** | Scheduling and time-cost trade-offs | Scheduling under time uncertainty |
| **Typical application** | Construction and repetitive projects | Research and development projects |
| **Traditional orientation** | Activity-oriented | Event-oriented |

**PERT expected-time formula:**

```math
T_E \(= \frac{O + 4M + P}{6}\)
```


Where:
- $O$ = optimistic time
- $M$ = most likely time
- $P$ = pessimistic time

**Conclusion:** CPM is suitable when activity durations can be estimated with reasonable certainty. PERT is useful when activity durations are uncertain and need probabilistic estimation.

---

## Q1(b). Activity Network Diagram [6 Marks]

The given dependencies can be represented using an **Activity-on-Node (AON)** network. Each node represents an activity, and each arrow represents a precedence relationship.

### 1. Activity dependencies

- **T1** and **T2** have no predecessors, so both can start at the beginning.
- **T3** starts after both T1 and T2 finish.
- **T4** starts after both T2 and T3 finish.
- **T5** starts after both T3 and T2 finish.
- **T6** starts after both T3 and T5 finish.
- **T7** starts after both T4 and T6 finish.
- **T8** starts after both T7 and T6 finish.

### 2. Activity network

```mermaid
flowchart TD
    S([Start]) --> T1["T1 — 5 days"]
    S --> T2["T2 — 10 days"]
    T1 --> T3["T3 — 15 days"]
    T2 --> T3
    T2 --> T4["T4 — 16 days"]
    T3 --> T4
    T2 --> T5["T5 — 18 days"]
    T3 --> T5
    T3 --> T6["T6 — 10 days"]
    T5 --> T6
    T4 --> T7["T7 — 13 days"]
    T6 --> T7
    T7 --> T8["T8 — 10 days"]
    T6 --> T8
    T8 --> F([Finish])
```

### 3. Forward pass: earliest start and earliest finish

The forward pass determines the earliest time each activity can start and finish:

$$
\begin{aligned}
EF &= ES + D \\\\
ES &= \max(\text{EF of all immediate predecessors})
\end{aligned}
$$

Here, $ES$ means Earliest Start, $EF$ means Earliest Finish, and $D$ means activity duration. Activities without predecessors start at time $0$.

| Activity | Calculation | ES | EF |
| :--- | :--- | :---: | :---: |
| **T1** | `0 + 5` | 0 | 5 |
| **T2** | `0 + 10` | 0 | 10 |
| **T3** | `max(5, 10) + 15` | 10 | 25 |
| **T4** | `max(10, 25) + 16` | 25 | 41 |
| **T5** | `max(25, 10) + 18` | 25 | 43 |
| **T6** | `max(25, 43) + 10` | 43 | 53 |
| **T7** | `max(41, 53) + 13` | 53 | 66 |
| **T8** | `max(66, 53) + 10` | 66 | 76 |

Therefore, the earliest project completion time is **76 days**.

### 4. Backward pass: latest start and latest finish

The backward pass determines the latest time each activity can start and finish without delaying the project:

$$
\begin{aligned}
LS &= LF - D \\\\
LF &= \min(\text{LS of all immediate successors}) \\\\
\text{Slack} &= LS - ES
\end{aligned}
$$

For the final activity **T8**, $LF = 76$. The calculation then proceeds backwards through the network:

| Activity | ES | EF | LS | LF | Slack |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **T1** | 0 | 5 | 5 | 10 | 5 |
| **T2** | 0 | 10 | 0 | 10 | **0** |
| **T3** | 10 | 25 | 10 | 25 | **0** |
| **T4** | 25 | 41 | 37 | 53 | 12 |
| **T5** | 25 | 43 | 25 | 43 | **0** |
| **T6** | 43 | 53 | 43 | 53 | **0** |
| **T7** | 53 | 66 | 53 | 66 | **0** |
| **T8** | 66 | 76 | 66 | 76 | **0** |

### 5. Critical path and project duration

Activities with zero slack form the critical path:

$$
\begin{aligned}
\text{Critical path} &= T2 \rightarrow T3 \rightarrow T5 \rightarrow T6 \rightarrow T7 \rightarrow T8 \\\\
\text{Project duration} &= 10 + 15 + 18 + 10 + 13 + 10
\end{aligned}
$$

$$
\boxed{\text{Project duration} = 76\text{ days}}
$$

**Final answer:**
- **Critical path:** `T2 -> T3 -> T5 -> T6 -> T7 -> T8`
- **Minimum project completion time:** **76 days**


------------------------------------------------------------------------
# Question 2

## Q2(a). FTR and the Difference between Errors, Defects and Bugs [3 Marks]

**FTR (Formal Technical Review)** is a structured review of a software work product conducted by technical professionals to identify errors, defects, and inconsistencies. It helps verify that the work product meets requirements and applicable standards before it proceeds to the next development stage.

**Difference between error, defect, and bug:**

| Term | Meaning | Example |
| :--- | :--- | :--- |
| **Error** | A human mistake made during requirements, design, coding, or another development activity. | A developer misunderstands a requirement. |
| **Defect** | A flaw in a software work product that may cause it to produce an incorrect result or fail to meet a requirement. | The tax calculation uses 10% instead of the required 15%. |
| **Bug** | An informal term commonly used for a software defect. | The incorrect tax calculation is reported as a bug. |

**Example:** If a developer misunderstands a tax requirement, that is an error. The incorrect calculation logic introduced into the software is a defect, commonly called a bug.

**Conclusion:** An error is a human mistake; a defect is a flaw in a work product; and bug is a commonly used informal term for a software defect.

---

## Q2(b).  Assume that 30 errors have been introduced in the requirements model and that each error will be multiplied by a factor of 3:1 into design, and an additional 20 design errors are introduced. These are then amplified 4:1 into code, where an additional 40 errors are introduced. Assume further that all unit testing will find 30 percent of all errors, integration will find 40 percent of the remaining errors, and validation tests will find 50 percent of the remaining errors. No reviews are conducted. How many errors will be released to the field? **[7]**

### Given information

- Requirements errors = $30$
- Design amplification factor = $3$
- Additional design errors = $20$
- Code amplification factor = $4$
- Additional coding errors = $40$
- Unit testing detects $30\%$ of errors.
- Integration testing detects $40\%$ of the remaining errors.
- Validation testing detects $50\%$ of the remaining errors.
- No reviews are conducted.

### Step 1: Errors in the requirements model

$$
E_R = 30
$$

### Step 2: Errors in the design phase

Each requirements error is amplified by a factor of $3$, and $20$ additional errors are introduced:

$$
\begin{aligned}
E_D &= (E_R \times 3) + 20 \\\\
E_D &= (30 \times 3) + 20 = 110
\end{aligned}
$$

Therefore, design errors = **110**.

### Step 3: Errors in the coding phase

Each design error is amplified by a factor of $4$, and $40$ additional coding errors are introduced:

$$
\begin{aligned}
E_C &= (E_D \times 4) + 40 \\\\
E_C &= (110 \times 4) + 40 = 480
\end{aligned}
$$

Therefore, total errors before testing = **480**.

### Step 4: Errors remaining after unit testing

Unit testing detects $30\%$ of the errors, so $70\%$ remain:

$$
\begin{aligned}
E_1 &= 480 \times (1 - 0.30) \\\\
E_1 &= 480 \times 0.70 = 336
\end{aligned}
$$

### Step 5: Errors remaining after integration testing

Integration testing detects $40\%$ of the remaining errors, so $60\%$ remain:

$$
\begin{aligned}
E_2 &= 336 \times (1 - 0.40) \\\\
E_2 &= 336 \times 0.60 = 201.6
\end{aligned}
$$

### Step 6: Errors remaining after validation testing

Validation testing detects $50\%$ of the remaining errors, so $50\%$ remain:

$$
\begin{aligned}
E_3 &= 201.6 \times (1 - 0.50) \\\\
E_3 &= 201.6 \times 0.50 = 100.8
\end{aligned}
$$

### Step 7: Final answer

$$
E_{\text{field}} = 480 \times 0.70 \times 0.60 \times 0.50
$$

$$
\boxed{E_{\text{field}} = 100.8 \approx 101\text{ errors}}
$$

**Final answer:** Approximately **101 errors** will be released to the field.

> **Important:** Each testing percentage is applied to the errors remaining after the previous testing phase, not to the original $480$ errors.

| Stage | Errors remaining |
| :--- | :---: |
| After coding, before testing | 480 |
| After unit testing | 336 |
| After integration testing | 201.6 |
| After validation testing | 100.8 |
| **Approximate errors released** | **101** |


------------------------------------------------------------------------
# Question 3

## Q3(a). Software Quality and Different Quality Perspectives [5 Marks]

**Software quality** is the degree to which a software product conforms to stated functional and performance requirements, documented development standards, and characteristics expected of professionally developed software.

In simple terms, software quality means that software meets user needs, works correctly, and follows established standards.

### Five perspectives of software quality

**1. Transcendental View**

Quality is viewed as an inherent characteristic of excellence. It may be difficult to define precisely, but it can be recognized through experience.

- **Example:** Software widely regarded as an excellent product.

**2. User View**

Quality is measured by how well software satisfies users' needs and expectations. The software should be fit for its intended use.

- **Example:** A banking application that allows users to transfer money correctly and conveniently.

**3. Manufacturing View**

Quality is measured by how well the software conforms to specified requirements, procedures, and development standards.

- **Example:** Software developed according to its approved Software Requirements Specification (SRS).

**4. Product View**

Quality is evaluated through measurable characteristics of the software product, such as reliability, maintainability, and performance.

- **Example:** An application with high reliability and a fast response time.

**5. Value-Based View**

Quality is evaluated in relation to the cost and value provided by the software. It considers whether the quality offered is worth the resources spent.

- **Example:** Software that provides the required functionality and reliability at a reasonable price.

| Perspective | Main focus |
| :--- | :--- |
| **Transcendental** | Excellence |
| **User** | User satisfaction and fitness for use |
| **Manufacturing** | Conformance to specifications |
| **Product** | Measurable product characteristics |
| **Value-Based** | Quality in relation to cost |

**Conclusion:** Software quality can be viewed through excellence, user satisfaction, conformance to specifications, measurable product characteristics, and value for money.

---

## Q3(b). Difference between Prevention, Appraisal and Failure Costs [5 Marks]

These categories are part of the **Cost of Quality (CoQ)** model.

### 1. Prevention Costs

Prevention costs are expenses incurred to prevent defects from being introduced into software.

**Examples:**
- Developer training
- Quality planning
- Requirements analysis
- Process improvement
- Establishing coding standards
- Proper software design practices

**Main purpose:** Prevent defects before they occur.

### 2. Appraisal Costs

Appraisal costs are expenses incurred to evaluate software and detect defects through inspection, testing, and other quality assessment activities.

**Examples:**
- Software testing
- Code inspection
- Formal Technical Reviews (FTR)
- Software quality audits
- Testing tools and equipment

**Main purpose:** Detect defects before software delivery.

### 3. Failure Costs

Failure costs are expenses caused by software defects or failure to meet quality requirements. They are divided into two categories:

**A. Internal Failure Costs**

These costs occur when defects are detected before the software is delivered to customers.

**Examples:**
- Debugging
- Code correction
- Rework
- Retesting
- Replacing defective components

**B. External Failure Costs**

These costs occur when defects are detected after the software has been delivered to customers.

**Examples:**
- Customer support expenses
- Software patches and maintenance
- Warranty costs
- Customer compensation
- Loss of reputation and customers

### Comparison table

| Basis | Prevention Costs | Appraisal Costs | Failure Costs |
| :--- | :--- | :--- | :--- |
| **Meaning** | Costs to prevent defects | Costs to evaluate and detect defects | Costs resulting from defects |
| **Purpose** | Avoid defects | Find defects | Correct or manage defects |
| **Typical timing** | During process planning and development | During reviews and testing | Before or after delivery |
| **Examples** | Training, quality planning | Testing, inspection, FTR | Debugging, rework, support |
| **Categories** | Prevention activities | Evaluation activities | Internal and external failures |

### Cost of Quality relationship

$$
\text{CoQ} = \text{Prevention Costs} + \text{Appraisal Costs} + \text{Failure Costs}
$$

- **Cost of Conformance:** Prevention + Appraisal
- **Cost of Non-Conformance:** Failure costs (internal + external)

**Conclusion:** Prevention costs help avoid defects, appraisal costs help identify defects, and failure costs arise when defects occur. Effective prevention and early detection can reduce the overall cost of software quality.

------------------------------------------------------------------------

