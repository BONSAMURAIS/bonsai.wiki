###### Data Storage

##### Establish core data structure

` * //Priority:// High`\
` * //Estimated man-hour:// 70`\
` * //Volunteer(s)/Candidate(s):// Chris Davis, cKan team?`

//Functional specification//: Establish and maintain the core
triplestore and fill it with a limited amount of preliminary data
showing application examples of the 6 identifying dimensions, the data
format (amount, unit, uncertainty), and metadata. Each object dimension
must have only one unit type. One balanceable object property unit must
be defined as the natural unit for each object.

//Technical specifications://

We could use CKAN (Comprehensive Knowledge Archive Network). It is a
data management system that makes data accessible – by providing tools
to streamline publishing, sharing, finding and using data. The cKan API
(Application Programming Interface) uses:

` * RDF (Resource Description Framework): the data modeling language for the Semantic Web. All Semantic Web information is stored and represented in the RDF. The RDF format (subject - predicate - object) can be used to assign to a subject a property stated by the object. e.g. "Production of 1 kg steel - has input of - 2 kg coal". Such triples combined create a graph of data that has no predetermined boundaries. The graph is also not limited by any predetermined structure beyond the structure of a triple. This design enables a crucial feature of the RDF format. The creator of the graph is not required to know the resulting data structure before starting to add information to it. Metadata can be stored as `[`graphs`](https://en.wikipedia.org/wiki/Named_graph "wikilink")` and as `[`property`` ``paths`` ``queries`](https://jena.apache.org/documentation/query/property_paths.html "wikilink")`. These allow you to traversal a network of facts until some sort of terminating condition is met. The triple format allows for utmost flexibility in designing data structures, which is not the case in relational or object based data structures. At the same time, the format can be interpreted by a computer, which is not the case with raw data (plain text).`\
` * SPARQL (SPARQL Protocol and RDF Query Language): The query language of the Semantic Web. It is specifically designed to query data across various systems.`\
` * OWL (Web Ontology Language): The schema language, or knowledge representation (KR) language, of the Semantic Web. OWL enables you to define concepts composably so that these concepts can be reused as much and as often as possible. Composabilitymeans that each concept is carefully defined so that it can be selected and assembled in various combinations with other concepts as needed for many different applications and purposes.`

For another example of RDF database development see
[Bio2RDF](https://github.com/bio2rdf/bio2rdf-scripts/wiki "wikilink").

Another example that fulfills the triple store requirements is for
example: <http://graphql.org>

Consider placing the triple-store on
[IPFS](https://ipfs.io/ "wikilink"). IPFS was developed out of
<http://dat-data.com> - where the second focuses specifically on
scientific data (see <https://github.com/ipfs/faq/issues/119> and the
discussion near the end of <https://github.com/ipfs/ipfs/issues/36> )

------------------------------------------------------------------------

##### Further specification of data format

` *  //Priority:// High;`\
` *  //Estimated man-hour:// 70`\
` *  //Volunteer(s)/Candidate(s):// Chris Davis, cKan team`

//Functional specifications:// Provide further specifications for the
formats of:

` * Core data:`\
`     * Amounts`\
`     * Units`\
`     * Uncertainty`\
` * The 6 identifying data dimensions:`\
`     * Activity`\
`     * Object`\
`     * Property`\
`     * Location`\
`     * Time`\
`     * Macroeconomic scenario `\
` * Metadata:`\
`    * Author`\
`    * Provenance`\
`    * Structured metadata`\
`    * Free text`\
`  * A separate flow-by-flow matrix should store information on complementarity and substitutability between products.`

//Technical specifications:// We should use as much as possible the same
specifications as in the ecoSpold2 format and generally accepted
standards.

` * Units: Units types and unit conversions shall be defined. Particular attention should be paid to currency conversions because currency values change over time (inflation-correction) and currency exchange rates exist in both nominal and purchasing power corrected versions. Different valuations (basic price, producers' price, purchasers' price) may be seen as a unit issue or as different (but related) properties (??). Possibility to use: `[`QUDT`` ``(Quantity,`` ``Unit,`` ``Dimension`` ``and`` ``Type`` ``ontology)`](http://www.qudt.org/ "wikilink")\
` * Properties: Numerical properties should remain flexible in relation to what they refer to (e.g. mass per flow unit or mass per unit output of the activity) to avoid locking in to a specific data format. It may be useful to distinguish between balanceable properties (dry mass, wet mass, water mass, elemental mass, monetary value, person-time) and other properties (e.g. feedstock yields, lifetime, heating values, biodegradability).`\
` * Time: We follow - for the time being - the limitation of `[`ecoinvent`](http://www.ecoinvent.org/ "wikilink")` to only accept datapoints that cover a time period of minimum 1 year. Possibility to use `[`OWL`` ``Time`` ``(time`` ``ontology)`](http://www.isi.edu/~hobbs/owl-time.html "wikilink")`.`\
` * Location: Possibility to use `[`GeoSPARQL`` ``(geospatial`` ``ontology)`](http://www.opengeospatial.org/standards/geosparql "wikilink")`.`\
` * Author and provenance: How data is generated? where did it come from? how was it processed? etc. Possibility to use `[`PROV`](http://www.w3.org/TR/prov-overview/ "wikilink")`, `[`Dublin`` ``Core`](http://dublincore.org/ "wikilink")`, `[`PROV`](http://www.w3.org/TR/prov-overview/ "wikilink")`, `[`VoID`](http://www.w3.org/TR/void/ "wikilink")`, `[`SKOS`](http://www.w3.org/2004/02/skos/ "wikilink")

------------------------------------------------------------------------

##### Storage of source code

` * //Priority:// High`\
` * //Estimated man-hour:// 50`\
` * //Volunteer(s)/Candidate(s):// all developers`

//Description of task:// Besides the core database BONSAI will store
algorithms and software code for estimating missing data, and accessing
and working with data. Storing algorithms will allow users to
transparently reproduce calculations, reuse algorithms on new data and
develop derived algorithms with a clear provenance trail.

//Technical specifications:// The BONSAI source code should be made
available from this public repository in Github:
<https://github.com/BONSAMURAIS>

------------------------------------------------------------------------

##### Storage of calculated product footprints

` * //Priority:// Low;`\
` * //Estimated man-hour:// 5`\
` * //Volunteer(s)/Candidate(s):// Marie de Saxcé`

//Functional specifications:// Essentially, the database only needs to
store raw data and the algorithms used for calculation. In principle,
calculation results and derived data can also be stored, but this would
be redundant and increase database size unnecessarily. The only reason
for storing calculation results (temporarily) is to allow more speedy
access.

//Technical specifications:// Calculated “product footprints” will be
stored in a form that makes them quickly accessible for web-queries,
e.g. as csv files.

------------------------------------------------------------------------

##### Query parsel

` * //Priority:// High;`\
` * //Estimated man-hour:// 150`\
` * //Volunteer(s)/Candidate(s):// Chris Davis`

//Description of task:// It allows users to query the database on the
web interface. It should provide product footprinting from free text
search, e.g. "match and lighter" interface. Just as SQL queries
relational databases, SPARQL queries RDF data. The result of a SPARQL
query can be a result set (as in SQL) but it can also be RDF graph -
subset of the original graph queried.

Example: Using R, is possible to convert the WIOD database files to RDF
and, placing a [Fuseki
server](http://jena.apache.org/documentation/serving_data/ "wikilink")
in front, it is possible to query on the RDF database.

//Technical specifications:// Make JSON API available for querying and
accessing the RDF store (see
[CKAN](http://ckan.org/features/#store "wikilink")).

Demonstrate SPARQL queries on RDF store:

` * `[`SPARQL`` ``by`` ``example`` ``by`` ``Cambridge`` ``Semantics`](http://www.cambridgesemantics.com/semantic-university/sparql-by-example "wikilink")\
` * `[`Using`` ``SPARQL`` ``with`` ``Enipedia`](http://enipedia.tudelft.nl/wiki/Using_SPARQL_with_Enipedia "wikilink")\
` * `[`SPARQL`` ``Queries`` ``for`` ``Statistics`](https://code.google.com/p/void-impl/wiki/SPARQLQueriesForStatistics "wikilink")\
` * The speed could be a limitation but there are possibilities to reduce the file size.`

------------------------------------------------------------------------

##### Clarification of minimum security issues

` * //Priority:// High;`\
` * //Estimated person-hours:// 5`\
` * //Volunteer(s)/Candidate(s):// Marie de Saxcé, ckan`

//Description of task://

` * The Web and DB can be on same server but we recommend separation for security reasons so DB is not publicly available.`\
` * As well as the production servers above we would also recommend creating a staging environment so any new development work can be tested prior to deploying to the live environment. This staging environment can use lower specification hardware but the configuration should obviously mirror the production environment.`

//Technical specifications:// cKan recommends for a city level portal
with lower traffic levels:

` * 2 * Servers with 2GB of RAM (Web and DB/solr)`\
` * 80GB hard drive on both. (You may want more storage on the Web server if you intend to do a lot of file storage)`\
` * Dual core processors`

` * And for the software requirements, ckan recommends: `\
`     * Ubuntu 14.04 64bit (deb package available). Redhat/Centos have also been tested and all main linux distributions should work.`\
`     * For the Web server: Apache, Nginx, for https and caching, Python 2.7.x`\
`     * For the DB server: Tomcat/Jetty + Solr, Postgres 9.3 `
