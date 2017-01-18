### Contents
[Requirements for beta version] (https://github.com/BONSAMURAIS/bonsai/wiki/Working-plan#requirements-for-beta-version)  
[*Task 1: Setting the core database Architecture*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-1-setting-the-core-database-architecture)  
[*Task 2: Fill the RDF store*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-2-fill-the-rdf-store-input-output-framework)  
[*Task 3: Allow for data upload*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-3-allow-for-data-upload-data-provider-interface)  
[*Task 4: Add a query interface*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-4-add-a-query-interface-data-access)  
[*Task 5: Global impact assessment*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-5-global-impact-assessment)  
[*Task 6: Product System Algorithms*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-6-product-system-algorithms)  
[*Task 7: Footprint query Interface*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-7-footprint-query-interface-data-access)  
[*Task 8: Testing*](https://github.com/BONSAMURAIS/bonsai/wiki/Working%20Plan#task-8-testing)  
[Access requirements beyond the beta version](https://github.com/BONSAMURAIS/bonsai/wiki/Working-plan#access-requirements-beyond-the-beta-version)  
[Longer term](https://github.com/BONSAMURAIS/bonsai/wiki/Working-plan#longer-term-introduce-bonsai-core-data-and-product-footprint-data-into-wikipedia)  

## Requirements for beta version
Start month 1  
End month 6  
Person/months 16  

*Objectives*: Ensure that the BONSAI core database architecture is functional, and that a BONSAI beta version is available that implements all primary features. The beta version provides a basis for the commercialization of the BONSAI add-ons and stimulates further open source contributions by the developer community.  

*Description of work*:  
#### Task 1 Setting the core database Architecture   
The core database is a Resource Description Framework (RDF) triplestore, containing datapoints (amount, unit and uncertainty) on the flow of objects between activities. Objects, activities and flows can have properties. This implies that each datapoint is defined in terms of its flow-properties, its object and its activity. Furthermore, the data on each flow can depend on the time and location, and for flows occurring in the future, also on the macro-economic scenario (to distinguish between data belonging to different future scenarios). RDF is the data modeling language for the Semantic web (e.g Wikipedia). The argument for using RDF is that this provides the largest flexibility in designing data structures, which is not the case in relational or object based data structures. At the same time, a computer can interpret the format, which is not the case with raw data (plain text). Correspondence tables will be developed allowing the integration of different data sources (e.g. supply-use tables) with different native classifications of objects, activities and properties. In other words, the correspondence tables will define the disaggregation rules for industries, commodities and regions (e.g. industries contained within the textile industry: spinning, weaving, knitting industries etc.).
To set up the database, we might use the Comprehensive Knowledge Archive Network (CKAN). It is an open-source data management system that provides a streamlined way to make open data discoverable and presentable. Each dataset is given its own page with a collection of metadata on a cKan portal. (The CKAN Application Programing Interface uses the RDF data modeling language).   
#### Task 2 Fill the RDF store (Input Output Framework)  
The RDF store should be filled with default Supply-Use Tables (SUT) and default metadata for testing. The raw data (Supply and Use Tables), currently available in CSV tables, will be converted to RDF.  
#### Task 3 Allow for data upload (Data Provider Interface)  
A data format template will be specified to allow users to add data into the RDF store. To further integrate the new data in the existing RDF store, the template will have to specify the 6 dimensions (Amount, Unit, Uncertainty, Time, Location, Macro-economic scenario) corresponding to each datapoint. This way, for example, if the data provided is region-specific when the database only contains country-specific data, then the parser should be able to “relocate” the dataset within the RDF store using the pre-established correspondence tables.   
#### Task 4 Add a query interface (Data Access)  
The query parser on the triplestore will allow users to query the database to extract the data that will be used for the Direct Requirement Matrix. The matrix is a linked version of the Supply Use Table, representing a linear, homogeneous steady-state model of the economy, where each activity has only one product output, and all product inputs to an activity is the product of another activity, thus providing a linked product system for each product of each activity. The SPARQL Protocol and RDF Query Language will be used as the query language of the Semantic Web.  
#### Task 5 Global impact assessment  
At least one impact assessment method will be imported into the triple store.  The impact assessment method describes the impact pathways in the form of mathematical relations between contributors (identified by the inventory data) and final impacts caused.   
#### Task 6 Product System Algorithms  
The Product System algorithms – calculation rules – will be used to calculate product “footprints” from the original unlinked unit process data. The algorithms will be documented and made available as open-source. The first step of this procedure consists in using Linking algorithms to transform the raw data (e.g. Supply Use Table) into a Direct Requirements Matrix (DRM) including the impact assessment vector; the second step consists in calculating the Leontief inverse of the Direct Requirement Matrix to obtain the Product footprints. The Product System Algorithms guarantee mass-balanced systems and provide comparable “footprints”.  
#### Task 7 Footprint query Interface (Data Access)  
The footprint query interface will allow users to obtain footprints from a free text search. To allow for more speedy access, the pre-calculated footprints will be stored in a separate database (could be a relational database). The user should be able to ask a simple free text question like "What is best: A match or a lighter?" The interface then will use fuzzy text matching to find the most likely corresponding pre-calculated footprints for a match and a lighter, using default (functional) units. This implies that semi-automatic matching routines will be developed to assist users in match missing queried object with the closer proxy available in the database. The result page will provide a visualization of the product externalities as a percentage of the product’s price. The footprints query system will also be made available through a mobile phone application.  
#### Task 8 Testing  
Software routines testing and bug fixing on the RDF database and the web interfaces will be carried out through demonstrative applications, while interacting with the open source developer community. This task will allow a progressive move from a preliminary testing version to a more stable basic version. The purpose of this task will be to establish a solid basis for further development of the customized add-ons and the features of the complete version.

## Access requirements beyond the beta version

  * Auto-generated suggestions for improving a specific search may be proposed to the user, such as specifying units, or specifying geography and time.
  * Graphical tools for the Direct Requirement Matrix and Leontief inverse matrix, providing nice visualisations, like Sankey diagrams (examples by [Brandon Kuczenski](http://www.slideshare.net/brandon_kuczenski/antelope-a-web-service-for) or [Google](https://developers.google.com/chart/interactive/docs/gallery/sankey) or [pymrio](https://github.com/konstantinstadler/pymrio) (use initially existing tools to the extent possible).
  * Important challenge is to visualise the meaning of negative flows in an intuitive way, e.g. by using name changes instead of sign changes in the user interface.
  * Allow users to extract data from the SUT, using graphical user interface with pre-defined queries. Users only to see the download link.

## Longer term: Introduce BONSAI core data and product footprint data into wikipedia

To introduce BONSAI data into wikipedia, BONSAI could be linked to other general data providers like  [Wolfram Alpha](http://www.wolframalpha.com/participate/factsfigures.html) (open for any additional data source).

