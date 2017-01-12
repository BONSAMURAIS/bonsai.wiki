### Contents    
[Linking algorithm](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Integration#linking-algorithm)  
[Linking data sources](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Integration#linking-data-sources)  
[Data format converter](https://github.com/BONSAMURAIS/bonsai/wiki/Data-Integration#data-format-converter)  

## Linking algorithm 
*  *Priority:* High 
*  *Estimated man-hour:* ...
*  *Volunteer(s)/Candidate(s):* Stefano

*Functional specifications:*
Construction of product recipes. Links a product to a set of products. This is the case when there is not a one-to-one correspondence between what the user wants to analyze and the products of the datasets

*Technical specifications:*

***

### Linking data sources
*  *Priority:* High 
*  *Estimated man-hour:* 350
*  *Volunteer(s)/Candidate(s):* Stefano Merciai, Jannick Schmidt

*Description of task:*

Routines to combine data from different sources, years, classifications, layers, levels of aggregation in common database (???More precise, clearer?)
Matching geographically specified data (???More precise, clearer?)

*Technical specifications:*


***

## Data format converter
  * *Priority:* High;
  * *Estimated man-hour:* 100
  * *Volunteer(s)/Candidate(s):* Stefan, Chris Mutel

*Technical specifications:*
All formats are text based. [Example of tool for format conversions](http://librdf.org/raptor/rapper.html). The format converter should turn any entry in a Resource Description Framework (RDF) format.
Data format conversion is also required to convert RDF to CSV format for matrix inversion.

XML schemas can  be translated to RDF/OWL via XSLT [conversion of ILCD to RDF](https://github.com/cbdavis/ILCD-to-RDF) 
  * Excel template --> parsing to RDF store (Stefan)
  * Ecospold2 files --> parsing to RDF store (Chris Mutel) 
  * ILCD files --> parsing to RDF store? (start with (https://github.com/cbdavis/ILCD-to-RDF))
Browser-integration of the above is required.

Further work: 

Interface for batch editing of RDF store, using difference files? Needs user cases and stress testing
  * Expanding Excel template parsing to cover more data fields and less well-structured files(machine-made interpretation of the data, which the provider of data can accept, modify, or use to refine the description)
  * Expanding parsing to cover other file types than Excel
  * Allowing comments/edits on wikidata query interface to be stored as RDF difference files?


