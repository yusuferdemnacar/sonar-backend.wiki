**📅 Date:** 09.03.2023

**⏰ Time:** 11.00 - 11.45

**📍 Location:** Uskudarli's Room

# Agenda

1. Going over the redesign of the database systems
    1. Discussing if it is feasible

# Discussion
We decided to keep everything other than user authentication in the neo4j database. This prevents duplicate data across different databases. This also prevents different representations of the same object.

We also decided to move the catalog base and extension representations to the neo4j database. To implement this per user, we also add a user representation as well.

# Action Items
|No|Action|Asignee|Deadline|
|:---:|:---:|:---:|:---:|
|1|Implementing frontend fixes| Emre | 16.02.2023 |
|2|Implemening backend design changes | Yusuf & Emre| 16.02.2023 |