This page describes the tasks related to establishing the data storage of BONSAI, including types of data to be stored, format issues, storage security, etc.

[Establish core data structure](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Storage#establish-core-data-structure)  
[Specify minimum core data and metadata formats](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Storage#specify-minimum-core-data-and-metadata-formats)    
[Clarification of minimum security issues](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Storage#clarification-of-minimum-security-issues)  
[Specify storage of source code](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Storage#specify-storage-of-source-code)  
[Establish storage for calculated product footprints](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Storage#establish-storage-for-calculated-product-footprints)

## Establish core data structure
*  *Priority:* High
*  *Estimated person-hours:* 70
*  *Volunteer(s)/Candidate(s):* Professional data management service providers

*Functional specification*: 

Establish a maintainable and expandable [core triplestore](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#core-database) able to be filled with a limited amount of preliminary data showing application examples of the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data) and [metadata](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#metadata). 

The argument for using the [RDF](https://www.w3.org/TR/rdf11-primer/) triple format (subject - predicate - object) and storing data as separate datapoints ([flow-object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object), [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow)) is that this provides the largest flexibility in designing data structures, which is not the case in relational or object based data structures. At the same time, the format can be interpreted by a computer, which is not the case with raw data (plain text). The RDF format (subject - predicate - object) can be used to relate a subject to an object through the predicate, e.g., "Production of 1 kg steel - has input of - 2 kg coal". Such triples combined create a graph of data that has no predetermined boundaries. The graph is also not limited by any predetermined structure beyond the structure of a triple. This is a crucial feature of the RDF format. The creator of the graph is not required to know the resulting data structure before starting to add information to it. Metadata can be stored as [graphs](https://en.wikipedia.org/wiki/Named_graph) and as [property paths queries](https://jena.apache.org/documentation/query/property_paths.html). These allow traversing a network of facts until some sort of terminating condition is met.

For another example of RDF database development see [Bio2RDF](https://github.com/bio2rdf/bio2rdf-scripts/wiki).

To apply e.g. contribution analysis on the calculated footprints, not only raw data need to be stored, but also the linked data (the Direct Requirements Matrices) needs to be stored. In addition to the RDF stores, other database formats can be used when speed of search and calculation makes this desirable.

In the longer run, it may be considered to place the triple-store on [IPFS](https://ipfs.io/). IPFS was developed out of http://dat-data.com - where the second focuses specifically on scientific data (see [IPLD](https://ipld.io/) and https://github.com/ipfs/faq/issues/119 and the discussion near the end of https://github.com/ipfs/ipfs/issues/36 ). A parallel that focus more on social media data is [SOLID](https://solid.mit.edu/).

*Technical specifications:*

Since RDF is an abstract syntax, the triples need to be serialised in a concrete RDF syntax. As default syntax, we use [JSON-LD](https://www.w3.org/TR/json-ld/). For exchange of large amounts of RDF and for processing with line oriented tools, [N-triples](http://www.w3.org/TR/n-triples/) may also be relevant. [RDF Translator](https://rdf-translator.appspot.com/) provides a conversion tool between the different serialisations.

Several database management systems exist for RDF. The currently most widely used is [Apache Jena](http://jena.apache.org/). An alternative to Apache Jena that has been considered is the open data management service [CKAN](https://ckan.org/) (Comprehensive Knowledge Archive Network). CKAN is built with Python on the backend and Javascript on the frontend, and uses The Pylons web framework and SQLAlchemy as its ORM. Its database engine is PostgreSQL and its search is powered by SOLR. See the [EUDAT funded assessment](http://ceur-ws.org/Vol-1536/paper5.pdf) of CKAN vs. Apache Jena.
 
There are also many [converters for external data to RDF](https://www.w3.org/wiki/ConverterToRdf), some of the most relevant are [CSV2RDF](https://www.w3.org/TR/csv2rdf/) for tabular data, [D2RQ](http://d2rq.org/) for relational database data, and [XSLT](https://www.w3.org/community/rax/wiki/XML_to_RDF_Transformation_processes_using_XSLT) for XML formatted data.

The latter allows the full use of the tools of the [SDMX community](https://sdmx.org/), which is sponsored and used by UN, the World Bank, EUROSTAT, OECD, and others, and is specially developed for exchange and sharing of open data and metadata among these organisations. The [tools](https://sdmx.org/?page_id=4500), which all have as basis the ISO 17369 [SDMX standard](https://sdmx.org/?page_id=5008), are provided by the developers of this standard. Probably the most relevant in this context is the [Fusion Registry](https://metadatatechnology.com/), which contains all that is needed to set up a management system for distributed data. Support contracts are available from [MetaData Technology Ltd](https://metadatatechnology.com/). While the SDMX community currently works by default in XML [(SDMX-ML)](https://www.statsilk.com/sdmx/sdmx-introduction-simple-sdmx-ml-example-and-tutorial), the [RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/) is also based on SDMX, enabling smooth [translation from SDMX-ML to RDF](https://github.com/linked-statistics/SDMX-Metadata), see also the work of [Sarven Capadisli](https://github.com/csarven).

## Specify minimum core data and metadata formats
*  *Priority:* High;
*  *Estimated person-hours:* 70
*  *Volunteer(s)/Candidate(s):* Cyril François, professional data management service providers

*Functional specifications:* Provide further specifications for the formats of:  
*  [Datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint):  
   - Number  
   - Unit  
   - Uncertainty (not required from data providers)
   - Input/output relation  
   - Property-relation  
*  The 6 identifying data dimensions of each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint):   
   - [Flow-object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object)  
   - [Activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) 
   - [Property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property)  
   - [Location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location)  
   -  Time  
   - [Macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario)  
*  [Metadata](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#metadata):  
   - Author  
   - Provenance  
   - Structured metadata  
   - Free text  

*Technical specifications:*
We should use as much as possible the same specifications as in the [ecoSpold2 format](https://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html), the [OLCA schema](http://greendelta.github.io/olca-schema/) and generally accepted standards, such as the [SDMX standard](https://sdmx.org/?page_id=5008), using as far as possible generally used [web-ontologies](https://en.wikipedia.org/wiki/Ontology_(information_science)), such as [SKOS](https://www.w3.org/2009/08/skos-reference/skos.html):  
*  *Number*: Floating point numbers xsd:[float](https://www.w3.org/TR/xmlschema11-2/#float). This also allows the use of "NaN" (Not a Number) to represent non-available data as different from zero (however, in RDF, it would normally be preferable simply not to provide the corresponding triple, as it does not add any relevant information). Note also that ecoSpold2 has the option of providing a @mathematicalRelation that defines a mathematical formula which can also contain variables and which will fill the value of the @amount if @isCalculatedAmount is TRUE. This is a very explicit and recommendable option for providing provenance information. In ecoSpold2 the formula are defined by a sub-set of the [OpenFormula standard](https://en.wikipedia.org/wiki/OpenFormula). Other RDF-related formula standards are described on the Wikipedia-page for [MathML](https://en.wikipedia.org/wiki/MathML). It should be noted that uncertainty for a calculated number is calculated from the uncertainty of the contributing numbers plus any uncertainty on the mathematical relation itself. Pascal Lesage has worked on a routine for this and may provide more specifications (or code).   
*  *Unit*: A systematic, extensive and recent (2018) [Comparison and Evaluation of Ontologies for Units of Measurement](http://www.semantic-web-journal.net/content/comparison-and-evaluation-ontologies-units-measurement-1) by Keil & Schindler found that the [OM ontology](https://github.com/HajoRijgersberg/OM) contains the most unit conversion factors, most units with specified dimensions and quantity-kinds, and has the fastest reaction to error reporting. Currency codes are maintained in [ISO 1417](https://www.currency-iso.org/en/home/tables/table-a1.html) and also part of the [FAO geopolitical ontology](http://www.fao.org/countryprofiles/geoinfo/en/). Particular attention should be paid to currency conversions because currency values change over time (inflation-correction) and currency exchange rates exist in both nominal and purchasing power corrected versions. For utility valuation, currencies may also be multiplied with different distributional equity-weights. Different valuations (basic price, producers' price, purchasers' price) expresses the different prices for the same product before and after trade, and is not a unit issue per se, but can rather be treated as different (but related) properties (see also Figure 5 in [Weidema, Ekvall & Heijungs 2009](http://www.leidenuniv.nl/cml/ssp/publications/calcas_report_d18.pdf)).
*  *Uncertainty*: Could be adopted from the [OLCA schema](http://greendelta.github.io/olca-schema/html/Uncertainty.html), except for using xsd:[float](https://www.w3.org/TR/xmlschema11-2/#float) instead of xsd:[double](https://www.w3.org/TR/xmlschema11-2/#double) to avoid storing with unnecessary precision (while recommending to perform calculations with "double" for precision, see [Ernerfeldt 2017](http://www.ilikebigbits.com/2017_06_01_float_or_double.html)). For formula language, see under Number. OLCA limits the UncertaintyType to normal, log-normal, triangular and uniform, where ecoSpold2 has additionally the lesser used beta, gamma, binomial, and "undefined", which allows storing practically any kind of uncertainty information. The ecoSpold2 also have numerical fields for pedigree data quality indicators. Quantitative uncertainty should not be required from data providers, since this could limit data supply unnecessarily. When required for calculation, missing quantitative uncertainty can be inferred from other data and using default estimated values.
*  *Input/output relation*: Whether a flow is an input or an output of an activity. In RDF, this relation must be made explicit as "isInputOf" or "isOutputOf", while in some raw data sources, this is provided by a schema convention, e.g. that inputs are indicated with a negative sign and outputs with a positive sign. 
*  *Property-relations*: This is the quantity and ID of the datapoint to which the quantity of a datapoint should be seen as proportional to. For example, a flow of a specific quantity of CO2 from an activity may be related to another flow of this activity (e.g. 1 km) or to a time period (it may for example be the annual operation of this activity). In RDF, these relations must be made explicit for each datapoint, while in most raw data sources, the property-relation is implicit in the underlying schema (e.g. a schema-specification can be that numbers are always given per unit of the determining output of the activity).   
*  For [*Flow-objects*](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object), [*Activities*](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), see further details under [classifications](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#classifications-and-correspondence-tables)
* *Properties*: Properties are attributes/characteristics of flow-objects, activities or flows. Numerical properties should remain flexible in relation to what they refer to (e.g. mass per flow unit or mass per unit output of the activity) to avoid locking in to a specific data format. It is useful to distinguish between two types of flow-object properties: Balanceable flow-object properties (properties for which the sum for all input flows must equal the sum for all output flows, such as dry mass, wet mass, water mass, elemental mass, monetary value, person-time) and other (non-balanceable) flow-object properties (e.g. feedstock yields, lifetime, heating values, biodegradability), since the former type is an identifying dimension of the datapoints.
*  *Time*: We follow - for the time being - the limitation of [ecoinvent](http://www.ecoinvent.org/) to only accept datapoints that cover a time period of minimum 1 year. Rather than the relatively complex [OWL-Time ontology](http://www.isi.edu/~hobbs/owl-time.html), the most simple ontological notation is probably [prov](https://www.w3.org/TR/prov-o/):startedAtTime and [prov](https://www.w3.org/TR/prov-o/):endedAtTime using [xsd:dateTime](http://www.datypic.com/sc/xsd/t-xsd_dateTime.html). This should be interpreted as the duration for which the datapoint is valid in contrast to the timestamps for data collection and subsequent data handling.
*  [*Location*](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location): Possibility to use [GeoNames](http://www.geonames.org/ontology/documentation.html) or [GeoSPARQL (geospatial ontology)](http://www.opengeospatial.org/standards/geosparql). Heed recommendations from the UNEP/SETAC sub-group on LCIA  regionalization (Chris Mutel).
*  *Author and provenance*: How data is generated? where did it come from? how was it processed? etc. Use [PROV](http://www.w3.org/TR/prov-overview/). 
* *Structured metadata*: Initially, a field is required to distinguish determining products from by-products and wastes. Since the identification of determining products is [algorithm-based](https://consequential-lca.org/clca/determining-or-dependent-co-products/) it may later be possible to make this a non-obligatory field. 

## Clarification of minimum security issues
*  *Priority:* High;
*  *Estimated person-hours:* 5
*  *Volunteer(s)/Candidate(s):* 

*Description of task:* 
This description needs to cover topics such as access control, access monitoring, nefarious code injection, and other relevant security issues.

## Specify storage of source code
*  *Priority:* Done

*Description of task:* Besides the core database BONSAI will store algorithms and software code for estimating missing data, and accessing and working with data. Storing algorithms will allow users to transparently reproduce calculations, reuse algorithms on new data and develop derived algorithms with a clear provenance trail.

*Technical specifications:* The BONSAI source code should be made available from this public repository in Github: [BONSAMURAIS](https://github.com/BONSAMURAIS)

## Establish storage for calculated product footprints
*  *Priority:* Low;
*  *Estimated person-hours:* 5
*  *Volunteer(s)/Candidate(s):* Marie de Saxcé

*Functional specifications:* Although product footprints may be produced on the fly from the the Direct Requirements Matrix, the calculated footprints may need to be stored (temporarily) to allow more speedy access.

*Technical specifications:* Provide a store for calculated [product footprints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-footprint) in a form that makes them quickly accessible for web-queries, e.g. as csv files.