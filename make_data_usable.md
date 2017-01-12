### Table of contents  
[**Product System Algorithms**](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable/_edit#datasets-interaction-algorithms)  
[Datasets interaction algorithms](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#datasets-interaction-algorithms)  
[Unit converter](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#unit-converter)  
[Uncertainty propagation](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#uncertainty-propagation)  
[Disaggregation routines](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#disaggregation-routines)  
[Re-balancing routines](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#re-balancing-routines)  
[SUT gap-filling & correction routines](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#sut-gap-filling--correction-routines)  
[Generation of custom geographic data](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#generation-of-custom-geographic-data)  
[Markets and marginal production mixes routines](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#markets-and-marginal-production-mixes-routines)  
[**Data access**](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable/_edit#data-access)  
[Query parsel on triplestore](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#query-parsel-on-triplestore)  
[Product footprint query](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#product-footprint-query)  
[Data download](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable#data-download)  
[**User community group**](https://github.com/BONSAMURAIS/bonsai/wiki/make_data_usable/_edit#user-community-group)  

# Product System Algorithms

## Datasets interaction algorithms
*Priority:* Intermediate;  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):* Stefano Merciai, Jannick Schmidt  

*Description of task:* Algorithms handling the interaction between:
*  global and local datasets, e.g. production volume conflicts;
*  datasets for different time periods for now-casting and scenarios forecasting purposes and the temporal linkinkg of data for stock modelling (see "Storing stock data" in [Big Data Harvesting](harvest_data). 
*  the temporal linking of waste treatment datasets, e.g. handles flows between activities with different time periods
*  Handling of temporal delays in impact pathways

*Technical specifications:*

***

## Unit converter
*Priority:* intermediate;  
*Estimated man-hour:* ...  

*Task Description:* 
Raw data may be in mixed units (e.g. monetary, physical, energy). A units ontology is necessary to perform conversions to standard units (kg) and recognize the types of units (mass, energy, etc) being used.

*Technical specifications:*
(needs to be edited)
  * Use property information to estimate from e.g. monetary to physical/energy layer, the property would give the conversion factor (0.1 EUR/MJ electricity from wind)
  * User may submit "patch" to existing data or data that needs to be validated into the existing schema in order to be incorporated.
  * Conversion Factors, property relations. These could be filtered based on the level of detail - search for the industrial sector, then see if specific country is matched, then year. In practice, the SPARQL OPTIONAL with SORT could be used for this - this would prioritize conversion factors that have the most amount of filled data in detail. 
     * Attributes - like assumptions (Dry matter content - transfer coefficients, HHV, grade of ores, supplemental clarifying information). 
     * Extra supporting information to aid with balancing (originating activity -> consuming activity);
     * Macroeconomic data that gives information about how the flows should add up e.g. Country GDP;
   * In principle, the property information should be tied with knowledge about classifications. 

***

## Uncertainty propagation
*Priority:* Itermediate;  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):*  

*Description of task:* Algorithms handling the propagation of uncertainty from raw data to calculated/reconciled data and handling conflicts between flow properties arising when data propagate (e.g. wood density; heating values etc. from supplying activity to receiving activity or vice versa) 

*Technical specifications:*

***
## Disaggregation routines

*Description of task:*
Build disaggregation routines (Hybridization) for industries, commodities, regions (subtracting and filling blank). Example: Match an ILCD unit process dataset to the WIOD classification (as an illustration of the matching with a more detailed classification) and place it in the database as an additional dataset without subtracting it from the sector dataset that it falls under.  

*Technical specifications:* 
Disaggregation would solve problem of misaligned classifications and/or half overlapping classifications between different datasets. (Konstantin has a PIK reference for an algorithm)

***

## Re-balancing routines  
*Priority:* Low;
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):*  

*Description of task:* Routines to combine data from different sources, years, classifications, layers, levels of aggregation in common database; 
Balancing, validation, reprocessing occurring after filtering. Perform mass balance check and avoid double counting(cross check with FAO stats). 
*Technical specifications:* Give feedback to the filtering mechanism.  All balancing (mass and monetary can be done at the same time). But final invertible matrix has to be a hybrid layer in natural units

Store balancing errors as separate vectors (re-balancing only used as last resort).

***
## SUT gap-filling & correction routines  
*Priority:* Intermediate;  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):* Stefano, Konstantin  

*Description of task:*

Routines for reconciling and re-balancing of the disaggregated SUTs, including hSUTs
Make explicit the currently applied procedures to identify missing data and correct errors in SUTs 

Gap-filling algorithms support the creation of complete matrix (do not have to be stored in RDF format): Products and activities breakdown can be done based on countries with detailed data; the format should then be store in RDF as global vectors applicable to all countries. 
Algorithms could be made more sector or country-specific to improve the quality of the estimates.

*Technical specifications:*
*  Analysing results (trace back how the results got generated - which software, which monetary/physical conversion factors, which data and methodological assumptions)
*  Explore and document what is already done, and refine this. (Konstantin and Stefano for exploration; coding: ??). See [Wenz et al 2015](http://dx.doi.org/10.1080/09535314.2014.987731) and [Wood et al 2014](http://www.mdpi.com/2071-1050/7/1/138) to get started.

***
## Generation of custom geographic data  
*Priority:* Low  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):* Chris Mutel  

*Description of task:* 
Implement tool for handling geographical location (e.g. How to define the Rest of the World? Global? or Europe without Switzerland?)

Matching geographically specified data (handling how flows are specified between source and sink activities at different locations, "transforming activity - market - transforming activity" and "environmental mechanism - source/sink mixes - environmental mechanism")

*Technical specifications:*

Example of a [repository](https://bitbucket.org/cmutel/constructive-geometries/overview) that contains the scripts and data needed to build a consistent topology of the world (provinces, countries, and states). It also includes the ability to define recipes to generate custom locations. The repository is a mix of SQL, bash scripts, and Python. See the file [topology-journal.rst](https://bitbucket.org/cmutel/constructive-geometries/src/d8a6026e510a58765e0e2fa2b363d8c0462d0ce7/topology-journal.rst?at=default&fileviewer=file-view-default) for instructions and journal of what was done and why.

***
## Markets and marginal production mixes routines
*Priority:* Low  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):* Bo, Stefan, Konstantin, Stefano  

*Description of task:* 
Routines for markets and marginal production mixes. Identify marginal suppliers as weighted average of the suppliers that can change their capacity.

*Technical specifications:* 
Implement validations required to deal with all possible co-production situations. 
Represent marginal suppliers in matrix form to match SUT. 

***
# Data access

## Query parsel on triplestore
*Priority:* High;  
*Estimated man-hour:* 150  
*Volunteer(s)/Candidate(s):* Chris Davis  

*Functional specifications:* The query parsel should allow users to query the database to extract the data that will be used for the direct requirement matrix. 

*Technical specifications:*
      * Make JSON API available for querying and accessing the RDF store (see [CKAN](http://ckan.org/features/#store). As SQL queries relational databases, SPARQL queries RDF data. The result of a SPARQL query can be a result set (as in SQL) but it can also be RDF graph - subset of the original graph queried.
      * First try: Using R, the WIOD database files were converted to RDF and, placing a [Fuseki server](http://jena.apache.org/documentation/serving_data/) in front, it is possible to query on the RDF database.
     Demonstrate SPARQL queries on RDF store: 
     * [SPARQL by example by Cambridge Semantics](http://www.cambridgesemantics.com/semantic-university/sparql-by-example)
     * [Using SPARQL with Enipedia](http://enipedia.tudelft.nl/wiki/Using_SPARQL_with_Enipedia)
     * [SPARQL Queries for Statistics](https://code.google.com/p/void-impl/wiki/SPARQLQueriesForStatistics)
     * The speed could be a limitation but there are possibilities to reduce the file size.

***

## Product footprint query  
*Priority:* High  
*Estimated man-hour:* 200h according to Eaternity's "Minimal Viable Product" (MVP) (This corresponds to 25 Storypoints (SP) each one corresponding to a day)  
*Volunteer(s)/Candidate(s):* (preliminary) Manuel Klarmann, Dominik Stefancik, Matthias Munder, Jens Hinkelmann  

*Description of task:* It should provide product footprinting from free text search, e.g. "match and lighter" interface. 

It provides, for queries concerning a single product, externalities expressed as a percentage of the price of the product (price = 100%, externality = e.g. 43% on top of price), with uncertainty, presented graphically;   for product comparison, if uncertainty allows a clear statement, provide which option has the smallest footprint (understood as social cost), possibly with an additional graphics as above. If uncertainty does not allow a clear statement: That the uncertainty is too large to say which one has the lowest smallest footprint, with indication of the largest contributor to the uncertainty

*Technical specifications:* Graphics:
  * visualizing the two products side by side.
  * visualizing one product in comparison with the average of all products of the same category (e.g. human vs average of country)
  * visualizing one product in comparison with the best performing 20% of all products of the same category

***

## Data download

*Description of task:* both the raw data and the calculated product footprints shall be available to the general public in an intuitive and easily accessible form.
The data download interface should allow to search, find, display and edit datasets. The interface shouls also allow to download the entire database.

*Technical specifications:*
  * Creation of a SPARQL interface - It should be possible to filter data by license type, in order to look only for open-source information, or only data by a particular user (include reprocessing of data after filtering)
  * interface to show product comparison (e.g. "match vs lighter"): Free text interface with query parser on pre-calculated footprints
  * Extract data from SUT, using graphical user interface with pre-defined queries; users only see the download link
  *  See Research Data Alliance recommendations on [Data citation of evolving data](https://rd-alliance.org/system/files/RDA-DC-Recommendations_151020.pdf).
  * Graphical access to Direct Requirement Matrix and Leontief inverse matrix, using existing user friendly visualizations, like [Sankey diagrams](http://www.sankey-diagrams.com/) or pymrio, visualize the meaning of negative flows in an intuitive way.

***
# User community group

The purpose is to support specific user communities, both within the existing LCA/footprint community and outside (for example in the material flow and economic modelling communities), in designing web-tools for interacting with the basic data of the BONSAI database. A higher number of users increases the interest in maintaintn and improving the database.

The aim is to allow users to specify additional data filters and system algorithms for specific needs (for example, using only data that have been additionally reviewed, algorithms that support specific legal requirements, and commercial add-ons to the otherwise Open Source database). 

*  Address CGE modellers: cross-elasticities can be interesting, dynamic aspects, scenario vs. short-term perturbation
*  Address detailed IAM modellers: MARKAL, IMAGE. 





