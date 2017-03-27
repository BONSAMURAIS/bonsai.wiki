*Please insert new items in alphabetic order. Thank you.*

#### Activity:  
Making or doing something, including both human activities (production, consumption, and market activities, as well as accumulation of stocks) and environmental mechanisms (e.g. radiative forcing, deposition, pollination), irrespective of their economic significance. Synonym used outside of BONSAI context: Process.
#### API:  
An Application Programming Interface is a set of subroutine definitions, protocols, and tools for building software for communication between separate software components.
#### Core data:  
Set of all the [datapoints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) in the core database.  
#### Core database:
The core database can be described as a triplestore, containing data (amounts, units and uncertainty) on the [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). Objects, activities and flows can have [properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property).
#### Datapoint: 
Quantification of a specific property of a specific [object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object), [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) or [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow); geographically and temporally specified. Has amount, unit and uncertainty.  
#### Direct Requirements Table: 
A matrix of [flows](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) between [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), with activities as columns and objects as rows. Traditionally, the objects are limited to [products](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product), but in BONSAI the objects may also be environmental, i.e. without economic value. The matrix is a linked version of the [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut), representing a linear, homogeneous steady-state model of the economy and the environment, where each human activity has only one product output, and all product inputs to a human activity is the product of another human activity, thus providing a linked product system for each product of each human activity. The transformation from Supply Use Table to Direct Requirements Table is described by a [system model](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#system-model).  
#### Exchange:  
See "Flow"
#### Externalities (environmental):   
Monetarised damages caused by a human activity and not included in the product price.  
#### Fixed property:  
A [flow-property](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow-properties) that is stable across all identifying dimensions, and which therefore need only to be stored once for the [object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) or [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) it belongs to, separately from the individual [datapoints](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint).  
#### Flow:  
Causal, directional exchange of an object between two [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). The direction of the flow is usually indicated by a sign convention, e.g. negative for inputs and positive for outputs.
#### Flow-properties:  
[Properties](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#property) of flows. This includes balanceable properties, properties for which the sum for all input flows must equal the sum for all output flows e.g. dry mass, water mass, energy, elemental mass, person-time, monetary value (when measured in the same valuation). Other flow-properties may translate between the balanceable properties, e.g. carbon content translating between dry mass and elemental mass of carbon, price per weight translating between mass and monetary property. Other flow-properties that are not balanceable may be fixed properties of e.g. the substance (chemical properties, etc.) while others may vary and therefore need to be recorded with the specific datapoint.  
#### Impact:  
Causal, directional relationship between an [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) and an environmental issue of concern.  
#### Leontief Inverse:  
A matrix of scaling factors for [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) and [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object), representing the amount of units of each activity in a [product system](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-system) that is required in order for this product system to produce one unit of each of the objects in this table. The Leontief inverse is calculated by matrix inversion of the [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table) that represents the product system.  
#### Location:  
Geographical point, line or face.  
#### Macro-economic scenario:  
Socioeconomic metadescription/narrative that is used to produce internally consistent instances of datapoints for future time periods. In the [ecoinvent terminology](http://www.ecoinvent.org/files/dataqualityguideline_ecoinvent_3_20130506.pdf), it is a specification of the surrounding narrative that the modelling fits into (not a version issue). It is the identifier that allows to express e.g. that this data represents Amsterdam in 2 years with less growth, and then another scenario represents Amsterdam in 2 years with other conditions. Raw data are always in the past, but forecasting needs to be stored with the additional scenario name or tag that corresponds to it.
#### Metadata:  
Any attribute/description of a [flow](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) that is _not_ necessary to define a [datapoint](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#datapoint) (e.g. copyright holder, data source, ...), i.e. everything which is not the number, unit, uncertainty or necessary identifier of a datapoint. Complement to the [core data](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#core-data).  
#### Object:  
Entity that is able to be exchanged between two activities, produced or consumed by activities, or stored within an activity (stock).  
#### Product:  
[Activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) output with a positive either market or non-market value (utility). Sub-divided in goods (tangible products) and services (intangible products). Examples of products with a non-market value: Household childcare; internal by-products that later are transformed to products with a market value. Products of one activity can be intermediate inputs to another activity.
#### Product footprint:  
Potential environmental [impacts](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#impact) of a product system expressed in amounts of one or more impact indicators. An impact indicator may be equivalent to an [object](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) representing an environmental issue of concern. The footprint of a product can be calculated by multiplying the corresponding [flows](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of that object from each [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) in a product system by the scaling factors for the product in the [Leontief Inverse](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#leontief-inverse) and summing over these multiplied numbers. Synonyms: Environmental profile; Eco-balance; Life cycle impact assessment result.
#### Product system:  
System of consecutive and interlinked [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) which models the production, use and final disposal of a product. Can be represented in a Direct Requirements Table, which represents as many product systems as it has products.  
#### Production function:  
The inputs and outputs of an [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), given per product output.  
#### Property:  
Attributes/characteristics of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object), [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) or [flows](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow).  
#### Raw data:  
Data that cannot be traced further back as derived from other data. Non-raw data are defined by their explicit traceability: "From what other data was this data calculated?" If you cut the explicit connection, then such data becomes raw data again (which is of course not desirable).  
#### Supply Use Table (SUT):  
A matrix of [flows](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) of [objects](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#object) in and out of [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity), with activities as columns and products as rows. Formally, this is called a make-use table. Traditionally, the objects are limited to [products](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product), but in BONSAI the objects may also be environmental, i.e. without economic value. The SUT represents data for individual activities before any linking or other data manipulation. It this represents the raw starting point for product system algorithms that link the individual activity data into [product systems](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-system), as represented by the [Direct Requirements Matrix](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-matrix).  
#### Stock:  
The accumulated input minus the accumulated output of a stock accumulation [activity](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity). 
#### System model:  
A conceptual model describing a procedure for linking [activities](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#activity) through their [flows](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#flow) to form [product systems](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#product-system), or more generally for transforming a [Supply Use Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut) to a [Direct Requirements Table](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#direct-requirements-table). Synonyms used in input-output economics: Technology model/assumption/construct.  

References to existing ontologies:
*  Pauliuk, Majeau-Bettez, Mueller, and Hertwich (2015): "[Toward a Practical Ontology for Socioeconomic Metabolism](http://onlinelibrary.wiley.com/doi/10.1111/jiec.12386/abstract)",  Journal of Industrial Ecology.

*  Weidema, Schmidt, Fantke, and Pauliuk (2017). "On the boundary between economy and environment in Life Cycle Assessment" Forthcoming in International Journal of Life Cycle Assessment.

*  The schema for OpenLCA is documented [here](http://greendelta.github.io/olca-schema)

*  External link to example on documentation of flow-properties and unit conversion: [http://greendelta.github.io/olca-schema/html/FlowPropertyFactor.html](http://greendelta.github.io/olca-schema/html/FlowPropertyFactor.html)



