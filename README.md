# Knowledge Representation: Facts and Rules (Assignment 4)

## Student Information
Name: Seline Atieno Ochieng  
Registration Number: 668853  
Course: APT3020B  

---

## Project Description

This notebook demonstrates **knowledge representation** using **facts** (structured triples) and **rules**, and applies **forward chaining** to infer new knowledge.  

Knowledge representation allows computers to reason about structured knowledge instead of just storing raw text.

---

## How the Notebook Works

1. Facts are represented as `(subject, relation, object)`  
2. Rules define logical relationships and infer new facts  
3. Forward chaining repeatedly applies rules until no new facts are derived  
4. Queries extract specific knowledge from the knowledge base (e.g., ancestors of a person)

---

## Originality Change

A small logical change was made to ensure originality:  

- Added a new fact: `("emma", "parent_of", "noah")`  
- This allows the system to infer additional ancestor and child relationships for Noah.

---

## Output Example

**All inferred facts:**

('ali', 'ancestor_of', 'zara')
('ali', 'child_of', 'mary')
('ali', 'parent_of', 'zara')
('emma', 'ancestor_of', 'noah')
('emma', 'child_of', '???') # if inferred
('john', 'ancestor_of', 'ali')
('john', 'ancestor_of', 'noah')
...


**Query result (ancestors of Noah):**



('ali', 'ancestor_of', 'noah')
('emma', 'ancestor_of', 'noah')
('john', 'ancestor_of', 'noah')
('mary', 'ancestor_of', 'noah')


---

## Repository Structure



knowledge-representation-assignment/
├── knowledge_representation.ipynb
└── README.md


---

## Tools Used

- Python 3  
- Jupyter Notebook  
- VS Code  
- GitHub  

---

## Author

Seline Atieno Ochieng  
Registration Number: 668853