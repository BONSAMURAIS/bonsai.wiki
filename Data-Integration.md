### Contents  
[Classifications and correspondence tables](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration/_edit#classifications-and-correspondence-tables)  
[Semi-automatic name matching](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration/_edit#semi-automatic-name-matching)  
[Linking algorithm](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration/_edit#linking-algorithm)  
[Linking data sources](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration/_edit#linking-data-sources)  
[Data format converter](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration/_edit#data-format-converter)  

## Classifications and correspondence tables
*  *Priority:* Intermediate
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):* Stefano Merciai

*Functional specifications:* The integration of object/activity flow data at many different levels of (dis-)aggregation, within the framework of national supply-use tables, which each may have their own native classification, requires the use and maintenance of correspondence tables that can translate between the different names and classifications of objects, activities and properties. 

Since there is no property that is common to all objects or flows, the Direct Requirements Table that is used for producing the Leontief inverse needs to be produced in hybrid units. This requires that for each flow, a property must be defined as the natural property to be used for the hybrid Direct Requirements Table.

*Technical specifications:*

*  A [common ontology](glossary) is necessary to facilitate the integration of different data sources. A starting point could be building on existing data structures, such as ecoSpold, ILCD [Minimal ontology pattern for LCA](http://lca-net.com/publications/show/a-minimal-ontology-pattern-for-life-cycle-assessment-data/)

*  It is suggested to keep, as far as possible, freedom in meaning and definitions. Example of "waste": can be defined (and tagged) in different ways by different users. Best practice will be to apply a definition that relates to properties, which is then used as an identifier, e.g using price as identifier for waste: waste when negative, and positive when it is a by-product.

*  It is suggested to avoid making names binding for specific markets (i.e. allow different products to be substitutable, or complementary, on the same market). Example: sofa in the couch market. This information could be stored in a product-by-product table ("Cross-elasticities table").

Correspondance tables = product's substitutability matrix

*Functional specifications:* A separate flow-by-flow matrix should store information on complementarity and substitutability between products. Routine for markets and marginal production mix. Represent marginal suppliers in matrix form to match SUT.

***

## Semi-automatic name matching
*  *Priority:* Low
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* Stefano Merciai, Jannick Schmidt

*Functional specifications:* The integration of data at many different levels of detail requires algorithms for automatic disaggregation and gap-filling, using global product and activity breakdowns based on industry data sources and data from countries with detailed data.

Different options for software-assisted matching of data entries to the existing classifications exist for further investigation, both to classify data input and for querying the database using natural language free-text search.

Semi-automatic matching routines facilitate matching when no correspondence table exists, e.g. [ISDATA search engine](http://enipedia.tudelft.nl/ISDATAsearch.html ).
Matching is also required when databases have different levels of aggregation (e.g. industry flows and single process data)

Match between user queries and the database available products. Allow users to query the database using natural language free-text search

*Technical specifications:*Example of translation between numerous industrial classification codes, see [unstats example](http://unstats.un.org/unsd/cr/registry/regdnld.asp?Lg=1). 

*  WIOD seems to use [ISIC Rev. 4](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27), although it groups multiple ISIC codes into single codes (are these derived from [KLEMS](http://www.euklems.net/eukISIC4.shtml)? compare [KLEMS codes](http://www.euklems.net/data/09i/sources/readme_09i.txt) to [ISIC Rev. 3](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=2)).

*  To deal with synonyms, see [elastic search](https://www.elastic.co/guide/en/elasticsearch/guide/current/using-synonyms.html). 

*  Automated tools may be supplemented by gaming to complete and validate the matchings suggested by the automated tools.


***

## Linking algorithm 
*  *Priority:* High 
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* Stefano

*Functional specifications:*
Construction of product recipes. Links a product to a set of products. This is the case when there is not a one-to-one correspondence between what the user wants to analyze and the products of the datasets

*Technical specifications:*

***

### Linking data sources
*  *Priority:* High 
*  *Estimated man-hour:* 350
*  *Volunteer(s)/Candidate(s):* Stefano Merciai, Jannick Schmidt

*Description of task:*

Routines to combine data from different sources, years, classifications, layers, levels of aggregation in common database (???More precise, clearer?)
Matching geographically specified data (???More precise, clearer?)

*Technical specifications:*


***

## Data format converter
  * *Priority:* High;
  * *Estimated man-hour:* 100
  * *Volunteer(s)/Candidate(s):* Stefan, Chris Mutel

*Technical specifications:*
All formats are text based. [Example of tool for format conversions](http://librdf.org/raptor/rapper.html). The format converter should turn any entry in a Resource Description Framework (RDF) format.
Data format conversion is also required to convert RDF to CSV format for matrix inversion.

XML schemas can  be translated to RDF/OWL via XSLT [conversion of ILCD to RDF](https://github.com/cbdavis/ILCD-to-RDF) 
  * Excel template --> parsing to RDF store (Stefan)
  * Ecospold2 files --> parsing to RDF store (Chris Mutel) 
  * ILCD files --> parsing to RDF store? (start with (https://github.com/cbdavis/ILCD-to-RDF))
Browser-integration of the above is required.

Further work: 

Interface for batch editing of RDF store, using difference files? Needs user cases and stress testing
  * Expanding Excel template parsing to cover more data fields and less well-structured files(machine-made interpretation of the data, which the provider of data can accept, modify, or use to refine the description)
  * Expanding parsing to cover other file types than Excel
  * Allowing comments/edits on wikidata query interface to be stored as RDF difference files?


