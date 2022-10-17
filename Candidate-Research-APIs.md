<html>
<body>
<!--StartFragment--><h1>Elsevier Article Metadata</h1>
<ul>
<li><strong>API Key Status</strong>
<ul>
<li>For free usage, API Key can be easily obtained.</li>
<li>Full API access is only granted to clients that run within the networks of organizations that have subscriptions to the corresponding Elsevier product</li>
</ul>
</li>
<li><strong>Content</strong>
<ul>
<li>
<p>Citation data and abstracts from virtually all relevant scholarly journals, as indexed by <a href="https://www.scopus.com/">Scopus</a>, Elsevier’s citation database.</p>
</li>
<li>
<p>Research metrics are available on <a href="https://www.scival.com/">SciVal</a>, Elsevier’s platform for research performance benchmarking.</p>
</li>
<li>
<p>Engineering resources are available in <a href="https://www.engineeringvillage.com/">Engineering Village</a>.</p>
</li>
<li>
<p>Curated abstracts, indices, and other metadata indexed by <a href="https://www.embase.com/">Embase</a>, Elsevier’s biomedical abstract and indexing database.</p>
</li>
</ul>
</li>
<li><strong>Use Case</strong>
<ul>
<li>Academic Research
<ul>
<li>Research is for non-commercial, academic purposes only - no commercial, government, or funding body access is permitted.</li>
<li>This Use Case does not allow:
<ul>
<li>“Display of Scopus data on a website or in any other public forum outside of the output format of the scholarly published work.”</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li><strong>Scopus Search API</strong>
<ul>
<li><a href="https://api.elsevier.com/content/search/scopus"><a href="https://api.elsevier.com/content/search/scopus">https://api.elsevier.com/content/search/scopus</a></a> - GET</li>
<li>Documentation: <a href="https://dev.elsevier.com/documentation/SCOPUSSearchAPI.wadl"><a href="https://dev.elsevier.com/documentation/SCOPUSSearchAPI.wadl">https://dev.elsevier.com/documentation/SCOPUSSearchAPI.wadl</a></a></li>
<li>API List for Academic Research Use Case: <a href="https://dev.elsevier.com/academic_research_scopus.html"><a href="https://dev.elsevier.com/academic_research_scopus.html">https://dev.elsevier.com/academic_research_scopus.html</a></a></li>
<li>This represents a search against the SCOPUS cluster, which contains SCOPUS abstracts. Scopus is the largest abstract and citation database of research literature and quality web sources. Updated daily, Scopus covers <strong>50 million abstracts of over 20,500 peer-reviewed titles from more than 5,000 publishers</strong>. This search resource allows for the submission of Boolean queries into the Scopus index, retrieving relevant result metadata in user-specific text formats.</li>
<li>Rate Limits: <a href="https://dev.elsevier.com/api_key_settings.html"><a href="https://dev.elsevier.com/api_key_settings.html">https://dev.elsevier.com/api_key_settings.html</a></a></li>
<li>Search Guide: <a href="https://dev.elsevier.com/sc_search_tips.html"><a href="https://dev.elsevier.com/sc_search_tips.html">https://dev.elsevier.com/sc_search_tips.html</a></a></li>
<li>This XML file does not appear to have any style information associated with it. The document tree is shown below.</li>
<li><em>status</em>: 200
<ul>
<li>response: <a href="https://dev.elsevier.com/payloads/search/scopusSearchResp.xml"><a href="https://dev.elsevier.com/payloads/search/scopusSearchResp.xml">https://dev.elsevier.com/payloads/search/scopusSearchResp.xml</a></a></li>
</ul>
</li>
<li>Benefits:
<ul>
<li>Labeling as
<ul>
<li><strong>BIOC</strong> - Biochemistry, Genetics, and Molecular Biology</li>
<li><strong>COMP</strong> - Computer Science</li>
<li><strong>IMMU</strong> - Immunology and Microbiology …</li>
<li>in total 27</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h1>PLoS (Public Library of Science) API</h1>
<ul>
<li>
<p><strong>API Key Status</strong></p>
<ul>
<li>API Key is required.</li>
<li><a href="http://register.plos.org/ambra-registration/register.action">PLOS Journals account</a> is needed.</li>
<li>For <a href="https://api.plos.org/registration/">registration</a></li>
</ul>
</li>
<li>
<p><strong>Content</strong></p>
<ul>
<li>The entire PLOS corpus of research articles is regularly indexed on PLOS servers running <a href="http://lucene.apache.org/solr/">Apache Solr</a>. PLOS provides programmatic access to the Solr API via the <strong><a href="http://api.plos.org/search"><a href="http://api.plos.org/search">http://api.plos.org/search</a></a></strong> endpoint. Documentation for Solr queries can be found <a href="https://cwiki.apache.org/confluence/display/solr/The+Standard+Query+Parser">here</a>. The PLOS endpoint uses “search” instead of the “select” used in the Solr documentation and requires an API key to identify API users.</li>
<li><code>Ex: [&lt;http://api.plos.org/search?q=id:&quot;10.1371/journal.pone.0169045&quot;&amp;api_key=1234567&gt;](&lt;http://api.plos.org/search?q=id:%2210.1371/journal.pone.0169045%22&gt;)</code></li>
<li><a href="https://api.plos.org/solr/examples/"><a href="https://api.plos.org/solr/examples/">https://api.plos.org/solr/examples/</a></a></li>
<li>Response:</li>
</ul>
<pre><code>&lt;http://api.plos.org/search?q=title:&quot;Drosophila&quot;&gt; AND body:&quot;RNA&quot;
&quot;id&quot;:&quot;10.1371/journal.pone.0188133&quot;,
        &quot;journal&quot;:&quot;PLOS ONE&quot;,
        &quot;eissn&quot;:&quot;1932-6203&quot;,
        &quot;publication_date&quot;:&quot;2017-11-15T00:00:00Z&quot;,
        &quot;article_type&quot;:&quot;Research Article&quot;,
        &quot;author_display&quot;:[&quot;Julianna Bozler&quot;,
          &quot;Balint Z. Kacsoh&quot;,
          &quot;Giovanni Bosco&quot;],
        &quot;abstract&quot;:...,
        &quot;title_display&quot;...:,
        &quot;score&quot;:},

For detailed data of article:
article categories
title group
contrib group and affiliations
publication history
references

Example: &lt;http://journals.plos.org/plosone/article/file?id=&gt;
10.1371/journal.pone.0188133&amp;type=manuscript
</code></pre>
</li>
<li>
<p><strong>Use Case</strong></p>
<ul>
<li>Developers are welcome to make use of the data returned from the PLOS Search API and we ask that you indicate that the data originate from PLOS. If you wish to brand your work to PLOS, you will need to ask us to evaluate the usefulness and technical capability of your application prior to receiving a PLOS logo which you may then display on the application. <a href="http://api.plos.org/api-display-policy/">API display policy</a></li>
</ul>
</li>
<li>
<p><strong>Rate Limits</strong>:</p>
<ul>
<li>7200 requests a day,</li>
<li>300 per hour,</li>
<li>10 per minute,</li>
<li>and allow 5 seconds for your search to return results.</li>
<li>limits API users to no more than five concurrent connections from a single IP address.</li>
</ul>
</li>
<li>
<p><strong>Pros</strong></p>
<ul>
<li>Effective rate limit</li>
<li>Specific and full data of a paper (easy to extract full paper body)</li>
</ul>
</li>
<li>
<p><strong>Cons</strong></p>
<ul>
<li>Outdated documentation</li>
<li>Hard to retrieve connections between papers, journals, and authors</li>
<li>Plos does not provide which papers a paper cites</li>
</ul>
</li>
</ul>
<h1>IEEE Xplore Metadata Search API</h1>
<ul>
<li>
<p><strong>API Key Status</strong></p>
<ul>
<li>API key needed</li>
<li><a href="https://developer.ieee.org/member/register">Registration</a> needed</li>
<li>An API key can be requested after account creation by specifying what will you do with the data (short description of the application)</li>
</ul>
</li>
<li>
<p><strong>Rate Limits</strong></p>
<ul>
<li>10 calls per second</li>
<li>200 calls per day</li>
<li>Seems to be possible to increase the rate limits by contacting IEEE</li>
</ul>
</li>
<li>
<p><strong>Content</strong></p>
<ul>
<li>Metadata records including abstracts for more than 5 million documents in IEEE Xplore including Journals, Conference Proceedings, Books, Courses, and Standards.</li>
</ul>
</li>
<li>
<p><strong>Use Case</strong></p>
<ul>
<li>
<p>One of the example use cases listed on the  <a href="https://developer.ieee.org/docs/read/IEEE_Xplore_Metadata_API_Overview">API Use Case Examples</a> page is very similar to ours</p>
</li>
<li>
<p><strong>API Use Case 2</strong></p>
<blockquote>
<p>We need to develop a new clustering graph allowing better visualizations of scientists working in humanities, economics, and management. We want to create an analytical tool linking different researchers in these domains, so as to avoid biased representations one can have using only Scientific Browsers, especially favoring citations count over similar topic relevance. To achieve this project, we will focus on the way each author quotes other scientists in his papers in order to extract his opinion relative to the authors he quotes. That is why we would need data and metadata from scientific browsers like yours.</p>
</blockquote>
</li>
</ul>
</li>
<li>
<p><strong>Data Fields Returned</strong></p>


abstract | Brief summary or statement of the contents of a journal article, conference paper, standard, book/book chapter, and/or course.
-- | --
abstract_url | IEEE Xplore URL that will return the abstract.
author_url | IEEE Xplore URL that returns the author details. For more information please go to: https://ieeexplore.ieee.org/Xplorehelp/#/author-center/author-details
accessType | accessType key:NOTE: The returned metadata will identify each response with access type. All available full-text articles (Ex: Open Access, etc.) must be requested by a subsequent URL including the article number. Ex:http://ieeexploreapi.ieee.org/api/v1/search/document/6762843/fulltext?apikey=[Customer API Key here]&format=xml'Open Access' - Freely available from IEEE.'Ephemera' - Freely available from IEEE.'Locked'- Sign in or learn about subscription options.'Plagarized'- Marked as a plagarized article.
article_number | IEEE’s unique identifier for a specific article.
author_order | Where multiple authors are listed, the author_order provides a number for each author.
author_terms | Terms provided by the author which describe the topics or subjects of the document.
authors | Name of the author(s) listed in the document. Author names are provided as full names along with their listed order.
affiliation | Name of the affiliation listed in the document. Affiliation names are provided as full names along with their listed order.
citing_paper_count | Number of papers citing the given article.
citing_patent_count | Number of patents citing the given article.
conference_dates | Date of conference event. Date format is not standardized and varies by conference.
conference_location | Location of conference event (can be one or more city, state, country).
content_type | Specifies what kind of publication the content is from. Content type can include:Books / ebooksConferencesCoursesEarly AccessJournalsMagazinesStandards
d-au | Open Author Facet
doi | The Digital Object Identifier (doi) is the unique identifier assigned to an article / document by CrossRef.
d-publisher | Open Publisher's Facet
d-pubtype | Open Content Type Facet
d-year | Open Publication Facet
end_page | The final page number in the print version of the article.
facet | Open/Facet dimension
full_name | The full name of an author.
html_url | IEEE Xplore URL that will return the full-text HTML.
index_terms | This is a combined field which returns Author Keywords and IEEE Terms.
ieee_terms | Keywords assigned to IEEE journal articles and conference papers from a controlled vocabulary created by the IEEE.
is_number | Internal issue identifier (Journals only)
isbn | International Standard Book Number. A number used to uniquely identify a book or non-serial.
issn | International Standard Serial Number. An 8-digit number used to uniquely identify a periodical publication (journal or serial).
issue | Number of the journal issue in which the article was published.
pdf_url | IEEE Xplore URL that returns the full-text pdf.
publication_date | Date the article was published; this data can be represented as full date, month and year, or quarter and year. Format varies by publication.
publication_year | Year the article was published; this data can be represented as full date, month and year, or quarter and year. Format varies by publication.
publication_number | A unique IEEE record number assigned to a publication.
publication_title | Title of a publication (journal, conference, book / ebook, standard, course).
publisher | Name of Publisher for the specific publication referenced.
rank | Rank indicates the hierarchy of the returned documents based on an IEEE algorithm used.
standard_number | Standard designation (e.g., IEEE 802.11u-2011). Standard designations are allocated by the Administrator of the IEEE-SA Standards Board New Standards Committee (NesCom).
standard_status | Status of standard (e.g. Active, Draft, etc.); applies only to Standards.
start_page | Starting page number on print version of article.
title | Title of an individual document (journal article, conference paper, standard, Book / eBook chapter or Course)
totalfound | Total number of documents found that match the query criteria.
totalsearched | Total number of documents searched.
volume | Detail associated with Journals and Conferences only.


</li>
</ul>
<!--EndFragment-->
</body>
</html># Elsevier Article Metadata

- **API Key Status**
    - For free usage, API Key can be easily obtained.
    - Full API access is only granted to clients that run within the networks of organizations that have subscriptions to the corresponding Elsevier product
- **Content**
    - Citation data and abstracts from virtually all relevant scholarly journals, as indexed by [[Scopus](https://www.scopus.com/)](https://www.scopus.com/), Elsevier’s citation database.
    
    - Research metrics are available on [[SciVal](https://www.scival.com/)](https://www.scival.com/), Elsevier’s platform for research performance benchmarking.
    - Engineering resources are available in [[Engineering Village](https://www.engineeringvillage.com/)](https://www.engineeringvillage.com/).
    - Curated abstracts, indices, and other metadata indexed by [[Embase](https://www.embase.com/)](https://www.embase.com/), Elsevier’s biomedical abstract and indexing database.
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
    - [[PLOS Journals account](http://register.plos.org/ambra-registration/register.action)](http://register.plos.org/ambra-registration/register.action) is needed.
    - For [[registration](https://api.plos.org/registration/)](https://api.plos.org/registration/)
- **Content**
    - The entire PLOS corpus of research articles is regularly indexed on PLOS servers running [[Apache Solr](http://lucene.apache.org/solr/)](http://lucene.apache.org/solr/). PLOS provides programmatic access to the Solr API via the **[http://api.plos.org/search](http://api.plos.org/search)** endpoint. Documentation for Solr queries can be found [[here](https://cwiki.apache.org/confluence/display/solr/The+Standard+Query+Parser)](https://cwiki.apache.org/confluence/display/solr/The+Standard+Query+Parser). The PLOS endpoint uses “search” instead of the “select” used in the Solr documentation and requires an API key to identify API users.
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
    - Developers are welcome to make use of the data returned from the PLOS Search API and we ask that you indicate that the data originate from PLOS. If you wish to brand your work to PLOS, you will need to ask us to evaluate the usefulness and technical capability of your application prior to receiving a PLOS logo which you may then display on the application. [[API display policy](http://api.plos.org/api-display-policy/)](http://api.plos.org/api-display-policy/)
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
    - [[Registration](https://developer.ieee.org/member/register)](https://developer.ieee.org/member/register) needed
    - An API key can be requested after account creation by specifying what will you do with the data (short description of the application)
- **Rate Limits**
    - 10 calls per second
    - 200 calls per day
    - Seems to be possible to increase the rate limits by contacting IEEE
- **Content**
    - Metadata records including abstracts for more than 5 million documents in IEEE Xplore including Journals, Conference Proceedings, Books, Courses, and Standards.
- **Use Case**
    - One of the example use cases listed on the  [[API Use Case Examples](https://developer.ieee.org/docs/read/IEEE_Xplore_Metadata_API_Overview)](https://developer.ieee.org/docs/read/IEEE_Xplore_Metadata_API_Overview) page is very similar to ours
    - **API Use Case 2**
        
        > We need to develop a new clustering graph allowing better visualizations of scientists working in humanities, economics, and management. We want to create an analytical tool linking different researchers in these domains, so as to avoid biased representations one can have using only Scientific Browsers, especially favoring citations count over similar topic relevance. To achieve this project, we will focus on the way each author quotes other scientists in his papers in order to extract his opinion relative to the authors he quotes. That is why we would need data and metadata from scientific browsers like yours.
        > 
- **Data Fields Returned**
    
    
    | abstract | Brief summary or statement of the contents of a journal article, conference paper, standard, book/book chapter, and/or course. |
    | --- | --- |
    | abstract_url | IEEE Xplore URL that will return the abstract. |
    | author_url | IEEE Xplore URL that returns the author details. For more information please go to: https://ieeexplore.ieee.org/Xplorehelp/#/author-center/author-details |
    | accessType | accessType key:NOTE: The returned metadata will identify each response with access type. All available full-text articles (Ex: Open Access, etc.) must be requested by a subsequent URL including the article number. Ex:http://ieeexploreapi.ieee.org/api/v1/search/document/6762843/fulltext?apikey=[Customer API Key here]&format=xml'Open Access' - Freely available from IEEE.'Ephemera' - Freely available from IEEE.'Locked'- Sign in or learn about subscription options.'Plagarized'- Marked as a plagarized article. |
    | article_number | IEEE’s unique identifier for a specific article. |
    | author_order | Where multiple authors are listed, the author_order provides a number for each author. |
    | author_terms | Terms provided by the author which describe the topics or subjects of the document. |
    | authors | Name of the author(s) listed in the document. Author names are provided as full names along with their listed order. |
    | affiliation | Name of the affiliation listed in the document. Affiliation names are provided as full names along with their listed order. |
    | citing_paper_count | Number of papers citing the given article. |
    | citing_patent_count | Number of patents citing the given article. |
    | conference_dates | Date of conference event. Date format is not standardized and varies by conference. |
    | conference_location | Location of conference event (can be one or more city, state, country). |
    | content_type | Specifies what kind of publication the content is from. Content type can include:Books / ebooksConferencesCoursesEarly AccessJournalsMagazinesStandards |
    | d-au | Open Author Facet |
    | doi | The Digital Object Identifier (doi) is the unique identifier assigned to an article / document by CrossRef. |
    | d-publisher | Open Publisher's Facet |
    | d-pubtype | Open Content Type Facet |
    | d-year | Open Publication Facet |
    | end_page | The final page number in the print version of the article. |
    | facet | Open/Facet dimension |
    | full_name | The full name of an author. |
    | html_url | IEEE Xplore URL that will return the full-text HTML. |
    | index_terms | This is a combined field which returns Author Keywords and IEEE Terms. |
    | ieee_terms | Keywords assigned to IEEE journal articles and conference papers from a controlled vocabulary created by the IEEE. |
    | is_number | Internal issue identifier (Journals only) |
    | isbn | International Standard Book Number. A number used to uniquely identify a book or non-serial. |
    | issn | International Standard Serial Number. An 8-digit number used to uniquely identify a periodical publication (journal or serial). |
    | issue | Number of the journal issue in which the article was published. |
    | pdf_url | IEEE Xplore URL that returns the full-text pdf. |
    | publication_date | Date the article was published; this data can be represented as full date, month and year, or quarter and year. Format varies by publication. |
    | publication_year | Year the article was published; this data can be represented as full date, month and year, or quarter and year. Format varies by publication. |
    | publication_number | A unique IEEE record number assigned to a publication. |
    | publication_title | Title of a publication (journal, conference, book / ebook, standard, course). |
    | publisher | Name of Publisher for the specific publication referenced. |
    | rank | Rank indicates the hierarchy of the returned documents based on an IEEE algorithm used. |
    | standard_number | Standard designation (e.g., IEEE 802.11u-2011). Standard designations are allocated by the Administrator of the IEEE-SA Standards Board New Standards Committee (NesCom). |
    | standard_status | Status of standard (e.g. Active, Draft, etc.); applies only to Standards. |
    | start_page | Starting page number on print version of article. |
    | title | Title of an individual document (journal article, conference paper, standard, Book / eBook chapter or Course) |
    | totalfound | Total number of documents found that match the query criteria. |
    | totalsearched | Total number of documents searched. |
    | volume | Detail associated with Journals and Conferences only. |