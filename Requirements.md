# Glossary
- Catalog Base: Catalog is a user-selected set of authors, papers, and journal metadata. Users create catalogs corresponding to specific research interests, upon which various functionalities (such as network analysis) can be performed.
- Catalog Extension: Catalog extension is a set of authors, papers, and journals that are not included in a Catalog Base but can be derived from them via options.
- Catalog: The total of a catalog base and its catalog extension.
- Search Engine: A view where a User can search authors and papers by a keyword.
- Paper Node: A node that keeps the metadata of a paper.
- Author Node: A node that keeps the metadata of an author.
- Citation Edge: A directed edge from a paper to a paper that it cited.
- Authorship Edge: A directed edge from an author node to a paper node that describes a paper they wrote.
- Build Engine: A process/system which builds a graph from a catalog and its catalog extension.
- Inbound Citation Count: The number of papers that cited a paper.
- Outbound Citation Count: The number of papers that a paper cited.
- Author Citation Count: The total number of citations that an author's papers have.
- Graph: Graph is a data structure where the nodes are either paper nodes or author nodes, and the edges are either citation edges or authorship edges.
- Analyze Engine: A tool that derives specific statistics and information from the Graph.
# Requirements
1. Functional Requirements
    1. User Requirements
        1. Managing Account
            1. Users shall be able to signup via email, username, and password
            1. Users shall be able to log in to their account using email and password
            1. Users shall be able to log out of their account
            1. Users shall be able to delete their account
        1. Searching
            1. Paper Search
                1. Users shall be able to search papers with a keyword
                1. Users shall be able to filter the paper search results by publishing date
                1. Users shall be able to filter the paper search result by inbound citation count
                1. Users shall be able to filter the paper search result by outbound citation count
                1. Users shall be able to filter the paper search results by field of study
                1. Users shall be able to sort the paper search results by publishing date
                1. Users shall be able to sort the paper search results by inbound citation count
                1. Users shall be able to sort the paper search results by outbound citation count
            1. Author Search
                1. Users shall be able to search authors with a keyword
                1. Users shall be able to filter authors by paper count
                1. Users shall be able to filter authors by h-index
                1. Users shall be able to filter authors by author citation count
                1. Users shall be able to sort the authors by paper count
                1. Users shall be able to sort the authors by h-index
                1. Users shall be able to sort the authors by author citation count
        1. Managing Catalogs
            1. Catalog Base
                1. Users shall be able to create a catalog base
                1. Users shall be able to add papers to a catalog base
                1. Users shall be able to remove papers from a catalog base
                1. Registered users shall be able to save a catalog base for later use
                1. Registered users shall be able to delete a catalog base
            1. Catalog Extension
                1. Users shall be able to add all papers written by the authors in a catalog base to its catalog extension
                1. Users shall be able to add all papers that cited the papers in a catalog base to its catalog extension
                1. Users shall be able to add all papers that are cited by the papers in a catalog base to its catalog extension
                1. Users shall be able to remove papers from a catalog extension
                1. Users shall be able to move papers from a catalog extension to its catalog base
                1. Registered users shall be able to save a catalog extension for later use
                1. Registered users shall be able to delete a catalog extension
        1. Using Graphs
            1. Users shall be able to build a graph of a catalog
            1. Users shall be able to view a graph
            1. Users shall be able to analyze a graph
        1. Viewing Graphs
            1. Users shall be able to filter the type of nodes visible
            1. Users shall be able to filter the type of edges visible
        1. Analyzing Graphs
            1. Users shall be able to calculate graph measures of the graph
            1. Users shall be able to calculate graph measures of a particular node in the graph
    1. System Requirements
        1. The system shall delete the graph from the graph database after the analysis session is over 
1. Non-Functional Requirements
    1. Availability
        1. The application shall be available as a website browsable by a web browser
        1. The application shall be dockerized
        1. The application shall be deployable to a configurable server
        1. The application shall support the English characters
    1. Reliability
        1. The application shall always run if not intentionally shut down
        1. The application shall be scalable if needed