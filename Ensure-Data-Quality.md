### Contents  
[**Global Impact Assessment**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#global-impact-assessment-ia)  
[*Import of Impact Assessment models*](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#import-of-ia-models)  
[**Uncertainty**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#uncertainty)  
[**Validation**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#validation)  
[**Review**](https://github.com/BONSAMURAIS/bonsai/wiki/Ensure%20Data%20Quality#review)  

# Global Impact Assessment (IA)

## Import of IA models
*  *Priority:* High;
*  *Estimated man-hour:* 50
*  *Volunteer(s)/Candidate(s):* Ivan Muñoz, (2.-0 team)

*Description of task:* Convert an impact model (e.g. STEPWISE) into a programming language that allow to use the model on the database. We could already now convert impact assessment factors to activity datasets, for inclusion in the DB matrix: if the STEPWISE formulas are available the factors could be calculated as extensions.

* Technical specifications:* Make available the STEPWISE formulas to allow conversion in programming language

Further work for future task: 
- regionalization of Impact Assessment, inclusion of temporal aspects of Impact Assessment
- Allow for flexible system boundary between nature and culture

***

# Uncertainty
*  *Priority:* Low/Intermediate
*  *Estimated man-hour:* 150
*  *Volunteer(s)/Candidate(s):* 

*Description of task:*Calculation of uncertainties; 
Follow up: Discussion and documentation of available and assumed model uncertainty (Andreas Ciroth)

*Technical specifications:* 
*  EcoSpold uncertainty format. Refer to UNEP/SETAC working group for input. Andreas Ciroth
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

*Description of task:*  Define minimum validation requirements. Implement ontological validation, validation of the formal structure (string format, number format, units, ...). Investigate potential for from automatic corrections routines.
- Procedure to indicate and validate natural unit for each flow 
- Reporting of validation results to provider and reviewers in a comprehensive and useful manner
- Introduce plausibility checks (cross-checks with typical or expected data).
- Derive new validation rules based on previous identified errors

*Technical specifications:*
*  First step: ontological validation, formal structure (string format, number format, units, ...)
*  Second step: Plausibility of dataset. Cross-check with typical or expected data. Production volume should not exceed production volume from IO background, etc... electricity generation from fossil fuels should come with GHG emission figures...
*  Need to boil down the number of checks to lower the threshold for uploading. Minimal requirements (meaningfulness and some formal structure) must be ensured (Minimum standards need to be specified by the BONSAI team! Beta-version: Specify which validations are done during parsing of the data and implement these rules as part of the parsing, provide feedback to data provider)
*  Validation results need to be reported to provider and reviewers in a comprehensive and useful manner (Central, already part of beta version) 
*  Not fully validated datasets can be 'parked' for further review.
*  Derive new validation rules based on previous errors (long-term).
*  Managing provenance and traceability of edits to large datasets
*  ecoinvent registered more than 100 validation rules, including formatting rules, internal consistency checks, consistency against the database, mass balance checks. Without any additional knowledge. 
*  Designing software scanning for anomalies in the datasets to be submitted to users for validation/correction.

***

# Review
*  *Priority:* Intermediate
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* ...

*Description of task:* 
*  A crucial feature to supply new data is to allow editing of user contributed data. User contribution should be tagged in order to distinguish them from data scraped from external databases.
*  For validation at the data point/field level, review should be a simple yes/no decisions based on a gaming approach. Once corrections are made they are recorded in a log entry. Anonymous reviewing could be allowed if the impact of the dataset on the regional totals is below a certain threshold. A threshold and review requirements should threfore be defined.
*  Review of large datasets should instead be performed by expert reviewer rather than through a gaming approach. 
*  Reviewers should be supported by software that screen the dataset detecting anomalous data. 
*  To provide incentive to review data, a reviewer's log should also be present to record users' feedback, i.e. the user acknowledge/dis-acknowledges the dataset.
*  Integral part of the 'game' for supplying new data. Validation at the data point / field level. Only yes/no decisions. Review also suggestions from automatic routines. Make corrections and store these in a log entry.
*  For large datasets, an expert reviewer rather than 'gamers' would be needed. Reviewers should be supported by software that screen the dataset for strange things.
*  Reviewer logs in and acknowledges or dis-acknowledges the dataset.
*  Anonymous reviewing could be allowed if the impact of the dataset on the regional totals is below a certain threshold.



*Technical specifications:*
* Register multiple conflicting values for one data point with version control, any data could be mapped to a root classification (the user then defines filters, we can also define an algorithm to reach a preferred ideal version)
  * The Wikidata project has an interesting way of dealing with this - "facts" are represented as claims with a "preferred" fact being shown on Wikipedia. For data, this isn't completely about revision control - not about having a final version and then going back to previous versions, but more like having branches, multiple values from different sources.  What matters is filtering - how to pick the "preferred" data and be able to retrieve the other data for comparison. Ideas on how to do RDF with version control:[how to implemeent semantic data versioning](http://answers.semanticweb.com/questions/453/how-to-implement-semantic-data-versioning), [semantic publication for vernacular e-science](https://www.repository.cam.ac.uk/bitstream/handle/1810/223838/ieee-lensfield.pdf;jsessionid=D06756A6053D2422EEE4EDD9D1B23CFF?sequence=1), [version control for RDF triple stores](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.156.6980), [triplestore with revisions](https://stackoverflow.com/questions/2116582/triplestore-with-revisions) and [version control strategies](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Version-control-strategies:-only-the-essential-minimum-is-needed).
  * Batch editing (across activities, across flows) needs to be supported. Wikis work well for editing one page at a time; other platforms/techniques will be needed for batch editing, the [R Semantic Media Wiki Bot](https://github.com/cbdavis/RSemanticMediaWikiBot) by Chris Davis offers a solution.

*Questions/Discussions:*
Would data editing possibly be supported by the wiki?

