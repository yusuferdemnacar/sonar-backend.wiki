# Elsevier Article Metadata

- **API Key Status**
    - For free usage, API Key can be easily obtained.
    - Full API access is only granted to clients that run within the networks of organizations that have subscriptions to the corresponding Elsevier product
- **Content**
    - Citation data and abstracts from virtually all relevant scholarly journals, as indexed by [Scopus](https://www.scopus.com/), Elsevier’s citation database.
    
    - Research metrics are available on [SciVal](https://www.scival.com/), Elsevier’s platform for research performance benchmarking.
    - Engineering resources are available in [Engineering Village](https://www.engineeringvillage.com/).
    - Curated abstracts, indices, and other metadata indexed by [Embase](https://www.embase.com/), Elsevier’s biomedical abstract and indexing database.
- **Use Case**
    - Academic Research
        - Research is for non-commercial, academic purposes only - no commercial, government, or funding body access is permitted.
        - This Use Case does not allow:
            - “Display of Scopus data on a website or in any other public forum outside of the output format of the scholarly published work.”
- **Scopus Search API**
    - [https://api.elsevier.com/content/search/scopus](https://api.elsevier.com/content/search/scopus) - GET
    - Documentation: [https://dev.elsevier.com/documentation/SCOPUSSearchAPI.wadl](https://dev.elsevier.com/documentation/SCOPUSSearchAPI.wadl)
    - API List for Academic Research Use Case: [https://dev.elsevier.com/academic_research_scopus.html](https://dev.elsevier.com/academic_research_scopus.html)
    - This represents a search against the SCOPUS cluster, which contains SCOPUS abstracts. Scopus is the largest abstract and citation database of research literature and quality web sources. Updated daily, Scopus covers **50 million abstracts of over 20,500 peer-reviewed titles from more than 5,000 publishers**. This search resource allows for the submission of Boolean queries into the Scopus index, retrieving relevant result metadata in user-specific text formats.
    - Rate Limits: [https://dev.elsevier.com/api_key_settings.html](https://dev.elsevier.com/api_key_settings.html)
    - Search Guide: [https://dev.elsevier.com/sc_search_tips.html](https://dev.elsevier.com/sc_search_tips.html)
    - This XML file does not appear to have any style information associated with it. The document tree is shown below.
    - *status*: 200
        - response: [https://dev.elsevier.com/payloads/search/scopusSearchResp.xml](https://dev.elsevier.com/payloads/search/scopusSearchResp.xml)
    - Benefits:
        - Labeling as
            - **BIOC** - Biochemistry, Genetics, and Molecular Biology
            - **COMP** - Computer Science
            - **IMMU** - Immunology and Microbiology …
            - in total 27

# PLoS (Public Library of Science) API

- **API Key Status**
    - API Key is required.
    - [PLOS Journals account](http://register.plos.org/ambra-registration/register.action) is needed.
    - For [registration](https://api.plos.org/registration/)
- **Content**
    - The entire PLOS corpus of research articles is regularly indexed on PLOS servers running [Apache Solr](http://lucene.apache.org/solr/). PLOS provides programmatic access to the Solr API via the **[http://api.plos.org/search](http://api.plos.org/search)** endpoint. Documentation for Solr queries can be found [here](https://cwiki.apache.org/confluence/display/solr/The+Standard+Query+Parser). The PLOS endpoint uses “search” instead of the “select” used in the Solr documentation and requires an API key to identify API users.
    - `Ex: [http://api.plos.org/search?q=id:"10.1371/journal.pone.0169045"&api_key=1234567](http://api.plos.org/search?q=id:%2210.1371/journal.pone.0169045%22)`
    - [https://api.plos.org/solr/examples/](https://api.plos.org/solr/examples/)
    - Response:
    
    ```
    http://api.plos.org/search?q=title:"Drosophila" AND body:"RNA"
    "id":"10.1371/journal.pone.0188133",
            "journal":"PLOS ONE",
            "eissn":"1932-6203",
            "publication_date":"2017-11-15T00:00:00Z",
            "article_type":"Research Article",
            "author_display":["Julianna Bozler",
              "Balint Z. Kacsoh",
              "Giovanni Bosco"],
            "abstract":...,
            "title_display"...:,
            "score":},
    
    For detailed data of article:
    article categories
    title group
    contrib group and affiliations
    publication history
    references
    
    Example: http://journals.plos.org/plosone/article/file?id=
    10.1371/journal.pone.0188133&type=manuscript
    ```
    
- **Use Case**
    - Developers are welcome to make use of the data returned from the PLOS Search API and we ask that you indicate that the data originate from PLOS. If you wish to brand your work to PLOS, you will need to ask us to evaluate the usefulness and technical capability of your application prior to receiving a PLOS logo which you may then display on the application. [API display policy](http://api.plos.org/api-display-policy/)
- **Rate Limits**:
    - 7200 requests a day,
    - 300 per hour,
    - 10 per minute,
    - and allow 5 seconds for your search to return results.
    - limits API users to no more than five concurrent connections from a single IP address.
- **Pros**
    - Effective rate limit
    - Specific and full data of a paper (easy to extract full paper body)
- **Cons**
    - Outdated documentation
    - Hard to retrieve connections between papers, journals, and authors
    - Plos does not provide which papers a paper cites

# IEEE Xplore Metadata Search API

- **API Key Status**
    - API key needed
    - [Registration](https://developer.ieee.org/member/register) needed
    - An API key can be requested after account creation by specifying what will you do with the data (short description of the application)
- **Rate Limits**
    - 10 calls per second
    - 200 calls per day
    - Seems to be possible to increase the rate limits by contacting IEEE
- **Content**
    - Metadata records including abstracts for more than 5 million documents in IEEE Xplore including Journals, Conference Proceedings, Books, Courses, and Standards.
- **Use Case**
    - One of the example use cases listed on the  [API Use Case Examples](https://developer.ieee.org/docs/read/IEEE_Xplore_Metadata_API_Overview) page is very similar to ours
    - **API Use Case 2**
        
        > We need to develop a new clustering graph allowing better visualizations of scientists working in humanities, economics, and management. We want to create an analytical tool linking different researchers in these domains, so as to avoid biased representations one can have using only Scientific Browsers, especially favoring citations count over similar topic relevance. To achieve this project, we will focus on the way each author quotes other scientists in his papers in order to extract his opinion relative to the authors he quotes. That is why we would need data and metadata from scientific browsers like yours.
        > 
- **Data Fields Returned**
    
    
    | --- | --- |
    
- Pros
    - Not that bad rate limits
    - Journal and conference papers have associated keywords
- Cons
    - IEEE has another API called Open Access API but the documentation is nonexistent
    - It seems that IEEE does not provide which papers a paper cites

# Springer Nature API

**Springer Nature Meta API**

[Swagger](https://dev.springernature.com/documentation)

Provides new versioned metadata for 14 million online documents

[https://api.springernature.com/metadata/pam/doi/10.1007/s11276-008-0131-4?api_key=8473c811d305d9bca6636e62d6d0b1cb](https://api.springernature.com/metadata/pam/doi/10.1007/s11276-008-0131-4?api_key=8473c811d305d9bca6636e62d6d0b1cb)

[https://api.springernature.com/meta/v2/pam?q=doi:10.1007/978-3-319-07410-8_4&api_key=8473c811d305d9bca6636e62d6d0b1cb](https://api.springernature.com/meta/v2/pam?q=doi:10.1007/978-3-319-07410-8_4&api_key=8473c811d305d9bca6636e62d6d0b1cb)

[https://api.springernature.com/meta/v2/jats?q=doi:10.1007/s11276-008-0131-4&api_key=8473c811d305d9bca6636e62d6d0b1cb](https://api.springernature.com/meta/v2/jats?q=doi:10.1007/s11276-008-0131-4&api_key=8473c811d305d9bca6636e62d6d0b1cb)

[http://api.springernature.com/metadata/pam?q=keyword:onlinear&api_key=8473c811d305d9bca6636e62d6d0b1cb](http://api.springernature.com/metadata/pam?q=keyword:onlinear&api_key=8473c811d305d9bca6636e62d6d0b1cb)

### Example Response

<details>
<summary>JSON Response</summary>

```json
{
  "apiMessage": "This JSON was provided by Springer Nature",
  "query": "doi:10.1007/978-3-319-07410-8_4",
  "apiKey": "8473c811d305d9bca6636e62d6d0b1cb",
  "result": [
    {
      "total": 1,
      "start": 1,
      "pageLength": 10,
      "recordsDisplayed": 1
    }
  ],
  "records": [
    {
      "jsonld": {
        "@context": "https://springernature.github.io/scigraph/jsonld/sgcontext.json",
        "about": [
          {
            "id": "http://purl.org/au-research/vocabulary/anzsrc-for/2008/11",
            "inDefinedTermSet": "http://purl.org/au-research/vocabulary/anzsrc-for/2008/",
            "name": "Medical and Health Sciences",
            "type": "DefinedTerm"
          },
          {
            "id": "http://purl.org/au-research/vocabulary/anzsrc-for/2008/1102",
            "inDefinedTermSet": "http://purl.org/au-research/vocabulary/anzsrc-for/2008/",
            "name": "Cardiorespiratory Medicine and Haematology",
            "type": "DefinedTerm"
          }
        ],
        "author": [
          {
            "affiliation": {
              "alternateName": "Department of Health Sciences, University of Milano-Bicocca, Milan, Italy",
              "id": "http://www.grid.ac/institutes/grid.7563.7",
              "name": [
                "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy",
                "Department of Health Sciences, University of Milano-Bicocca, Milan, Italy"
              ],
              "type": "Organization"
            },
            "familyName": "Parati",
            "givenName": "Gianfranco",
            "id": "sg:person.0762621752.57",
            "sameAs": [
              "https://app.dimensions.ai/discover/publication?and_facet_researcher=ur.0762621752.57"
            ],
            "type": "Person"
          },
          {
            "affiliation": {
              "alternateName": "Department of Health Sciences, University of Milano-Bicocca, Milan, Italy",
              "id": "http://www.grid.ac/institutes/grid.7563.7",
              "name": [
                "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy",
                "Department of Health Sciences, University of Milano-Bicocca, Milan, Italy"
              ],
              "type": "Organization"
            },
            "familyName": "Ochoa",
            "givenName": "Juan Eugenio",
            "id": "sg:person.01142531627.55",
            "sameAs": [
              "https://app.dimensions.ai/discover/publication?and_facet_researcher=ur.01142531627.55"
            ],
            "type": "Person"
          },
          {
            "affiliation": {
              "alternateName": "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy",
              "id": "http://www.grid.ac/institutes/grid.418224.9",
              "name": [
                "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy"
              ],
              "type": "Organization"
            },
            "familyName": "Lombardi",
            "givenName": "Carolina",
            "id": "sg:person.01141017212.44",
            "sameAs": [
              "https://app.dimensions.ai/discover/publication?and_facet_researcher=ur.01141017212.44"
            ],
            "type": "Person"
          },
          {
            "affiliation": {
              "alternateName": "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy",
              "id": "http://www.grid.ac/institutes/grid.418224.9",
              "name": [
                "Department of Cardiovascular, Neural and Metabolic Sciences, S. Luca Hospital, IRCCS Istituto Auxologico Italiano, Piazza Brescia, 20, 20149, Milan, Italy"
              ],
              "type": "Organization"
            },
            "familyName": "Bilo",
            "givenName": "Grzegorz",
            "id": "sg:person.0770205765.87",
            "sameAs": [
              "https://app.dimensions.ai/discover/publication?and_facet_researcher=ur.0770205765.87"
            ],
            "type": "Person"
          }
        ],
        "datePublished": "2014-10-09",
        "datePublishedReg": "2014-10-09",
        "description": "The alerting reaction associated with the doctor’s visit or more in general with the situation of being in a medical environment causes important interference with blood pressure (BP) measurement in the clinical setting, possibly leading to misclassification of BP levels [1]. Indeed, more than 30 % of subjects who present an acute elevation of BP levels in the doctor’s office (white-coat effect, WCE) may be diagnosed as having white-coat hypertension (WCH, or isolated office hypertension, i.e., the condition characterized by persistently elevated office BP levels and normal ambulatory and/or home BP levels). In recognition of this, current hypertension guidelines have included the suspicion of WCH among the clinical indications for performing out-of-office BP monitoring [2, 3]. However, since performing ambulatory BP monitoring in all subjects who present with elevation in BP levels in the medical office is not always feasible, several studies have been conducted in the attempt to identify clinical and demographic factors that could help the practicing physician to suspect WCH and thus to reasonably proceed with performance ambulatory BP monitoring. However, no clear evidence has been so far provided regarding the clinical features that should be considered in order to raise this suspicion. The first pioneering studies implementing continuous intra-arterial BP recordings indicated that the magnitude of the WCE during a physician visit is largely variable among different subjects, which makes it hardly predictable in the individual patient [1]. Moreover, this interindividual variability in the magnitude of the WCE was not entirely explained by differences in clinical or demographic patients’characteristics (i.e., age, sex, 24-h BP levels) nor by the degree of spontaneous 24-h BP variability [1]. Inconclusive have also been the results of studies exploring the role of other potential predictors for WCE and WCH, such as the pressor response to physical and mental laboratory stress, psychobehavioral factors, or physical activity.",
        "genre": "chapter",
        "id": "sg:pub.10.1007/978-3-319-07410-8_4",
        "isAccessibleForFree": false,
        "isPartOf": {
          "isbn": [
            "978-3-319-07409-2",
            "978-3-319-07410-8"
          ],
          "name": "White Coat Hypertension",
          "type": "Book"
        },
        "keywords": [
          "white coat hypertension",
          "ambulatory BP monitoring",
          "BP levels",
          "BP monitoring",
          "current hypertension guidelines",
          "office BP monitoring",
          "blood pressure measurements",
          "hypertension guidelines",
          "pressor response",
          "physician visits",
          "alerting reaction",
          "acute elevation",
          "clinical features",
          "BP recordings",
          "BP variability",
          "predictive factors",
          "clinical indications",
          "doctor visits",
          "individual patients",
          "physical activity",
          "psychobehavioral factors",
          "clinical setting",
          "interindividual variability",
          "medical offices",
          "potential predictors",
          "doctor's office",
          "laboratory stress",
          "visits",
          "hypertension",
          "demographic factors",
          "suspicion",
          "subjects",
          "pressure measurements",
          "WCH",
          "elevation",
          "first pioneering studies",
          "medical environment",
          "patients",
          "factors",
          "levels",
          "physicians",
          "results of studies",
          "study",
          "clear evidence",
          "predictors",
          "indications",
          "monitoring",
          "guidelines",
          "recordings",
          "setting",
          "response",
          "evidence",
          "misclassification",
          "differences",
          "activity",
          "WCE",
          "office",
          "different subjects",
          "role",
          "variability",
          "pioneering study",
          "stress",
          "important interference",
          "degree",
          "features",
          "results",
          "recognition",
          "magnitude",
          "attempt",
          "reaction",
          "measurements",
          "situation",
          "interference",
          "order",
          "environment"
        ],
        "name": "Predictive Factors for White-Coat Hypertension",
        "pagination": "61-78",
        "productId": [
          {
            "name": "dimensions_id",
            "type": "PropertyValue",
            "value": [
              "pub.1012501178"
            ]
          },
          {
            "name": "doi",
            "type": "PropertyValue",
            "value": [
              "10.1007/978-3-319-07410-8_4"
            ]
          }
        ],
        "publisher": {
          "name": "Springer Nature",
          "type": "Organisation"
        },
        "sameAs": [
          "https://doi.org/10.1007/978-3-319-07410-8_4",
          "https://app.dimensions.ai/details/publication/pub.1012501178"
        ],
        "sdDataset": "chapters",
        "sdDatePublished": "2022-09-02T16:17",
        "sdLicense": "https://scigraph.springernature.com/explorer/license/",
        "sdPublisher": {
          "name": "Springer Nature - SN SciGraph project",
          "type": "Organization"
        },
        "sdSource": "s3://com-springernature-scigraph/baseset/20220902/entities/gbq_results/chapter/chapter_466.jsonl",
        "type": "Chapter",
        "url": "https://doi.org/10.1007/978-3-319-07410-8_4"
      },
      "uri": "http://scigraph.springernature.com/pub.10.1007/978-3-319-07410-8_4"
    }
  ],
  "facets": [
    {
      "name": "subject",
      "values": [
        {
          "value": "Cardiology",
          "count": "1"
        },
        {
          "value": "Diabetes",
          "count": "1"
        },
        {
          "value": "Medicine & Public Health",
          "count": "1"
        }
      ]
    },
    {
      "name": "keyword",
      "values": []
    },
    {
      "name": "pub",
      "values": [
        {
          "value": "White Coat Hypertension",
          "count": "1"
        }
      ]
    },
    {
      "name": "year",
      "values": [
        {
          "value": "2015",
          "count": "1"
        }
      ]
    },
    {
      "name": "country",
      "values": [
        {
          "value": "Italy",
          "count": "1"
        }
      ]
    },
    {
      "name": "type",
      "values": [
        {
          "value": "Book",
          "count": "1"
        }
      ]
    }
  ]
}
```

</details>

**Springer Nature SciGraph**

SciGraph is the Springer Nature Linked Data platform that collates information from across the research landscape, i.e. the things, documents, people, places, and relations of importance to the science and scholarly domain.

[https://scigraph.springernature.com/explorer/about/](https://scigraph.springernature.com/explorer/about/)

[https://api.springernature.com/meta/v2/jats?q=doi:10.1007/s11276-008-0131-4&api_key=8473c811d305d9bca6636e62d6d0b1cb](https://api.springernature.com/meta/v2/jats?q=doi:10.1007/s11276-008-0131-4&api_key=8473c811d305d9bca6636e62d6d0b1cb)

### Example Response
<details>
<summary>JSON Response</summary>
```json
[
  {
    "@context": "https://springernature.github.io/scigraph/jsonld/sgcontext.json", 
    "author": [
      {
        "familyName": "Hall", 
        "givenName": "Shannon", 
        "type": "Person"
      }
    ], 
    "datePublished": "2022-08-29", 
    "datePublishedReg": "2022-08-29", 
    "description": "Report heralds what\u2019s to come from the landmark observatory, which is set to explore 76 worlds during its first year.", 
    "genre": "article", 
    "id": "sg:pub.10.1038/d41586-022-02350-2", 
    "isAccessibleForFree": false, 
    "isPartOf": [
      {
        "id": "sg:journal.1018957", 
        "issn": [
          "0028-0836", 
          "1476-4687"
        ], 
        "name": "Nature", 
        "publisher": "Springer Nature", 
        "type": "Periodical"
      }
    ], 
    "keywords": [
      "exoplanets", 
      "Observatory", 
      "alien life", 
      "first time", 
      "time", 
      "world", 
      "CO2", 
      "first year", 
      "life", 
      "report", 
      "years"
    ], 
    "name": "Webb telescope spots CO2 on exoplanet for first time: What it means for finding alien life", 
    "productId": [
      {
        "name": "dimensions_id", 
        "type": "PropertyValue", 
        "value": [
          "pub.1150567904"
        ]
      }, 
      {
        "name": "doi", 
        "type": "PropertyValue", 
        "value": [
          "10.1038/d41586-022-02350-2"
        ]
      }
    ], 
    "sameAs": [
      "https://doi.org/10.1038/d41586-022-02350-2", 
      "https://app.dimensions.ai/details/publication/pub.1150567904"
    ], 
    "sdDataset": "articles", 
    "sdDatePublished": "2022-09-02T16:08", 
    "sdLicense": "https://scigraph.springernature.com/explorer/license/", 
    "sdPublisher": {
      "name": "Springer Nature - SN SciGraph project", 
      "type": "Organization"
    }, 
    "sdSource": "s3://com-springernature-scigraph/baseset/20220902/entities/gbq_results/article/article_928.jsonl", 
    "type": "ScholarlyArticle", 
    "url": "https://doi.org/10.1038/d41586-022-02350-2"
  }
]
```
</details>

- **API Key Status**
    - API Key is needed but can easily be obtained.
- **Rate Limits**
    - Couldn’t find any rate limit (MUST HAVE?)
- **Content**
    - including abstracts for more than [9 million Articles, 320k books, 4000 journals…](https://scigraph.springernature.com/explorer/datasets/data_at_a_glance/)
    - Nothing about citation or references
    - Example Responses for each API given above
- **Use Case**
    - No use case is given on the website, however, SciGraph and our research object may have some common features. Unfortunately, SciGraph **is a graph of links around article, author, journal, and article. Nothing about citations or references as seen.**
- **Data Fields Returned**
    - Available in the example responses above
- **Pros**
    - Efficient classification and [Clear Ontology](https://scigraph.springernature.com/explorer/datasets/ontology/) (SciGraph)
    - Downloadable Bulk Dataset with categories
    - No rate limit as seen
    - PubMed included
    - [Coronavirus specific support](https://www.springernature.com/gp/researchers/campaigns/coronavirus)
- **Cons**
    - No citation and reference data for an article except OpenAccess API
    - [Only BioMed Central and SpringerOpen available on Access API](https://dev.springernature.com/docs)
    - Leaks when tracking the references of an article (Using OpenAccess API and meta API together led to some problems) → Use [link](http://api.springernature.com/openaccess/jats?q=subject:Chemistry&api_key=8473c811d305d9bca6636e62d6d0b1cb) and [link](http://doi.org/10.1002/fsn3.819)
    - Masterdata is not as rich as other APIs(PLOS or Elsevier)

# ArXiv API

- **API Key Status**
    - No API key required
- **Rate Limits**
    - 1 request per 3 seconds
    - 4 requests per 1 second
    
    Not well documented, last updated in 2021 April
    
- **Content**
    - Open-access archive for 2,137,914 scholarly articles in the fields of physics, mathematics, computer science, quantitative biology, quantitative finance, statistics, electrical engineering and systems science, and economics.
    - The content is not peer-reviewed.
        - We may not be interested in this
    - Bulk download is possible, but we don’t have enough storage space and the “suggested” way is to download using Amazon S3 which seems to be a paid option.
- **Use Case**
    - No example use case is specified in the organization webpage as the API requires no key and the archive is open-access.
- **Data Fields Returned**
    
    
    | Title | Title of the paper |
    | --- | --- |
    | ID | A unique identifier assigned to the paper in the arXiv database, suitable for use as a key in a database |
    | Published | Publication date and time of the article to the arXiv archive |
    | Updated | Last date and time that the article page is updated |
    | Summary | Summary of the article |
    | Authors | Authors in the order that they appear in the article |
    | Category | The scientific field of the article |
    | Links | Alternative link to the article
    PDF link to the article
    (if present) DOI of article |

**Pros**

- All articles are open-access

**Cons**

- Old documentation
- A small number of articles compared to some other APIs
- No citation information

# **Semantic Scholar Academic Graph API**

- **API Key Status**
    - No key is required for up to 100 requests per 5 minutes
    - To have a higher rate, apply for a key
        - We applied for a rate of 10 requests per second, but we hope to use the bulk data
- **Rate Limits**
    - Free up to 100 requests per 5 minutes
    - Custom limits with request
- **Content**
    - 206 million papers
    - 2.49 billion citations
    - 79 million authors
    - From various publishers
        - IEEE
        - arXiv
        - PubMed
        - Springer Nature
        
        and many more
        
- **Use Case**
    - Any research that requires/uses research networks represented as graphs.
- **Data Fields Returned**
    - `paperId` - Always included
    - `externalIds`
    - `url`
    - `title` - Included if no fields are specified
    - `abstract`
    - `venue`
    - `year`
    - `referenceCount`
    - `citationCount`
    - `influentialCitationCount`
    - `isOpenAccess`
    - `fieldsOfStudy`
    - `s2FieldsOfStudy`
    - `publicationTypes` - Journal Article, Conference, Review, etc.
    - `publicationDate` - YYYY-MM-DD, if available
    - `journal` - Journal name, volume, and pages, if available
    - `authors` - Up to 500 will be returned
        - `authorId` - Always included
        - `externalIds`
        - `url`
        - `name` - Included if no fields are specified
        - `aliases`
        - `affiliations`
        - `homepage`
        - `paperCount`
        - `citationCount`
        - `hIndex`
        - To get more detailed information about a paper's authors, use the `/paper/{paper_id}/authors` endpoint
    - `citations` - Up to 1000 will be returned
        - `paperId` - Always included
        - `corpusId`
        - `externalIds`
        - `url`
        - `title` - Included if no fields are specified
        - `abstract`
        - `venue`
        - `year`
        - `referenceCount`
        - `citationCount`
        - `influentialCitationCount`
        - `isOpenAccess`
        - `fieldsOfStudy`
        - `s2FieldsOfStudy`
        - `publicationTypes` - Journal Article, Conference, Review, etc.
        - `publicationDate` - YYYY-MM-DD, if available
        - `journal` - Journal name, volume, and pages, if available
        - `authors` - Will include: `authorId` & `name`
        - To get more detailed information about a paper's citations, use the `/paper/{paper_id}/citations` endpoint
    - `references` - Up to 1000 will be returned
        - `paperId` - Always included
        - `externalIds`
        - `url`
        - `title` - Included if no fields are specified
        - `abstract`
        - `venue`
        - `year`
        - `referenceCount`
        - `citationCount`
        - `influentialCitationCount`
        - `isOpenAccess`
        - `fieldsOfStudy`
        - `s2FieldsOfStudy`
        - `authors` - Will include: `authorId` & `name`
        - `publicationTypes` - Journal Article, Conference, Review, etc.
        - `publicationDate` - YYYY-MM-DD, if available
        - `journal` - Journal name, volume, and pages, if available
        - To get more detailed information about a paper's references, use the `/paper/{paper_id}/references` endpoint
    - `embedding` - Vector embedding of paper content from the [SPECTER](https://github.com/allenai/specter) model
    - `tldr` - Auto-generated short summary of the paper from the [SciTLDR](https://github.com/allenai/scitldr) model