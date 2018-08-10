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

*Functional specification*: Establish a maintainable and expandable [core triplestore](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#core-database) able to be filled with a limited amount of preliminary data showing application examples of the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data) and [metadata](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#metadata). 

The argument for using the [RDF](https://www.w3.org/TR/rdf11-primer/) triple format (subject - predicate - object) and storing data as separate datapoints ([flow-object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object), [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow)) is that this provides the largest flexibility in designing data structures, which is not the case in relational or object based data structures. At the same time, the format can be interpreted by a computer, which is not the case with raw data (plain text). The RDF format (subject - predicate - object) can be used to relate a subject to an object through the predicate, e.g., "Production of 1 kg steel - has input of - 2 kg coal". Such triples combined create a graph of data that has no predetermined boundaries. The graph is also not limited by any predetermined structure beyond the structure of a triple. This is a crucial feature of the RDF format. The creator of the graph is not required to know the resulting data structure before starting to add information to it. Metadata can be stored as [graphs](https://en.wikipedia.org/wiki/Named_graph) and as [property paths queries](https://jena.apache.org/documentation/query/property_paths.html). These allow traversing a network of facts until some sort of terminating condition is met.

Each flow-object dimension must have only one unit type. One balanceable flow-object property must be defined as the natural property for each flow-object.

To apply e.g. contribution analysis on the calculated footprints, not only raw data need to be stored, but also the linked data (the Direct Requirements Matrices) needs to be stored.

*Technical specifications:*

A potential data management service for this purpose is CKAN (Comprehensive Knowledge Archive Network). It is a data management system that provides tools to streamline publishing, sharing, finding and using data. The cKan API (Application Programming Interface) uses:

*  RDF (Resource Description Framework)

*  SPARQL (SPARQL Protocol and RDF Query Language): The query language of the Semantic Web. A variety of systems exist that use mapping strategies between RDF and relational models to expose relational data to SPARQL queries.

*  OWL (Web Ontology Language): The schema language, or knowledge representation (KR) language, of the Semantic Web. OWL enables you to define concepts composably so that these concepts can be reused as much and as often as possible. Composability means that each concept is carefully defined so that it can be selected and assembled in various combinations with other concepts as needed for many different applications and purposes.

For another example of RDF database development see [Bio2RDF](https://github.com/bio2rdf/bio2rdf-scripts/wiki).

Another example that fulfils the triple store requirements is: http://graphql.org

Consider placing the triple-store on [IPFS](https://ipfs.io/). IPFS was developed out of http://dat-data.com - where the second focuses specifically on scientific data (see https://github.com/ipfs/faq/issues/119 and the discussion near the end of https://github.com/ipfs/ipfs/issues/36 )

## Specify minimum core data and metadata formats
*  *Priority:* High;
*  *Estimated person-hours:* 70
*  *Volunteer(s)/Candidate(s):* @cfrancois7 Cyril François, professional data management service providers

*Functional specifications:* Provide further specifications for the formats of:  
*  [Datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint):  
   - Amount  
   - Unit  
   - Uncertainty  
   - Property-relation  
*  The 6 (or 7) identifying data dimensions of each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint):  
      [Activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity)  
      [Flow-object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object)  
      [Property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property)  
      [Location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location)  
      Time  
      [Macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario)  
      [Provenance status](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#provenance-status)
*  [Metadata](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#metadata):  
     Author  
     Provenance  
     Structured metadata  
     Free text  

*Technical specifications:*
We should use as much as possible the same specifications as in the [ecoSpold2 format](https://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) and generally accepted standards, using as far as possible generally used [web-ontologies](https://en.wikipedia.org/wiki/Ontology_(information_science)):  
*  *Amount*: Floating point numbers xsd:[float](https://www.w3.org/TR/xmlschema11-2/#float). Note also that ecoSpold2 has the option of providing a @mathematicalRelation that defines a mathematical formula which can also contain variables and which will fill the value of the @amount if @isCalculatedAmount is TRUE. In ecoSpold2 the formula are defined by a sub-set of the [OpenFormula standard](https://en.wikipedia.org/wiki/OpenFormula). Other RDF-related formula standards are described on the Wikipedia-page for [MathML](https://en.wikipedia.org/wiki/MathML).   
*  *Units*: Units types and unit conversions shall be defined. Possibly use: [QUDT (Quantity, Unit, Dimension and Type ontology)](http://www.qudt.org/). Particular attention should be paid to currency conversions because currency values change over time (inflation-correction) and currency exchange rates exist in both nominal and purchasing power corrected versions. Different valuations (basic price, producers' price, purchasers' price) may be seen as a unit issue or as different (but related) properties. 
*  [*Properties*](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property): Numerical properties should remain flexible in relation to what they refer to (e.g. mass per flow unit or mass per unit output of the activity) to avoid locking in to a specific data format. It is useful to distinguish between two types of properties: balanceable properties (properties for which the sum for all input flows must equal the sum for all output flows, such as dry mass, wet mass, water mass, elemental mass, monetary value, person-time) and other (non-balanceable) properties (e.g. feedstock yields, lifetime, heating values, biodegradability), since the former type is an identifying dimension of the datapoints.
*  *Time*: We follow - for the time being - the limitation of [ecoinvent](http://www.ecoinvent.org/) to only accept datapoints that cover a time period of minimum 1 year. Possibly use [OWL Time (time ontology)](http://www.isi.edu/~hobbs/owl-time.html).
*  [*Location*](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location): Possibility to use [GeoSPARQL (geospatial ontology)](http://www.opengeospatial.org/standards/geosparql). Heed recommendations from the UNEP/SETAC sub-group on LCIA  regionalization (Chris Mutel).
*  *Author and provenance*: How data is generated? where did it come from? how was it processed? etc. Possibility to use [PROV](http://www.w3.org/TR/prov-overview/), [Dublin Core](http://dublincore.org/), [PROV](http://www.w3.org/TR/prov-overview/), [VoID](http://www.w3.org/TR/void/), [SKOS](http://www.w3.org/2004/02/skos/)
* How to differentiate 0 from non-available data ("not available") in RDF format?
* *Structured metadata*: Initially, a field is required to distinguish determining products from by-products and wastes. Since the identification of determining products is [algorithm-based](https://consequential-lca.org/clca/determining-or-dependent-co-products/) it may later be possible to make this a non-obligatory field. 

## Clarification of minimum security issues
*  *Priority:* High;
*  *Estimated person-hours:* 5
*  *Volunteer(s)/Candidate(s):* Marie de Saxcé, ckan

*Description of task:* 
NOTE: This description needs to be complemented on topics such as access control, access monitoring, nefarious code injection, and other relevant security issues.
*  The Web and DB can be on same server but we recommend separation for security reasons so DB is not publicly available.
*  As well as the production servers above we would also recommend creating a staging environment so any new development work can be tested prior to deploying to the live environment. This staging environment can use lower specification hardware but the configuration should obviously mirror the production environment.

*Technical specifications:* cKan recommends a city level portal with lower traffic levels:
*  2 * Servers with 2GB of RAM (Web and DB/solr)
*  80GB hard drive on both. (You may want more storage on the Web server if you intend to do a lot of file storage)
*  Dual core processors

*  And for the software requirements, ckan recommends: 
      * Ubuntu 14.04 64bit (deb package available). Redhat/Centos have also been tested and all main linux distributions should work.
      * For the Web server: Apache, Nginx, for https and caching, Python 2.7.x
      * For the DB server: Tomcat/Jetty + Solr, Postgres 9.3 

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



