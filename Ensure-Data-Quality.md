This page describes the tasks for the working groups responsible for ensuring the BONSAI data quality.

Contents  
[**Global Impact Assessment**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#global-impact-assessment-ia)  
[**Uncertainty**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#uncertainty)  
[**Validation**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#validation)  
[**Data Review**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#data-review)  

# Global Impact Assessment (IA)

The impact assessment method describes the impact pathways in the form of mathematical relations between contributors (identified by the inventory data) and final impacts caused.   

## Import of IA models
*  *Priority:* High;
*  *Estimated man-hour:* 50
*  *Volunteer(s)/Candidate(s):* Marie de Saxcé (2.-0 team)

*Functional specifications:* Convert an impact model (e.g. STEPWISE) into a programming language that allow to use the model on the database. We could already now convert impact assessment factors to activity datasets, for inclusion in the Database matrix: if the STEPWISE formulas are available the factors could be calculated as extensions. At least one impact assessment method will be imported into the triple store.  

* Technical specifications:* Make STEPWISE formulas available to allow conversion in programming language.

** Done in Python for Stepwise 1.6, see [Github BONSAI repository](https://github.com/BONSAMURAIS/bonsai/blob/master/Calculate%20product%20footprints%20with%20Stepwise.ipynb) **

### Long-term requirements: 
- Regionalization of Impact Assessment
- Inclusion of temporal aspects of Impact Assessment
- Allow for flexible system boundary between nature and culture

***

# Uncertainty
*  *Priority:* Low/Intermediate
*  *Estimated man-hour:* 150
*  *Volunteer(s)/Candidate(s):* Andreas Ciroth

*Description of task:* Discuss and document available and assumed model uncertainty. Refer to UNEP/SETAC working group for input.

*Technical specifications:* 
*  Include EcoSpold uncertainty format. 
*  How to include uncertainties in SUTs tables?
IO/SUT Existing work:
Stochastic uncertainty (incl sensitivity analysis)  
http://dx.doi.org/10.1080/09535311003661226  
http://www.tandfonline.com/doi/full/10.1080/09535314.2013.769938#abstract  
http://www.tandfonline.com/doi/full/10.1080/09535314.2014.935298#abstract  
http://www.tandfonline.com/doi/full/10.1080/09535314.2011.628302#abstract  

Other forms of uncertainty:  
http://www.tandfonline.com/doi/full/10.1080/09535314.2014.935299#abstract  
http://www.tandfonline.com/doi/full/10.1080/09535314.2014.934325#abstract  
https://www.iioa.org/conferences/intermediate-2008/pdf/5d4_Weber.pdf  
http://dx.doi.org/10.1162%2F10881980052541981  

***

# Validation
*  *Priority:* Intermediate;
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* Stefan Pauliuk

*Description of task:*  Investigate potential for automatic corrections routines. Design software scanning for anomalies in the datasets.

### Beta-version: 
*  Specify which validations are done during parsing of the data and implement these rules as part of the parsing.
*  Validation results need to be reported to the data provider in a comprehensive and useful manner 
*  Manage provenance and traceability of edits for large datasets

###  Long-term requirements:
* Introduce plausibility checks (cross-checks with typical or expected data)
* Derive new validation rules based on previous identified errors
* Translate the current GAMs validation routines into Python


*Technical specifications:*
*  ecoinvent registered more than 100 validation rules, including formatting rules, internal consistency checks, consistency against the database, mass balance checks. The procedures do not require any additional knowledge e.g. procedure to indicate and validate natural unit for each flow.  
* The number of checks should be reduced to lower the threshold for uploading. Define minimum validation requirements. Implement ontological validation, validation of the formal structure (string format, number format, units, ...).  
*  First step: ontological validation, formal structure (string format, number format, units, ...)  
*  Second step: Plausibility of dataset. Cross-check with typical or expected data. Production volume should not exceed production volume from IO background, electricity generation from fossil fuels should come with GHG emission figures, etc..

*  Not fully validated datasets can be 'parked' for further review.


***

# Data Review
*  *Priority:* Intermediate
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* Bo Weidema, BONSAI team

*Description of task:* A crucial feature to supply new data is to allow editing of user contributions. User contributions should be tagged in order to distinguish them from data scraped from external databases.
*  Reviews should be suggested by the software that screens the datasets detecting anomalies, (see long-term requirements of the validation package).
* Once corrections are made they are recorded in a log entry. 
* To provide incentive to review data, a reviewer's log should also be present to record users' feedback, i.e. the user acknowledge/dis-acknowledges the dataset.
* The threshold and review requirements should be defined:
   * For large datasets the reviews should be performed by expert reviewers. 
   * Anonymous reviewing could be allowed if the impact of the dataset on the region total is below a certain threshold. 
   * For validation at the data point/field level, review could be a simple yes/no decision based on a gaming approach.  
 
-> Ideas to incentivize editing:  
* Create a list of top contributors e.g. with company data who wanted to promote their products on BONSAI.  
* Relate to publications, add DOI that refers to your contribution.   
* Relate to ResearchGate, Github etc. where you can publish your contributions.
* Create a Game With A Purpose (GWAP) to make it something ordinary people would like to work on, see [Crowd science user contribution patterns and their implications](http://www.pnas.org/content/112/3/679.abstract).


***

*Technical specifications:*
* Register multiple conflicting values for one data point with version control, any data could be mapped to a root classification (the user then defines filters, we can also define an algorithm to reach a preferred ideal version)
  * The Wikidata project has an interesting way of dealing with this - "facts" are represented as claims with a "preferred" fact being shown on Wikipedia. For data, this isn't completely about revision control - not about having a final version and then going back to previous versions, but more like having branches, multiple values from different sources.  What matters is filtering - how to pick the "preferred" data and be able to retrieve the other data for comparison. Ideas on how to do RDF with version control:[how to implemeent semantic data versioning](http://answers.semanticweb.com/questions/453/how-to-implement-semantic-data-versioning), [semantic publication for vernacular e-science](https://www.repository.cam.ac.uk/bitstream/handle/1810/223838/ieee-lensfield.pdf;jsessionid=D06756A6053D2422EEE4EDD9D1B23CFF?sequence=1), [version control for RDF triple stores](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.156.6980), [triplestore with revisions](https://stackoverflow.com/questions/2116582/triplestore-with-revisions) and [version control strategies](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Version-control-strategies:-only-the-essential-minimum-is-needed).
* Batch editing (across activities, across flows) needs to be supported. Wikis work well for editing one page at a time; other platforms/techniques will be needed for batch editing, the [R Semantic Media Wiki Bot](https://github.com/cbdavis/RSemanticMediaWikiBot) by Chris Davis offers a solution.

