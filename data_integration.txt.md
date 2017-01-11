###### Data integration

##### Classifications and correspondence tables

` * //Priority:// Intermediate`\
` * //Estimated man-hour:// 100`\
` * //Volunteer(s)/Candidate(s):// Stefano Merciai`

//Functional specifications:// The integration of object/activity flow
data at many different levels of (dis-)aggregation, within the framework
of national supply-use tables, which each may have their own native
classification, requires the use and maintenance of correspondence
tables that can translate between the different names and
classifications of objects, activities and properties.

Since there is no property that is common to all objects or flows, the
Direct Requirements Table that is used for producing the Leontief
inverse needs to be produced in hybrid units. This requires that for
each flow, a property must be defined as the natural property to be used
for the hybrid Direct Requirements Table.

//Technical specifications://

` * A `[`common`` ``ontology`](glossary "wikilink")` is necessary to facilitate the integration of different data sources. A starting point could be building on existing data structures, such as ecoSpold, ILCD `[`Minimal`` ``ontology`` ``pattern`` ``for`` ``LCA`](http://lca-net.com/publications/show/a-minimal-ontology-pattern-for-life-cycle-assessment-data/ "wikilink")\
` * It is suggested to keep, as far as possible, freedom in meaning and definitions. Example of "waste": can be defined (and tagged) in different ways by different users. Best practice will be to apply a definition that relates to properties, which is then used as an identifier, e.g using price as identifier for waste: waste when negative, and positive when it is a by-product.`\
` * It is suggested to avoid making names binding for specific markets (i.e. allow different products to be substitutable, or complementary, on the same market). Example: sofa in the couch market. This information could be stored in a product-by-product table ("Cross-elasticities table").`\
`--------------------------------------------------------`

Correspondance tables = product's substitutability matrix

//Functional specifications:// A separate flow-by-flow matrix should
store information on complementarity and substitutability between
products. Routine for markets and marginal production mix. Represent
marginal suppliers in matrix form to match SUT.

------------------------------------------------------------------------

##### Semi-automatic name matching

` * //Priority:// Low`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Stefano Merciai, Jannick Schmidt`

//Functional specifications:// The integration of data at many different
levels of detail requires algorithms for automatic disaggregation and
gap-filling, using global product and activity breakdowns based on
industry data sources and data from countries with detailed data.

Different options for software-assisted matching of data entries to the
existing classifications exist for further investigation, both to
classify data input and for querying the database using natural language
free-text search.

Semi-automatic matching routines facilitate matching when no
correspondence table exists, e.g. [ISDATA search
engine](http://enipedia.tudelft.nl/ISDATAsearch.html "wikilink").
Matching is also required when databases have different levels of
aggregation (e.g. industry flows and single process data)

Match between user queries and the database available products. Allow
users to query the database using natural language free-text search

//Technical specifications://Example of translation between numerous
industrial classification codes, see [unstats
example](http://unstats.un.org/unsd/cr/registry/regdnld.asp?Lg=1 "wikilink").

` * WIOD seems to use `[`ISIC`` ``Rev.`` ``4`](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27 "wikilink")`, although it groups multiple ISIC codes into single codes (are these derived from `[`KLEMS`](http://www.euklems.net/eukISIC4.shtml "wikilink")`? compare `[`KLEMS`` ``codes`](http://www.euklems.net/data/09i/sources/readme_09i.txt "wikilink")` to `[`ISIC`` ``Rev.`` ``3`](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=2 "wikilink")`).`\
` * To deal with synonyms, see `[`elastic`` ``search`](https://www.elastic.co/guide/en/elasticsearch/guide/current/using-synonyms.html "wikilink")`. `\
` * Automated tools may be supplemented by gaming to complete and validate the matchings suggested by the automated tools.`

------------------------------------------------------------------------

##### Linking algorithm

` * //Priority:// High `\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Stefano`

//Functional specifications:// Construction of product recipes. Links a
product to a set of products. This is the case when there is not a
one-to-one correspondence between what the user wants to analyze and the
products of the datasets

//Technical specifications://

------------------------------------------------------------------------

#### Linking data sources

` * //Priority:// High `\
` * //Estimated man-hour:// 350`\
` * //Volunteer(s)/Candidate(s):// Stefano Merciai, Jannick Schmidt`

//Description of task://

Routines to combine data from different sources, years, classifications,
layers, levels of aggregation in common database (???More precise,
clearer?) Matching geographically specified data (???More precise,
clearer?)

//Technical specifications://

------------------------------------------------------------------------

##### Disaggregation routines

` * //Priority:// Intermediate`\
` * //Estimated man-hour:// 250`\
` * //Volunteer(s)/Candidate(s):// Stefano`

//Description of task:// Build disaggregation routines (Hybridization)
for industries, commodities, regions (subtracting and filling blank).
Example: Match an ILCD unit process dataset to the WIOD classification
(as an illustration of the matching with a more detailed classification)
and place it in the database as an additional dataset without
subtracting it from the sector dataset that it falls under.

//Technical specifications:// Disaggregation would solve problem of
misaligned classifications and/or half overlapping classifications
between different datasets. (Konstantin has a PIK reference for an
algorithm)

------------------------------------------------------------------------
