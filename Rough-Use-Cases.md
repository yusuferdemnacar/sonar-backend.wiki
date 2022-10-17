# Use Case 1
* User: Emily Heartvine
* Occupation: Post-doc chemistry researcher
* Context: Emily is new in the biochemistry field for their post-doc and wants to have a broad grasp on the current situation in the biochemistry field.
* Goal: To have a look at the most influential research and researchers of the past 10 years related to the biochemistry field.
* Outcome: A list of papers with citation count (or some other metric) higher than a certain threshold, and a list of researchers with an h-index (or some other metric) higher than a certain threshold.
***
**All scenarios include a time range filter.**
* Scenario 1.1: The user selects the biochemistry field from the research field, determines the minimum and maximum citation counts from the paper filter, determines the minimum and maximum h-index from the author filter, and hits search. A list of papers and a list of authors that satisfy the filters come up. Only the papers in biochemistry. This satisfies the goal but does not include papers or authors from other fields that influence biochemistry.
* Scenario 1.2: The user searches the "biochemistry" keyword, and the papers that are related to the keyword are ranked depending on their field, influence (some metrics), etc., and a list of the highest ranked papers come up. Similarly, the authors that are related to the keyword are ranked depending on their field, influence (some metrics), etc., and a list of the highest-ranked authors come up. Papers that are not in the field of biochemistry but are very influential in it will come up. This may be the most useful as it includes papers and authors from other fields, however.
* Scenario 1.3: The user searches the "biochemistry" keyword and the papers that include the search query in their title, abstract and etc. come up. This result is not that compatible with the goal of the user.
# Use Case 2
* User: Norman Osborn
* Occupation: Investment fund director tech/research company
* Context: A team of researchers in the company comes up to the investment fund department with a project proposal in the edge computing field. The director wants to have an idea about how the field is progressing in recent years and if the field has a promising future.
* Goal: To see how the number of papers, authors, and citations (in the field and between outside fields) changes over time in the edge computing field.
***
* Scenario 2.1: The user selects or searches the field "edge computing" and selects the statistic that they want to analyze. For example number of papers published in this field each year.
* Scenario 2.2: The user selects the researchers that came up with the project, the papers, and the authors, builds a graph from them and runs the analysis engine to see the relationship between those researchers and the field. An example may be a group of biologists who want to work on edge computing.
[Useful Link](https://dl.acm.org/doi/pdf/10.1145/1217299.1217301?casa_token=2D5oL8PYU7UAAAAA:tFeXtNztDRECUJkdU2tzPS46hJYSBjuWIKEkOF4BW5JYCdF9gjxY8zoCGnuJpvQG4OzM2u1qj3Vmqw)
# Use Case 3
* User: Sheldon Cooper
* Occupation: Recently graduated physics student
* Context: They graduated recently and they are looking for some hot topics in physics to choose their master's program.
* Goal: To see the trending subfields in physics in a visual manner.
***
* Scenario 3.1: The user selects physics and encounters the pre-built graph of physics which looks like a giant graph with lots of nodes representing the subfields of the field. Each node may be colored by an algorithm that assigns a score to a field (popularity or some other metric).
# Use Case 4
* User: Barbara Aslan
* Occupation: Professor of Biology
* Context: The professor is considering recruiting a researcher for their lab and they want to get academic information about the people they will recruit.
* Goal: To see the people that this person worked with, the papers that they wrote, the papers they referenced, and the papers and authors that referenced them.
***
* Scenario 4.1: The user searches for the candidate, lists of papers of the candidate, papers they referenced, co-authors of them, and authors who cited them come up.
# Use Case 5
* User: Prof. Allen Turning
* Occupation: Professor in CS
* Context: The professor wants to see peers in their field.
* Goal: To see the authors by filtering them and citations in a specific field and the connectivity between the pairs.
***
* Scenario 5.1: The user selects or searches the field "Computer Networks" and selects the statistic that they want to analyze. For example, authors that have the best relationship, clusters, etc.
* Scenario 5.2: The user selects or searches the field "Computer Networks" and a visualized graph of the authors with some metrics comes up.