# **Moodle PDF Parser Documentation**

## **Overview**

This Python parser extracts **assessment information** from the **first page of Moodle PDFs**, including:

- **Subject name**
- **Assignment name**
- **Weightage (%)**
- **Due date**

It is robust enough to handle multiple formats commonly used in Moodle unit outlines.

------

## **1. How the Parser Works**

The parser follows these **steps**:

### **Step 1: Read PDF First Page**

```python
with pdfplumber.open(pdf_path) as pdf:
    text = pdf.pages[0].extract_text()
lines = [line.strip() for line in text.split("\n") if line.strip()]
```

- Only the **first page** is read because assignment info is usually at the top.
- Lines are **split by newline** and stripped of whitespace.

------

### **Step 2: Extract Subject Name**

```python
for line in lines[:10]:
    m = re.match(r"([A-Z]{3}\s?\d{3})\s*[–-]?\s*(.+)", line)
    if m:
        return f"{m.group(1).replace(' ','')} {m.group(2).strip()}"
return "Unknown Subject"
```

- Looks for **course code + name** in the first 10 lines.

- Regex matches:

  ```python
  [A-Z]{3}\s?\d{3} -> course code like ICT202, DEN301
  .+               -> course name
  ```

- **Example:**

  ```python
  ICT202 Cyber Security -> ICT202 Cyber Security
  DEN301 – Virtual Systems and Services -> DEN301 Virtual Systems and Services
  ```

------

### **Step 3: Parse Assignments**

The main parsing function is `parse_assignments(lines)`:

#### **3.1 Detect Main Assignment**

```python
if any(k in line.lower() for k in ["group assessment", "individual assessment", "practical assessment", "case study analysis"]):
    current_assignment = line
```

- Detects lines containing keywords that indicate **main assignment**.

- **Examples:**

  ```python
  Individual practical assessment
  Group Assessment
  Case Study Analysis 1
  ```

------

#### **3.2 Detect Weight / Value**

```python
w = re.search(r"(weight|value|weightage)\s*[:\-]?\s*(\d+)%?", line, re.I)
if w:
    current_weight = w.group(2)
```

- Looks for **weight lines**:

  - `Weight: 20%`
  - `Value: 40%`
  - `Weightage - 18%`

- Extracts the **number** only.

- **Example:**

  ```python
  Weight: 20% → 20
  Value: 40% → 40
  ```

------

#### **3.3 Detect Due Date**

```python
d = re.search(r"(due date|deadline)\s*[:\-]?\s*(.*)", line, re.I)
if d:
    date_only = re.search(r"\d{1,2}\s+\w+\s+\d{4}", d.group(2))
    current_due = date_only.group(0) if date_only else d.group(2).strip()
```

- Finds lines containing **due dates**:

  - `Deadline: 20 March 2026`
  - `Due Date: Sunday 11 Jan 2026 - 23:59`

- Extracts only the **date portion**.

- **Example:**

  ```python
  Due Date: Sunday 11 Jan 2026 - 23:59 → 11 Jan 2026
  Deadline: 20 March 2026 → 20 March 2026
  ```

------

#### **3.4 Detect Subtasks / Components**

```python
sub = re.match(r"(.+?)\s*[-:|]\s*(\d+)%?\s*(?:\|?\s*(?:due[:\-]?\s*)?(.*))?", line)
```

- Matches **subtasks** like:
  - `Report - 18% | Due: 5 Feb 2026`
  - `Presentation - 10% | Due: 25 Feb 2026`
- Extracted groups:
  1. **Subtask name** (`Report`, `Presentation`)
  2. **Weight** (`18`, `10`)
  3. **Optional due date** (`5 Feb 2026`, `25 Feb 2026`)

**Example Parsing:**

```python
Line: Report - 18% | Due: 5 Feb 2026
assignment: Group Assessment (Report)
weight: 18
due_date: 5 Feb 2026
```

------

#### **3.5 Handle Assignments Without Subtasks**

- If no subtasks are detected, the parser **uses the main assignment** with `Value`/`Weight` and `Due Date`.
- Ensures **every assignment has a weight and due date** (or `—` if missing).

------

### **Step 4: Assemble Final Data**

```python
for r in assignments:
    r["subject"] = subject
```

- Adds **subject name** to each assignment/subtask.
- Returns a **list of dictionaries** with:

| subject                             | assignment                                                   | weight | due_date      |
| ----------------------------------- | ------------------------------------------------------------ | ------ | ------------- |
| ICT202 Cyber Security               | Group Assessment (Report)                                    | 18     | 5 Feb 2026    |
| ICT202 Cyber Security               | Group Assessment (Presentation)                              | 10     | 25 Feb 2026   |
| ICT202 Cyber Security               | Group Assessment (Group Survey)                              | 2      | 15 March 2026 |
| DEN 201 Enterprise Architecture     | Individual Assessment                                        | 20     | 20 March 2026 |
| DEN301 Virtual Systems and Services | Individual practical assessment (Assessment type: Individual assignment) | 40     | 11 Jan 2026   |





**Weighted Shortest Job First (WSJF)**

- Used in Agile/Scrum/SAFe for backlog prioritization.

- Formula:

  ![image-20260117182323501](/home/lastvirus/.config/Typora/typora-user-images/image-20260117182323501.png)

  - Business Value → weight of assignment
  - Time to Complete → days until due date

- Similar Formula:

​	![image-20260117182140784](/home/lastvirus/.config/Typora/typora-user-images/image-20260117182140784.png)

​	Those two factors, wf (weight factor) and df (deadline factor), are **tunable parameters** that let you balance **importance vs urgency**.

| Factor  | What it does                                          | Example                                                      |
| ------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| **w_f** | Emphasizes the assignment’s **importance**            | w_f = 2 → weight counts twice as much                        |
| **d_f** | Emphasizes **urgency** (sooner due = higher priority) | d_f = 50 → due soon assignments can overtake high-weight but later-due tasks |