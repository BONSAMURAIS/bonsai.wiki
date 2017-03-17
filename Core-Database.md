This page describes the Core database, data input and data output in the BONSAI project.

Content  
[Core database](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#core-database)  
[Data input](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#data-input)  
[Data output](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#data-output)  
[BONSAI development stages](https://github.com/BONSAMURAIS/bonsai/wiki/Core-Database#bonsai-development-stages)  

### Core database

The core database can be described as an RDF triplestore, containing data (amounts, units and uncertainty) on the [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Objects, activities and flows can have [properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property).

This implies that each datapoint is defined in terms of its [flow-properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), its [object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) and its [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Furthermore, the data on each [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) can depend on the time and [location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and for flows occurring in the future, also on the [macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario) (to distinguish between data belonging to different future scenarios).

Summarising, the necessary identifiers for each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) (beyond system model and versioning) are Activity, Flow, [Flow-property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), Time, [Location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and [Macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario).

Furthermore, metadata can be assigned to each identifier and each datapoint (e.g. author and provenance, and text descriptions, or standardised metadata as defined e.g. in the [ecospold](http://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) format).

Each temporal (annual) instance of the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data) (flow-properties, objects and activities) of BONSAI can be understood as a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) (SUT): a matrix of flows of objects into and out of activities. Traditionally, the objects in a SUT are limited to products and the [flow property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property) limited to monetary value, but in BONSAI the objects may also be environmental, i.e. without economic value, and the flow-properties may be physical (dry mass, wet mass, water mass, elemental mass, or person-time). A SUT represents data for individual activities before any linking or other data manipulation. This represents the raw starting point for product system algorithms that link the individual activity data into product systems, as represented by a [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table). 

The task of setting of the core database is described on the Wiki page [Data Storage](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Storage).

### Data input 
#### Quality management and editing

The database will be open for additions and annual updates of national [Supply Use Tables](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table), trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently.

Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

Version-control using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

The Task corresponding to filling the core database is described on the Wiki page [Data Integration](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Integration).

### Data output
#### [Product Footprints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-footprint)

A Product footprint (the potential environmental impacts of a product system) is calculated by multiplying the impacts from each activity in the database by a vector of scaling factors. These scaling vectors (collectively known as the [Leontief inverse](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#leontief-inverse)) can be calculated by matrix inversion of the [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table). A Direct Requirements Table is constructed from a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) ([raw data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#raw-data)) by applying product system algorithms (collectively described as a [system model](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#system-model)) for filling of data gaps, handling of constraints, elimination of by-products, and activity-specific and system-wide balancing of all balanceable properties. Mis-balances are initially stored as work-items, minimising the use of re-balancing algorithms and postponing them to the end of the workflow.

All applied algorithms are stored under open source license.

### Main distinguishing features of BONSAI
*  Low barrier to data entry supported by an open data review process;
*  Completeness of data,  obtained by integrating Multiregional Input Output (MRIO) and detailed process-based data;
*  The natural language query interface for final product footprints;
*  The transparency of the underlying data and routines;
*  The modular approach to software design


### BONSAI development stages

The three diagrams below give a graphical representation of the different stages of the BONSAI development 
- The BONSAI state of the art (party proprietary softwares and formats currently in use by some members of the development community):  
[[https://cloud.githubusercontent.com/assets/25055429/24054362/362232cc-0b3c-11e7-95bb-f0ad206e6560.png]]  
- How the BONSAI beta-version will look like:
[[https://cloud.githubusercontent.com/assets/25055429/24054365/3828f074-0b3c-11e7-9222-31d109006f87.png]]  
- How the final version of BONSAI will look like:
[[https://cloud.githubusercontent.com/assets/25055429/24054369/39fcedd8-0b3c-11e7-97b3-cb8e1643b3c0.png]]  




