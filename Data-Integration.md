This page describes the specific background tasks necessary to support data integration in BONSAI. 

Contents    
[Principles of data input, quality management and editing](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#Principles-of-data-input-quality-management-and-editing)  
[Classification and correspondance tables](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#classifications-and-correspondence-tables)  
[Version control](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#version-control)   

***
## Principles of data input, quality management and editing

The database will be open for additions and annual updates of national [Supply Use Tables](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut), trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently; see [Data review](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#data-review). Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

[Version-control](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#version-control) using difference files will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

***
## Classifications and correspondence tables
*  *Priority:* Intermediate
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):* Stefano Merciai, Chris Davis

*Functional specifications:* The integration of object/activity flow data at many different levels of (dis-)aggregation, within the framework of national supply-use tables, which each may have their own native classification, requires the use and maintenance of correspondence tables that can translate between the different names and classifications of flow-objects, activities and properties. 

Since there is no property that is common to all flow-objects or flows, the Direct Requirements Table that is used for producing the Leontief inverse needs to be produced in hybrid units. This requires that for each flow, a property must be defined as the natural property to be used for the hybrid Direct Requirements Table.

*Technical specifications:*

*  A [common ontology](glossary) is necessary to facilitate the integration of different data sources. A starting point could be building on existing data structures, such as ecoSpold, ILCD, and the [Minimal ontology pattern for LCA](http://lca-net.com/publications/show/a-minimal-ontology-pattern-for-life-cycle-assessment-data/)
*  It is suggested to keep, as far as possible, freedom in meaning and definitions. Example of "waste": can be defined (and tagged) in different ways by different users. Best practice will be to apply a definition that relates to properties, which is then used as an identifier, e.g using price as identifier for waste: waste when negative, and positive when it is a by-product.
*  It is suggested to avoid making names binding for specific markets (i.e. allow different products to be substitutable, or complementary, on the same market). Example: sofa in the couch market. This information could be stored in a product-by-product table ("Cross-elasticities table").
*  WIOD seems to use [ISIC Rev. 4](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27), although it groups multiple ISIC codes into single codes (are these derived from [KLEMS](http://www.euklems.net/eukISIC4.shtml)? compare [KLEMS codes](http://www.euklems.net/data/09i/sources/readme_09i.txt) to [ISIC Rev. 3](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=2)).
*  Check existing reconciliation tools, e.g. [OpenRefine](https://github.com/OpenRefine) (particularly the clustering tools, see especially [Clustering in depth](https://github.com/OpenRefine/OpenRefine/wiki/Clustering-In-Depth)).

Correspondence tables can take the form of a product's substitutability matrix  
*Technical specifications:* A separate flow-by-flow matrix should store information on complementarity and substitutability between products. 

***
## Version control  
(text to be added)






