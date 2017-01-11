###### Input Output Framework

##### Fill the beta version with default SUTs

` * //Priority:// High;`\
` * //Estimated man-hour:// 300`\
` * //Volunteer(s)/Candidate(s):// Stefano, Konstantin, Marie, Michele`

//Description of task://

Supply Use Tables (SUTs) are the backbone of BONSAI, guaranteeing that
there are default data available for any imaginable product, and that
the database covers the entire global economy. Economic SUTs are
produced and published by national statistical agencies, typically with
5 years intervals, and with inter- and extra-polation from aggregate
data on an annual basis.

While SUTs directly from national statistical agencies will be an
important source of data for BONSAI in the longer run, for the beta
version we need to fill the database with relatively high quality data
in a short time. The data in the BONSAI database needs to be provided
with a fully open license (CC-BY) that allows also commercial use.

Currently we are investigating the possibility to use [EXIOBASE Multi
Regional
SUTs](http://www.exiobase.eu/index.php/data-download/exiobase2-year-2007-full-data-set "wikilink")
as a starting point of BONSAI. We are also clarifying copy right issues
with [IEA](http://www.iea.org/statistics/ "wikilink") for energy data.
Less ideal alternatives could be [WIOD
SUTs](http://www.wiod.org/new_site/database/int_suts.htm "wikilink"),
open also for commercial use. An alternative could also be to
"re-create" EXIOBASE SUTs in cooperation with NTNU.

To show the full quality potential of BONSAI it may initially be
necessary to have access to a larger pool of data in the short term,
which could mean to work in parallel with data that are provided with a
more restrictive license, but which are still open for non-commercial
use (e.g. EXIOBASE and/or [Eora Multi Regional Input Output
table](http://www.worldmrio.com/ "wikilink"), both free for universities
or grant-funded research). Such more restricted data can be tagged with
a reference to the license conditions, stored in same database as the
open data, and filtered out for the specific calculations.

//Technical specifications:// Conversion of SUT to IO table (csv file).
The mapping could be based on countries with more detailed data (look
for a presentation on the topic in the last IO-conf). The EORA database
is a good example, the SUTs use different product classifications for
the different countries reflecting the detail of data collection in each
country. For the beta-version an option could be to make a very simple
back-calculation from WIOD - assuming no by-products exist.

//Questions/Discussions://

-&gt; see [Discussions](open_discussions "wikilink") point \#4 (To make
the issue more visible, write it in
[Discussions](open_discussions "wikilink"), [FAQ](faq "wikilink") or
[Bonsamurais](https://pad.riseup.net/p/bonsamurais "wikilink")
specifying WG,WP and TASK first. Here, you can simply link to the
discussion point)

### Long-term requirements

` * Store license conditions with data in order to allow filtering data by license type;`\
` * Establishing procedures for the systematic identification and filling of data gaps;`\
` * Trade linking:  What is a meaningful linking mechanism? Attributional trade linking (UN Comtrade) can inform about market scopes (size of regional markets), then comes the identification of marginal suppliers. `\
` * Identification of data sources to identify marginal suppliers supporting a sientifically robust approach to consequential modeling. For examples, using ecoinvent technology level, cross-elasticity information (products substitutability and complementarity)`

------------------------------------------------------------------------

##### Parsing SUT in RDF

` * //Priority:// High;`\
` * //Estimated man-hour:// `\
` * //Volunteer(s)/Candidate(s)://`

//Task Description:// Interface for parsing supply-use tables to RDF
store (See Task Query Parsel in [Data Storage](data_storage "wikilink"))

//Technical specifications://

------------------------------------------------------------------------

##### Documenting procedures

` * //Priority:// High;`\
` * //Estimated man-hour:// 100`\
` * //Volunteer(s)/Candidate(s):// Stefano, Konstantin`

//Task Description://

` * Documenting procedured for back-calculating supply-use data for countries where only direct requirement matrices are available;`\
` * Document and justify procedures for data processing to produce balanced hybrid tables (experiences from EXIOBASE). Make explicit the currently applied procedures to identify and correct missing data. `

------------------------------------------------------------------------

###### Big Data Harvesting

Large amounts of footprint-relevant data are available in the public
domain, but are not accessible in a ready-to-use and validated form for
product footprints. It is possible to use automated procedures to
harvest the data from the current disparate and incompatible databases
and raw data sources, placing each piece of harvested data in the
relevant database context.

##### Data scraping & text mining

//Priority:// intermediate;

#### Data scraping

` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s)://`

//Task Description:// Data Harvesting Scripts / Scrapers (Scraping of
bulk data sources). Harvesting data on process description from existing
literature. Data such as FAOSTAT (or USDA data?) data could be
integrated first as an example.

//Technical specifications:// The
[DeepDive](http://deepdive.stanford.edu/ "wikilink") project is quite
interesting for this and has already been applied for tasks such as
[improving paleological
databases](http://arxiv.org/abs/1406.2963 "wikilink").

#### Text mining

` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s)://`

//Task Description:// Text mining of specific data sources, corporate
sustainability reports. Also, for understanding in amore structured way
the raw text aready contained in LCA data. To be considered, also a 100%
Manual digging and parsing of data: gaming approach

//Technical specifications://

Opportunities for machine learning & to use (semi-)automate procedures
to replace activities currently requiring human intervention. A
practical example could implementing text mining of specific data
sources, e.g. corporate sustainability reports.

Data updates and adding new data points: Potential to assign tasks to
Master students, group work, classroom projects. One of the
flow-property layers has to be defined as the natural unit for each
product. The natural unit is the one that the product cannot loose
without loosing its meaning.

------------------------------------------------------------------------

##### Unit converter

` * //Priority:// intermediate;`\
` * //Estimated man-hour:// ...`

//Task Description:// Raw data may be in mixed units (e.g. monetary,
physical, energy). A units ontology is necessary to perform conversions
to standard units (kg) and recognize the types of units (mass, energy,
etc) being used.

//Technical specifications://

(needs to be edited)

` * Use property information to estimate from e.g. monetary to physical/energy layer, the property would give the conversion factor (0.1 EUR/MJ electricity from wind)`\
` * User may submit "patch" to existing data or data that needs to be validated into the existing schema in order to be incorporated.`\
` * Conversion Factors, property relations. These could be filtered based on the level of detail - search for the industrial sector, then see if specific country is matched, then year. In practice, the SPARQL OPTIONAL with SORT could be used for this - this would prioritize conversion factors that have the most amount of filled data in detail. `\
`    * Attributes - like assumptions (Dry matter content - transfer coefficients, HHV, grade of ores, supplemental clarifying information). `\
`    * Extra supporting information to aid with balancing (originating activity -> consuming activity);`\
`    * Macroeconomic data that gives information about how the flows should add up e.g. Country GDP;`\
`  * In principle, the property information should be tied with knowledge about classifications. `

------------------------------------------------------------------------

##### Storing stock data

` * //Priority:// Low;`\
` * //Estimated man-hour:// `

//Task Description:// Storing stocks information (economic and
environmental), separate from accumulation of stocks, to serve material
flow community;

//Technical specifications://

------------------------------------------------------------------------

`====== Data Provider Interface ======`

To allow detailed modelling of very specific activities, the core
database needs to be open for storing data at any level of
disaggregation:

` * For very specific industrial or household activities, `\
` * For very specific products and environmental objects, `\
` * For complete production functions of an activity,`\
` * At any level of geographical detail,`\
` * As well as for single datapoints (flows) for activities or objects for which this datapoint is the only one available at that level of detail.`

##### Data upload template

See Task \*\*Data upload template\*\* in [Data
addition](data_addition "wikilink")

`===== Data upload =====`

See Task \*\*Data upload interface\*\* in [Data
addition](data_addition "wikilink")
