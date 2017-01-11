
# Core Database Architecture

The idea behind BONSAI will *not* be repeated here. For a general introduction, see the BONSAI [website](https://bonsai.uno/).


### Core database

The core database can be described as an RDF triplestore, containing data (amounts, units and uncertainty) on the flow of objects between activities. Objects, activities and flows can have properties.

For definitions of each of these terms, see the [Glossary](glossary).

This implies that each datapoint is defined in terms of its flow-property, its object and its activity. Furthermore, the data on each flow can depend on the time and location, and for flows occurring in the future, also on the macro-economic scenario (to distinguish between data belonging to different future scenarios). 

Summarising, the necessary identifiers for each datapoint (beyond system model and versioning) are Activity, Flow, Flow-property, Time, Location, and Macro-economic scenario. 

Furthermore, metadata can be assigned to each identifier and each datapoint (e.g. author and provenance, and text descriptions, or standardised meta-data as defined e.g. in the [ecospold](http://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) format).

The argument for using RDF is that this provides the largest flexibility in designing data structures, which is not the case in relational or object based data structures. The triples combine to create a graph of data that has no predetermined boundaries. The graph is also not limited by any predetermined structure beyond the structure of the triples. Data can be added without the need to know the resulting graph structure. 

Data in RDF format, i.e. data of a semantic mediawiki, can easily be exported in other formats like CSV and JSON. This enables an semanic mediawiki to serve as a data source for other applications, or to take over the role that a relational database would normally play. A JSON API is available for querying and accessing dataset information also in RDF format (see [CKAN](http://ckan.org/features/#store)).

Each temporal (annual) instance of the core data (flow-properties, objects and activities) of BONSAI can be understood as a Supply Use Table (SUT): A matrix of flows of objects in and out of activities. Traditionally, the objects in a SUT are limited to products and the flow-property limited to monetary value, but in BONSAI the objects may also be environmental, i.e. without economic value, and the flow-properties may be physical (dry mass, wet mass, water mass, elemental mass, or person-time). A SUT represents data for individual activities before any linking or other data manipulation. It this represents the raw starting point for product system algorithms that link the individual activity data into product systems, as represented by a Direct Requirements Matrix.

### Data input, quality management and editing

The database will be open for additions and annual updates of national supply-use tables, trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently.

Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

Version-control using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

### Calculation of Product Footprints

For definitions of terms, see the [Glossary](glossary).

A “Product footprint” (the potential environmental impacts of a product system) is calculated by multiplying the impacts from each activity in the database by a vector of scaling factors. These scaling vectors (collectively known as the Leontief Inverse) can be calculated by matrix inversion of the Direct Requirements Table. A Direct Requirements Table is constructed from a Supply Use Table (raw data) by applying product system algorithms (collectively described as a "system model") for filling of data gaps, handling of constraints, elimination of by-products, and activity-specific and system-wide balancing of all balanceable properties. Mis-balances are initially stored as work-items, minimising the use of re-balancing algorithms and postponing them to the end of the workflow.

All applied algorithms are stored under open source license.

-----------------------------------------------------

(The picture below is a very early draft showing a graphical representation of the BONSAI data flow. It needs to be updated).

{{:proof-of-concept.png?800|}}
[[https://github.com/BONSAMURAIS/bonsai/wiki/blob/master/media/proof-of-concept.png|alt=proof-of-concept]]
The following pages are dedicated to the fundamental tasks for the completion of the Beta version. 


*  [Data addition](data_addition)

*  [Data integration](data_integration)

Some of the Core Database Architecture tasks belong entirely or in part to Working Groups and the respective Work Packages. 
In this case, the task description in the Work Package is not reproduced and will instead refer to the Core Database Architecture's pages.

### Main distinguishing features of BONSAI


*  Low barrier to data entry supported by an open data review process;

*  Completeness of data,  obtained by integrating Multiregional Input Output (MRIO) and detailed process-based data;

*  The natural language query interface for final product footprints;

*  The transparency of the underlying data and routines;

*  The modular approach to software design

