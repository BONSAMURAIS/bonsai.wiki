This page describes the specific background tasks necessary to support data integration in BONSAI. 

Contents    
[Principles of data input, quality management and editing](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#Principles-of-data-input-quality-management-and-editing)  
[Classification and correspondance tables](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#classifications-and-correspondence-tables)  
[Version control](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#version-control)   

***
## Principles of data input, quality management and editing

The database will be open for additions and annual updates of national [Supply Use Tables](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary#supply-use-table-sut), trade data, as well as individual flow/activity data.

The requirements on data will be kept as low as possible to stimulate data supply. Quality of the data will instead be scored and reviewed subsequently; see [Data review](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#data-review). Conflicting data sources will be allowed to co-exist, allowing algorithms for quality scoring and consolidation to provide thresholds for temporary inclusion/exclusion and to derive preferred datapoints.

[Version-control](https://github.com/BONSAMURAIS/bonsai/wiki/Data%20Integration#version-control) using timestamps will allow editing, both at datapoint level and batch-editing of larger selections of datapoints.

***
## Classifications and correspondence tables
*  *Priority:* Intermediate
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):* Stefano Merciai, Chris Davis

*Functional specifications:* The integration of object/activity flow data at many different levels of (dis-)aggregation, within the framework of national supply-use tables, which each may have their own native classification, requires the use and maintenance of correspondence tables that can translate between the different names and classifications of flow-objects, activities and properties. 

To allow continuous development, further disaggregation of the initial classification shall be possible whenever needed to accommodate data that represent a specific part of a lowest–level class. In this way, the classification will develop over time towards increasing detail. A “not classified elsewhere” class, should be available whenever relevant (i.e. when the existing classes are not logically exhaustive). This will also allow establishing correspondence between classifications with overlapping definitions. For example, a class X in one classification covering items A and B and a class Y in another classification covering items B and C can be matched by defining separate classes for A, B and C, so that class X can be expressed as an aggregated class of A and B and class Y an aggregated class of B and C. 

As far as possible, freedom shall be kept in meaning and definitions. Example: "Waste" can be defined (and tagged) in different ways by different users. Best practice will be to avoid using such terms in classifications and instead apply a flexible definition that relates to properties, which is then used as an identifier, e.g., using price as identifier for waste: waste when negative, and positive when it is a by-product.

Product classifications: It would be natural to start from the CPC classification, and add classes from classifications in current use by national statistical agencies. A detailed list of all products listed on Wikipedia, although without any hierarchy, has been developed by productontology.org. This could possibly be used as a starting point for a bottom-up-approach to classification, using text mining tools for discovering class relations (for example, advanced text mining of the Wikipedia page on “hammer” may allow classifying hammers under either “hand tool” or “power tool”). Product classifications should not be used to imply the extent of complementarity and substitutability between products (Example: a sofa in the couch market). Such cross-elasticity information should be stored as product-by-product relations, separately from product names.

Classification of flow-objects beyond products (i.e. for flows outside the technosphere): A possible starting point for ecosystem services could be the CICES classification. For substance flows, the ecoinvent classification may be a starting point.

Activity classifications: For human activities, it would be natural to start from the [ISIC Rev. 4](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27), and add classes from classifications in current use by national statistical agencies, adding also market activity datasets (in the ecospold format, the name of such datasets will begin with “market for …” referring to the commodity name) and import, export and re-export activities (in the ecospold format, the name of such datasets will be identical to the commodity name but with the additions “, import[ from X]”, “, export[ to X]” and “, re-export[ to X]” where the content of the square brackets is optional and X signifies the geography of origin or destination, respectively. For activities beyond the technosphere, the environmental mechanisms modelled by current impact assessment methods should be covered, including those in currently applied fate models, exposure models and effect models. 

*Technical specifications:* Users should be allowed to add their own classifications. Assistance for automatic creation of correspondence to the existing classification should be developed. Check if we can integrate features from existing reconciliation tools, e.g. [OpenRefine](https://github.com/OpenRefine) (particularly the clustering tools, see especially [Clustering in depth](https://github.com/OpenRefine/OpenRefine/wiki/Clustering-In-Depth)).

Whenever a new user-suggested class does not have a direct correspondence to one or more existing classes, the user is required to identify an existing class to which the newly suggested class is a sub-class.

Property classifications: Since there is no property that is common to all flow-objects or flows, the Direct Requirements Table that is used for producing the Leontief inverse needs to be produced in hybrid units. This requires that for each flow, a property must be defined as the natural property to be used for the hybrid Direct Requirements Table.

***
## Version control  
(text to be added)






