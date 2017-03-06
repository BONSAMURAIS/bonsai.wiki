Content  
[Core database description]  
[*Corresponding Task 1: Setting the core database Architecture*](https://github.com/BONSAMURAIS/bonsai/wiki/Work%20Plan#task-1-setting-the-core-database-architecture)  
[Data input, quality management and editing]  
[*Corresponding Task 2: Fill the RDF store*](https://github.com/BONSAMURAIS/bonsai/wiki/Work%20Plan#task-2-fill-the-rdf-store-input-output-framework)   
[Data output, product footprints]  
[*Corresponding Task 3: Fill the RDF store*](https://github.com/BONSAMURAIS/bonsai/wiki/Work%20Plan#task-2-fill-the-rdf-store-input-output-framework)  

### Core database

The core database can be described as an RDF triplestore, containing data (amounts, units and uncertainty) on the [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Objects, activities and flows can have [properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property).

This implies that each datapoint is defined in terms of its [flow-properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), its [object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) and its [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Furthermore, the data on each [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) can depend on the time and [location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and for flows occurring in the future, also on the [macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario) (to distinguish between data belonging to different future scenarios).

Summarising, the necessary identifiers for each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) (beyond system model and versioning) are Activity, Flow, [Flow-property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), Time, [Location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and [Macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario).

Furthermore, metadata can be assigned to each identifier and each datapoint (e.g. author and provenance, and text descriptions, or standardised metadata as defined e.g. in the [ecospold](http://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) format).

Each temporal (annual) instance of the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data) (flow-properties, objects and activities) of BONSAI can be understood as a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) (SUT): a matrix of flows of objects into and out of activities. Traditionally, the objects in a SUT are limited to products and the [flow property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property) limited to monetary value, but in BONSAI the objects may also be environmental, i.e. without economic value, and the flow-properties may be physical (dry mass, wet mass, water mass, elemental mass, or person-time). A SUT represents data for individual activities before any linking or other data manipulation. This represents the raw starting point for product system algorithms that link the individual activity data into product systems, as represented by a [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table).

*Objectives*: Ensure that the BONSAI core database architecture is functional, and that a BONSAI beta version is available that implements all primary features. The beta version provides a basis for stimulating further open source contributions by the developer community and for obtaining funding for further development.  

*Description of work*:  
#### Task 1 Setting the core database Architecture   
The core database is a Resource Description Framework (RDF) triplestore, containing datapoints (amount, unit and uncertainty) on the flow of objects between activities. Objects, activities and flows can have properties. This implies that each datapoint is defined in terms of its flow-properties, its object and its activity. Furthermore, the data on each flow can depend on the time and location, and for flows occurring in the future, also on the macro-economic scenario (to distinguish between data belonging to different future scenarios). RDF is the data modeling language for the Semantic web (e.g Wikipedia). The argument for using RDF is that this provides the largest flexibility in designing data structures, which is not the case in relational or object based data structures. At the same time, a computer can interpret the format, which is not the case with raw data (plain text). Correspondence tables will be developed allowing the integration of different data sources (e.g. supply-use tables) with different native classifications of objects, activities and properties. In other words, the correspondence tables will define the disaggregation rules for industries, commodities and regions (e.g. industries contained within the textile industry: spinning, weaving, knitting industries etc.).
To set up the database, we might use the Comprehensive Knowledge Archive Network (CKAN). It is an open-source data management system that provides a streamlined way to make open data discoverable and presentable. Each dataset is given its own page with a collection of metadata on a cKan portal. (The CKAN Application Programing Interface uses the RDF data modeling language).   

### Data input, quality management and editing

The database will be open for additions and annual updates of national [Supply Use Tables](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table), trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently.

Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

Version-control using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

#### Task 2 Fill the RDF store (Input Output Framework)  
The RDF store should be filled with default Supply-Use Tables (SUT) and default metadata for testing. The raw data (Supply and Use Tables), currently available in CSV tables, will be converted to RDF. 

### Calculation of [Product Footprints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-footprint)

A Product footprint (the potential environmental impacts of a product system) is calculated by multiplying the impacts from each activity in the database by a vector of scaling factors. These scaling vectors (collectively known as the [Leontief inverse](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#leontief-inverse)) can be calculated by matrix inversion of the [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table). A Direct Requirements Table is constructed from a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) ([raw data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#raw-data)) by applying product system algorithms (collectively described as a [system model](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#system-model)) for filling of data gaps, handling of constraints, elimination of by-products, and activity-specific and system-wide balancing of all balanceable properties. Mis-balances are initially stored as work-items, minimising the use of re-balancing algorithms and postponing them to the end of the workflow.

All applied algorithms are stored under open source license.

-----------------------------------------------------

The picture below is a draft showing a graphical representation of the BONSAI data flow. 
- Developing the green structures represent a major investment, 
- Developing the orange structures represent a minor investment,
- The blue structures are the party proprietary softwares and formats that are currently in use by some members of the development community.

[[https://cloud.githubusercontent.com/assets/25055429/21983663/aa7f62ee-dbf2-11e6-9c82-1bc12d42cc06.png]]

### Main distinguishing features of BONSAI
*  Low barrier to data entry supported by an open data review process;
*  Completeness of data,  obtained by integrating Multiregional Input Output (MRIO) and detailed process-based data;
*  The natural language query interface for final product footprints;
*  The transparency of the underlying data and routines;
*  The modular approach to software design



