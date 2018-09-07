This page describes the principles for the core database.

***
### Core database

The core database can be described as an [RDF](https://www.w3.org/TR/rdf11-primer/) triplestore, containing data (amounts, units and uncertainty) on the [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [flow-objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Activities, flow-objects and flows can have [properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property).

This implies that each datapoint is defined in terms of its [flow-property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), its [flow-object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-object) and its [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Furthermore, the data on each [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) can depend on the time and [location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and for flows occurring in the future, also on the [macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario) (to distinguish between data belonging to different future scenarios).

Summarising, there are six necessary dimensions or identifiers for each [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) (beyond versioning) are Activity, Flow-object, [Flow-property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-property), Time, [Location](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#location), and [Macro-economic scenario](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#macro-economic-scenario). 

Furthermore, metadata/attributes can be assigned to each identifier/dimension and each datapoint (e.g. author and provenance, and text descriptions, or standardised metadata as defined e.g. in the [ecospold](https://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) format).

Each temporal (annual) instance of the core data (flow-properties, flow-objects and activities) of BONSAI can be understood as a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) (SUT): a matrix of flows of flow-objects into and out of activities. Traditionally, the flow-objects in a SUT are limited to products and the [flow property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-properties) limited to monetary value, but in BONSAI the objects may also be environmental, i.e. without economic value, and the flow-properties may be physical (in units of mass (dry, wet, water, or elemental), energy, or person-time). A SUT represents data for individual activities before any linking or other data manipulation. This represents the raw starting point for product system algorithms that fill data gaps and link the data for individual activities into product systems, as represented by a [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table). The linked data can be stored in the same RDF-store as the raw data, distinguished from raw data by their provenance status.

Multiple, competing observations for each datapoint will be allowed for the raw data, distinguished by their provenance. The different steps in the production (from raw data --> SUT --> Direct Requirements Table --> Leontief inverse --> Product footprints) will be stored in separate databases. Relevant parts of the RDF databases may be converted to other database formats when speed of search and calculation makes this desirable.

The task of establishing the core database is described on the wiki page [Data Storage](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Storage).

The Task corresponding to making the core database ready for integrating data of different origins is described on the wiki page [Data Integration](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Integration).

