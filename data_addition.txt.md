###### Data addition

##### Web interface

#### Results' display interface

` * Priority: High`\
` * //Estimated man-hour:// 200h according to Eaternity's "Minimal Viable Product" (MVP) (This corresponds to 25 Storypoints (SP) each one corresponding to a day)`\
` * //Volunteer(s)/Candidate(s):// (preliminary) Manuel Klarmann, Dominik Stefancik, Matthias Munder, Jens Hinkelmann`

//Description of task://

It provides, for queries concerning a single product, externalities
expressed as a percentage of the price of the product (price = 100%,
externality = e.g. 43% on top of price), with uncertainty, presented
graphically; for product comparison, if uncertainty allows a clear
statement, provide which option has the smallest footprint (understood
as social cost), possibly with an additional graphics as above. If
uncertainty does not allow a clear statement: That the uncertainty is
too large to say which one has the lowest smallest footprint, with
indication of the largest contributor to the uncertainty

//Technical specifications:// Graphics:

` * visualizing the two products side by side.`\
` * visualizing one product in comparison with the average of all products of the same category (e.g. human vs average of country)`\
` * visualizing one product in comparison with the best performing 20% of all products of the same category`

#### Data download interface

//Description of task:// both the raw data and the calculated product
footprints shall be available to the general public in an intuitive and
easily accessible form.

The data download interface should allow to search, find, display and
edit datasets. The interface shouls also allow to download the entire
database.

//Technical specifications://

` * Creation of a SPARQL interface - It should be possible to filter data by license type, in order to look only for open-source information, or only data by a particular user (include reprocessing of data after filtering)`\
` * interface to show product comparison (e.g. "match vs lighter"): Free text interface with query parser on pre-calculated footprints`\
` * Extract data from SUT, using graphical user interface with pre-defined queries; users only see the download link`\
` *  See Research Data Alliance recommendations on `[`Data`` ``citation`` ``of`` ``evolving`` ``data`](https://rd-alliance.org/system/files/RDA-DC-Recommendations_151020.pdf "wikilink")`.`\
` * Graphical access to Direct Requirement Matrix and Leontief inverse matrix, using existing user friendly visualizations, like `[`Sankey`` ``diagrams`](http://www.sankey-diagrams.com/ "wikilink")` or pymrio, visualize the meaning of negative flows in an intuitive way.`

#### Data upload interface

//Description of task:// Browser-based interface to upload and parse xls
files with process information.

//Technical specifications://

The browser-based interface should allow to upload and parse xls files
with process information. The six identifiers (activity, flow,
flow-property, time, space, scenario) are parsed and the DB parser
suggests a machine-made interpretation of the data, which the provider
of data can accept, modify, or use to refine his process description.
That helps the data provider by providing feedback on the readability of
data before uploading. Three options:

` - Take extra data, user provides label (suggestions are provided from drop-down), `\
` - Just store additional data without user refinement), `\
` - Discard additional information`

Only accepts datasets that cover a time period of minimum 1 year as in
ecoinvent.

//Questions/Discussions:// [Discussions](open_discussions "wikilink")
\#6, \#7

------------------------------------------------------------------------

##### Data Upload Template

` * //Priority:// High`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// ...`

//Functional specifications:// The template facilitates data uploads.
Users should be able to upload new data by using a standardized template
for data addition. Data will then be integrated in calculations if
fulfilling the validation requirements. We can hint at how editing will
in the future be allowed (versioning and review implementation).

The template should provide the requirements regarding the formatting of
the raw data, allowing uploading of incomplete or conflicting datasets.
A quality-score could be attached to conflicting data from competing
sources.

Template parser should keep comments and annotations to encourage
experts to supply extra information (RDF can handle this). Three
options: 1) take extra data, user provides label (suggestions are
provided from drop-down), 2) just store additional data without user
refinement), 3) discard additional info

//Technical specifications://

` * Register multiple conflicting values for one data point with version control, any data could be mapped to a root classification (the user then defines filters, we can also define an algorithm to reach a preferred ideal version)`\
` * The Wikidata project has an interesting way of dealing with this - "facts" are represented as claims with a "preferred" fact being shown on Wikipedia. For data, this isn't completely about revision control - not about having a final version and then going back to previous versions, but more like having branches, multiple values from different sources.  What matters is filtering - how to pick the "preferred" data and be able to retrieve the other data for comparison. Ideas on how to do RDF with version control:`[`how`` ``to`` ``implemeent`` ``semantic`` ``data`` ``versioning`](http://answers.semanticweb.com/questions/453/how-to-implement-semantic-data-versioning "wikilink")`, `[`semantic`` ``publication`` ``for`` ``vernacular`` ``e-science`](https://www.repository.cam.ac.uk/bitstream/handle/1810/223838/ieee-lensfield.pdf;jsessionid=D06756A6053D2422EEE4EDD9D1B23CFF?sequence=1 "wikilink")`, `[`version`` ``control`` ``for`` ``RDF`` ``triple`` ``stores`](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.156.6980 "wikilink")`, `[`triplestore`` ``with`` ``revisions`](https://stackoverflow.com/questions/2116582/triplestore-with-revisions "wikilink")` and `[`version`` ``control`` ``strategies`](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Version-control-strategies:-only-the-essential-minimum-is-needed "wikilink")`.`\
` * Batch editing (across activities, across flows) needs to be supported. Wikis work well for editing one page at a time; other platforms/techniques will be needed for batch editing, the `[`R`` ``Semantic`` ``Media`` ``Wiki`` ``Bot`](https://github.com/cbdavis/RSemanticMediaWikiBot "wikilink")` by Chris Davis offers a solution.`

Only accepts datasets that cover a time period of minimum 1 year as in
ecoinvent.

//Questions/Discussions:// [Discussions](open_discussions "wikilink")
\#8

------------------------------------------------------------------------

##### Data format converter

` * //Priority:// High;`\
` * //Estimated man-hour:// 100`\
` * //Volunteer(s)/Candidate(s):// Stefan, Chris Mutel`

//Technical specifications:// All formats are text based. [Example of
tool for format
conversions](http://librdf.org/raptor/rapper.html "wikilink"). The
format converter should turn any entry in a Resource Description
Framework (RDF) format. Data format conversion is also required to
convert RDF to CSV format for matrix inversion.

XML schemas can be translated to RDF/OWL via XSLT [conversion of ILCD to
RDF](https://github.com/cbdavis/ILCD-to-RDF "wikilink")

` * Excel template --> parsing to RDF store (Stefan)`\
` * Ecospold2 files --> parsing to RDF store (Chris Mutel) `\
` * ILCD files --> parsing to RDF store? (start with `[`https://github.com/cbdavis/ILCD-to-RDF`](https://github.com/cbdavis/ILCD-to-RDF)`)`

Browser-integration of the above is required.

Further work:

Interface for batch editing of RDF store, using difference files? Needs
user cases and stress testing

` * Expanding Excel template parsing to cover more data fields and less well-structured files(machine-made interpretation of the data, which the provider of data can accept, modify, or use to refine the description)`\
` * Expanding parsing to cover other file types than Excel`\
` * Allowing comments/edits on wikidata query interface to be stored as RDF difference files?`
