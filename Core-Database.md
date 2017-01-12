### Core database

The core database can be described as an RDF triplestore, containing data (amounts, units and uncertainty) on the [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Objects, activities and flows can have [properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property).

This implies that each datapoint is defined in terms of its [flow-properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), its object and its activity. Furthermore, the data on each flow can depend on the time and [location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and for flows occurring in the future, also on the macro-economic scenario (to distinguish between data belonging to different future scenarios).

Summarising, the necessary identifiers for each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) (beyond system model and versioning) are Activity, Flow, Flow-property, Time, Location, and Macro-economic scenario.

Furthermore, metadata can be assigned to each identifier and each datapoint (e.g. author and provenance, and text descriptions, or standardised metadata as defined e.g. in the [ecospold](http://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) format).

Each temporal (annual) instance of the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data) (flow-properties, objects and activities) of BONSAI can be understood as a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table) (SUT): a matrix of flows of objects in and out of activities. Traditionally, the objects in a SUT are limited to products and the [flow property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property) limited to monetary value, but in BONSAI the objects may also be environmental, i.e. without economic value, and the flow-properties may be physical (dry mass, wet mass, water mass, elemental mass, or person-time). A SUT represents data for individual activities before any linking or other data manipulation. This represents the raw starting point for product system algorithms that link the individual activity data into product systems, as represented by a [Direct Requirement Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirement-table).

### Data input, quality management and editing

The database will be open for additions and annual updates of national [Supply Use Tables](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table), trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently.

Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

Version-control using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

### Calculation of [Product Footprints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-footprint)

A Product footprint (the potential environmental impacts of a product system) is calculated by multiplying the impacts from each activity in the database by a vector of scaling factors. These scaling vectors (collectively known as the [Leontief inverse](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#leontief-inverse)) can be calculated by matrix inversion of the [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirement-table). A Direct Requirements Table is constructed from a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table) ([raw data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#raw-data)) by applying product system algorithms (collectively described as a [system model](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#system-model)) for filling of data gaps, handling of constraints, elimination of by-products, and activity-specific and system-wide balancing of all balanceable properties. Mis-balances are initially stored as work-items, minimising the use of re-balancing algorithms and postponing them to the end of the workflow.

All applied algorithms are stored under open source license.

-----------------------------------------------------

(The picture below is a very early draft showing a graphical representation of the BONSAI data flow. It needs to be updated).

[[https://github.com/BONSAMURAIS/bonsai/wiki/media/proof-of-concept.png|alt=proof-of-concept]]

### Main distinguishing features of BONSAI
*  Low barrier to data entry supported by an open data review process;
*  Completeness of data,  obtained by integrating Multiregional Input Output (MRIO) and detailed process-based data;
*  The natural language query interface for final product footprints;
*  The transparency of the underlying data and routines;
*  The modular approach to software design

***

### Contents

The following pages are dedicated to the fundamental tasks for the completion of the Beta version.
*  [Data Storage](Data Storage)
*  [Working plan](Working Plan)
*  [Data integration](Data Integration)

Some of the Core Database Architecture tasks belong entirely or in part to Working Groups and the respective Work Packages. In this case, the task description in the Work Package is not reproduced and will instead refer to the Core Database Architecture's pages. The Working Groups are distributed over 3 action areas:

**Harvest data** work packages:  
[Input Output Framework](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#input-output-framework)  
[Big Data harvesting](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#big-data-harvesting)  
[Data Provider Interface](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#data-provider-interface)  

**Ensure data quality** work packages:  
[Global Impact Assessment](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#global-impact-assessment-ia)  
[Uncertainty](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#uncertainty)  
[Validation](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#validation)  
[Data review](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#review)  

**Make data usable** work packages:  
[Product System Algorithms](https://github.com/BONSAMURAIS/bonsai/wiki/Make%20Data%20Usable#product-system-algorithms)  
[Data Access](https://github.com/BONSAMURAIS/bonsai/wiki/Make%20Data%20Usable#data-access)  
[User Communities](https://github.com/BONSAMURAIS/bonsai/wiki/Make%20Data%20Usable#user-communities) 

