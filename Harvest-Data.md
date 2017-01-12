### Contents
Input Output Framework  
[Fill the beta version with default SUTs](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#fill-the-beta-version-with-default-suts)  
[Documenting procedures](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#documenting-procedures)   
[Re-balancing routines](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#re-balancing-routines)  
[SUT gap-filling & correction routines](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#sut-gap-filling--correction-routines)  
[Disaggregation routines](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#disaggregation-routines)  
[Classifications and correspondence tables](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#classifications-and-correspondence-tables)  
Big Data Harvesting  
[Data scraping & text mining](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#data-scraping--text-mining)   
[Stock data](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#stock-data)  
Data Provider Interface  
[Upload of Input-Output data](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#upload-of-input-output-data)  
[Upload of process-based data](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#upload-of-process-based-data)  
[Data upload template](https://github.com/BONSAMURAIS/bonsai/wiki/Harvest%20Data#data-upload-template)  

# Input Output Framework

Supply Use Tables (SUTs) are the backbone of BONSAI, guaranteeing that there are default data available for any imaginable product, and that the database covers the entire global economy. Economic SUTs are produced and published by national statistical agencies, typically with 5 years intervals, and with inter- and extra-polation from aggregate data on an annual basis.  

While SUTs directly from national statistical agencies will be an important source of data for BONSAI in the longer run, for the beta version we need to fill the database with relatively high quality data in a short time. The data in the BONSAI database needs to be provided with a fully open license (CC-BY) that allows also commercial use.

## Fill the beta version with default SUTs

*  *Priority:* High;
*  *Estimated man-hour:* 300
*  *Volunteer(s)/Candidate(s):* Stefano, Konstantin, Marie, Michele

*Functional specifications:*
Currently we are investigating the possibility to use [EXIOBASE Multi Regional SUTs](http://www.exiobase.eu/index.php/data-download/exiobase2-year-2007-full-data-set) as a starting point of BONSAI. We are also clarifying copy right issues with [IEA](http://www.iea.org/statistics/) for energy data. Less ideal alternatives could be [WIOD SUTs](http://www.wiod.org/new_site/database/int_suts.htm), open also for commercial use. An alternative could also be to "re-create" EXIOBASE SUTs in cooperation with NTNU.
 
To show the full quality potential of BONSAI it may initially be necessary to have access to a larger pool of data in the short term, which could mean to work in parallel with data that are provided with a more restrictive license, but which are still open for non-commercial use (e.g. EXIOBASE and/or [Eora Multi Regional Input Output table](http://www.worldmrio.com/), both free for universities or grant-funded research). Such more restricted data can be tagged with a reference to the license conditions, stored in same database as the open data, and filtered out for the specific calculations.

*Technical specifications:*
Conversion of SUT to IO table (csv file).
The mapping could be based on countries with more detailed data (look for a presentation on the topic in the last IO-conf). The EORA database is a good example, the SUTs use different product classifications for the different countries reflecting the detail of data collection in each country. 
For the beta-version an option could be to make a very simple back-calculation from WIOD - assuming no by-products exist.

*Questions/Discussions:*

-> see [Discussions](open_discussions) point #4

#### Long-term requirements

*  Store license conditions with data in order to allow filtering data by license type;
*  Establishing procedures for the systematic identification and filling of data gaps;
*  Trade linking:  What is a meaningful linking mechanism? Attributional trade linking (UN Comtrade) can inform about market scopes (size of regional markets), then comes the identification of marginal suppliers. 
*  Identification of data sources to identify marginal suppliers supporting a sientifically robust approach to consequential modeling. For examples, using ecoinvent technology level, cross-elasticity information (products substitutability and complementarity)

***

## Documenting procedures
*  *Priority:* High;
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):* Stefano, Konstantin

*Task Description:*
*  Documenting procedured for back-calculating supply-use data for countries where only direct requirement matrices are available
*  Document and justify procedures for data processing to produce balanced hybrid tables (experiences from EXIOBASE). Make explicit the currently applied procedures to identify and correct missing data. 

*Technical description:*
*  Analysing results (trace back how the results got generated - which software, which monetary/physical conversion factors, which data and methodological assumptions)
*  Explore and document what is already done, and refine this. (Konstantin and Stefano for exploration; coding: ??). See [Wenz et al 2015](http://dx.doi.org/10.1080/09535314.2014.987731) and [Wood et al 2014](http://www.mdpi.com/2071-1050/7/1/138) to get started.


***
## Re-balancing routines  
*Priority:* Low;
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):*  

*Description of task:* Routines to combine data from different sources, years, classifications, layers, levels of aggregation in common database; 
Balancing, validation, reprocessing occurring after filtering. Perform mass balance check and avoid double counting(cross check with FAO stats). 
*Technical specifications:* Give feedback to the filtering mechanism.  All balancing (mass and monetary can be done at the same time). But final invertible matrix has to be a hybrid layer in natural units.
Store balancing errors as separate vectors (re-balancing only used as last resort).

***
## SUT gap-filling & correction routines  
*Priority:* Intermediate;  
*Estimated man-hour:* ...  
*Volunteer(s)/Candidate(s):* Stefano, Konstantin  

*Functional specifications:*
Routines for reconciling and re-balancing of the disaggregated SUTs, including hSUTs.
Make explicit the currently applied procedures to identify missing data and correct errors in SUTs.

*Technical specifications:*
Gap-filling algorithms support the creation of complete matrix (do not have to be stored in RDF format): Products and activities breakdown can be done based on countries with detailed data; the format should then be store in RDF as global vectors applicable to all countries. 
Algorithms could be made more sector or country-specific to improve the quality of the estimates.
***
> The integration of data at many different levels of detail requires algorithms for automatic disaggregation and gap-filling, using global product and activity breakdowns based on industry data sources and data from countries with detailed data.

***
## Disaggregation routines

*Description of task:* Build disaggregation routines (Hybridization) for industries, commodities, regions (subtracting and filling blank). Example: Match an ILCD unit process dataset to the WIOD classification (as an illustration of the matching with a more detailed classification) and place it in the database as an additional dataset without subtracting it from the sector dataset that it falls under. Disaggregation would solve problem of misaligned classifications and/or half overlapping classifications between different datasets. (Konstantin has a PIK reference for an algorithm)

*Technical specifications:* 
* Different options for software-assisted matching of data entries to the existing classifications exist for further investigation, both to classify data input and for querying the database using natural language free-text search.
Semi-automatic matching routines facilitate matching when no correspondence table exists, e.g. [ISDATA search engine](http://enipedia.tudelft.nl/ISDATAsearch.html ).
* Matching is also required when databases have different levels of aggregation (e.g. industry flows and single process data)
*Technical specifications:*Example of translation between numerous industrial classification codes, see [unstats example](http://unstats.un.org/unsd/cr/registry/regdnld.asp?Lg=1). 
*  To deal with synonyms, see [elastic search](https://www.elastic.co/guide/en/elasticsearch/guide/current/using-synonyms.html). 
*  Automated tools may be supplemented by gaming to complete and validate the matchings suggested by the automated tools.

***
## Classifications and correspondence tables
*  *Priority:* Intermediate
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):* Stefano Merciai

*Functional specifications:* The integration of object/activity flow data at many different levels of (dis-)aggregation, within the framework of national supply-use tables, which each may have their own native classification, requires the use and maintenance of correspondence tables that can translate between the different names and classifications of objects, activities and properties. 

Since there is no property that is common to all objects or flows, the Direct Requirements Table that is used for producing the Leontief inverse needs to be produced in hybrid units. This requires that for each flow, a property must be defined as the natural property to be used for the hybrid Direct Requirements Table.

*Technical specifications:*

*  A [common ontology](glossary) is necessary to facilitate the integration of different data sources. A starting point could be building on existing data structures, such as ecoSpold, ILCD [Minimal ontology pattern for LCA](http://lca-net.com/publications/show/a-minimal-ontology-pattern-for-life-cycle-assessment-data/)
*  It is suggested to keep, as far as possible, freedom in meaning and definitions. Example of "waste": can be defined (and tagged) in different ways by different users. Best practice will be to apply a definition that relates to properties, which is then used as an identifier, e.g using price as identifier for waste: waste when negative, and positive when it is a by-product.
*  It is suggested to avoid making names binding for specific markets (i.e. allow different products to be substitutable, or complementary, on the same market). Example: sofa in the couch market. This information could be stored in a product-by-product table ("Cross-elasticities table").
*  WIOD seems to use [ISIC Rev. 4](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27), although it groups multiple ISIC codes into single codes (are these derived from [KLEMS](http://www.euklems.net/eukISIC4.shtml)? compare [KLEMS codes](http://www.euklems.net/data/09i/sources/readme_09i.txt) to [ISIC Rev. 3](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=2)).

Correspondance tables can take the form of a product's substitutability matrix  
*Technical specifications:* A separate flow-by-flow matrix should store information on complementarity and substitutability between products. 

***

# Big Data Harvesting

Large amounts of footprint-relevant data are available in the public domain, but are not accessible in a ready-to-use and validated form for product footprints. It is possible to use automated procedures to harvest the data from the current disparate and incompatible databases and raw data sources, placing each piece of harvested data in the relevant database context.

## Data scraping & text mining
*Priority:* intermediate;

### Data scraping
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):*

*Task Description:* Data Harvesting Scripts / Scrapers (Scraping of bulk data sources). 
Harvesting data on process description from existing literature.  
Data such as FAOSTAT (or USDA data?) data could be integrated first as an example.  

*Technical specifications:* The [DeepDive](http://deepdive.stanford.edu/) project is quite interesting for this and has already been applied for tasks such as [improving paleological databases](http://arxiv.org/abs/1406.2963).

### Text mining
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):*

*Task Description:*  Text mining of specific data sources, corporate sustainability reports. Also, for understanding in amore structured way the raw text aready contained in LCA data.
To be considered, also a 100% Manual digging and parsing of data: gaming approach

*Technical specifications:*

Opportunities for machine learning & to use (semi-)automate procedures to replace activities currently requiring human intervention. A practical example could implementing text mining of specific data sources, e.g. corporate sustainability reports.

Data updates and adding new data points: Potential to assign tasks to Master students, group work, classroom projects. One of the flow-property layers has to be defined as the natural unit for each product. The natural unit is the one that the product cannot loose without loosing its meaning.

## Stock data
*  *Priority:* Low;
*  *Estimated man-hour:* 

*Task Description:* Storing stocks information (economic and environmental), separate from accumulation of stocks, to serve material flow community;

*Technical specifications:* 

***

# Data Provider Interface

## Upload of Input-Output data

*Description of task:* Browser-based interface to upload and parse xls files with process information. Parsing SUT in RDF. Interface for parsing supply-use tables to RDF store (See Task Query Parsel in [Data Storage](data_storage)

*Technical specifications:*

The browser-based interface should allow to upload and parse xls files with process information. 
The six identifiers (activity, flow, flow-property, time, space, scenario) are parsed and the DB parser suggests a machine-made interpretation of the data, which the provider of data can accept, modify, or use to refine his process description. That helps the data provider by providing feedback on the readability of data before uploading. 
Three options: 
  - Take extra data, user provides label (suggestions are provided from drop-down), 
  - Just store additional data without user refinement), 
  - Discard additional information

Only accepts datasets that cover a time period of minimum 1 year as in ecoinvent.

*Questions/Discussions:* [Discussions](open_discussions) #6, #7

## Upload of process-based data
To allow detailed modelling of very specific activities, the core database needs to be open for storing data at any level of disaggregation: 

*  For very specific industrial or household activities, 
*  For very specific products and environmental objects, 
*  For complete production functions of an activity,
*  At any level of geographical detail,
*  As well as for single datapoints (flows) for activities or objects for which this datapoint is the only one available at that level of detail.

## Data upload template
*  *Priority:* Low;
*  *Estimated man-hour:* 100
*  *Volunteer(s)/Candidate(s):*

*Functional specifications:*
The template facilitates data uploads. Users should be able to upload new data by using a standardized template for data addition. Data will then be integrated in calculations if fulfilling the validation requirements. We can hint at how editing will in the future be allowed (versioning and review implementation).

The template should provide the requirements regarding the formatting of the raw data, allowing uploading of incomplete or conflicting datasets. A quality-score could be attached to conflicting data from competing sources.

Template parser should keep comments and annotations to encourage experts to supply extra information (RDF can handle this). Three options: 1) take extra data, user provides label (suggestions are provided from drop-down), 2) just store additional data without user refinement), 3) discard additional info

*Technical specifications:* Only accepts datasets that cover a time period of minimum 1 year as in ecoinvent.

*Questions/Discussions:* [Discussions](open_discussions) #8




