###### Data storage

` * The core database will be an RDF store containing supply-use data `[`SUTs`` ``for`` ``WIOD`](http://www.wiod.org/new_site/database/int_suts.htm "wikilink")`, defined as a flow-by-activity matrix for the balancable properties of flows between activities, specified by location, time and macro-economic scenario (the latter only relevant for forecasted data).`\
` * Each datapoint will be an amount with unit and uncertainty.`\
` * Units types and unit conversions will be defined, with particular attention to currency conversions that not only changes over time, but can also be found in both actual, inflation-corrected and purchase power corrected forms as well as different valuations (basic, producers', purchasers').`\
` * Further non-balancable flow-properties and metadata can also be stored with the supply-use data.`\
` * A separate flow-by-flow matrix will store information on complementarity and substitutability between products.`\
` * Besides the core database BONSAI will store algorithms and software code for estimating missing data, and accessing and working with data. `\
` * From the supply-use data, the algorithms will produce direct requirements tables and their Leontief inverse matrices with the "product footprints", which will be stored as csv files: `[`example`` ``of`` ``tools`` ``for`` ``format`` ``conversions`](http://librdf.org/raptor/rapper.html "wikilink")`.`\
` * Features to use: `[`https://en.wikipedia.org/wiki/Named_graph`](https://en.wikipedia.org/wiki/Named_graph)`, `[`https://jena.apache.org/documentation/query/property_paths.html`](https://jena.apache.org/documentation/query/property_paths.html)\

##### Data addition

` * The database will be open for additions and annual updates of national supply-use tables, trade data, as well as individual flow/activity data. `\
` * The requirements on data will be kept as low as possible to stimulate data supply.`\
` * Quality of the data will instead be scored and reviewed subsequently. `\
` * Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.`\
` * Mis-balances will be stored as work-items, minimising the use of re-balancing algorithms and postponing them to the end of the workflow. `\
` * Version-control using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.`

##### Data integration

` * The integration of detailed flow/activity data within the framework of national supply-use tables, which each may have their own native classification, requires the use and maintenance of concordance tables that can translate between the different naming and classifications of activities and flows. `\
` * Different options for software-assisted matching of data entries to the existing classifications were suggested for further investigation, both to classify data input and for querying the database using natural language free-text search.`\
` * The integration of data at many different levels of detail requires algorithms for automatic disaggregation and gap-filling, using global product and activity breakdowns based on industry data sources and data from countries with detailed data.`\
` * Since there is no flow property that is common to all flows, the final direct requirement table needs to be produced in hybrid units. This requires that for each flow, a property must be defined as the natural property to be used for the hybrid direct requirement table. `

Procedure to create common ontology:

`    *  Build on existing data structures such as ecoSpold, ILCD `[`Minimal`` ``ontology`` ``pattern`` ``for`` ``LCA`](http://lca-net.com/publications/show/a-minimal-ontology-pattern-for-life-cycle-assessment-data/ "wikilink")\
`    *  Translate XML schemas to RDF/OWL via XSLT `[`conversion`` ``of`` ``ILCD`` ``to`` ``RDF`](https://github.com/cbdavis/ILCD-to-RDF "wikilink")` `\
`    *  Add-ons to "minimal ontology pattern": GeoSPARQL, OWL Time, QUDT, etc. `\
`    *  Examples for how data is generated where did it come from, how was it processed, etc.: `[`Dublin`` ``Core`](http://dublincore.org/ "wikilink")` , `[`PROV`](http://www.w3.org/TR/prov-overview/ "wikilink")` , `[`VoID`](http://www.w3.org/TR/void/ "wikilink")` , SKOS can be used for things that are subsets, related, etc.`

To learn how to make SPARQL queries on RDF stores:

` * `[`SPARQL`` ``by`` ``example`` ``by`` ``Cambridge`` ``Semantics`](http://www.cambridgesemantics.com/semantic-university/sparql-by-example "wikilink")\
` * `[`Using`` ``SPARQL`` ``with`` ``Enipedia`](http://enipedia.tudelft.nl/wiki/Using_SPARQL_with_Enipedia "wikilink")\
` * `[`SPARQL`` ``Queries`` ``for`` ``Statistics`](https://code.google.com/p/void-impl/wiki/SPARQLQueriesForStatistics "wikilink")

##### Missing parts of the database system

` * Estimating missing data`\
` * Working with data`\
` * Automatic disaggregation`\
` * Mis-balances`\
` * Allow public data editing (low requirements)`

Core Issues & Overall Design for Bonsai
---------------------------------------

Web interface
-------------
