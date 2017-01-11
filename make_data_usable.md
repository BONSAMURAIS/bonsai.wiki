###### Product System Algorithms

##### Datasets interaction algorithms

` * //Priority:// Intermediate;`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Stefano Merciai, Jannick Schmidt`

//Description of task:// Algorithms handling the interaction between:

` * global and local datasets, e.g. production volume conflicts;`\
` * datasets for different time periods for now-casting and scenarios forecasting purposes and the temporal linkinkg of data for stock modelling (see "Storing stock data" in `[`Big`` ``Data`` ``Harvesting`](harvest_data "wikilink")`. `\
` * the temporal linking of waste treatment datasets, e.g. handles flows between activities with different time periods`\
` * Handling of temporal delays in impact pathways`

//Technical specifications://

------------------------------------------------------------------------

##### Uncertainty & flow properties propagation

` * //Priority:// Itermediate;`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s)://`

//Description of task:// Algorithms handling the propagation of
uncertainty from raw data to calculated/reconciled data and handling
conflicts between flow properties arising when data propagate (e.g. wood
density; heating values etc. from supplying activity to receiving
activity or vice versa)

//Technical specifications://

------------------------------------------------------------------------

##### Disaggregation routines

See Disaggregation routines in [Data
integration](data_integration "wikilink")

------------------------------------------------------------------------

##### Re-balancing routines

` * //Priority:// Low;`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s)://`

//Description of task:// Routines to combine data from different
sources, years, classifications, layers, levels of aggregation in common
database; Balancing, validation, reprocessing occurring after filtering.
Perform mass balance check and avoid double counting(cross check with
FAO stats).

//Technical specifications:// Give feedback to the filtering mechanism.
All balancing (mass and monetary can be done at the same time). But
final invertible matrix has to be a hybrid layer in natural units

Store balancing errors as separate vectors (re-balancing only used as
last resort).

------------------------------------------------------------------------

##### SUT gap-filling & correction routines

` * //Priority:// Intermediate;`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Stefano, Konstantin`

//Description of task://

Routines for reconciling and re-balancing of the disaggregated SUTs,
including hSUTs Make explicit the currently applied procedures to
identify missing data and correct errors in SUTs

Gap-filling algorithms support the creation of complete matrix (do not
have to be stored in RDF format): Products and activities breakdown can
be done based on countries with detailed data; the format should then be
store in RDF as global vectors applicable to all countries. Algorithms
could be made more sector or country-specific to improve the quality of
the estimates.

//Technical specifications://

` * Analysing results (trace back how the results got generated - which software, which monetary/physical conversion factors, which data and methodological assumptions)`\
` * Explore and document what is already done, and refine this. (Konstantin and Stefano for exploration; coding: ??). See `[`Wenz`` ``et`` ``al`` ``2015`](http://dx.doi.org/10.1080/09535314.2014.987731 "wikilink")` and `[`Wood`` ``et`` ``al`` ``2014`](http://www.mdpi.com/2071-1050/7/1/138 "wikilink")` to get started.`

------------------------------------------------------------------------

`===== Generation of custom geographic data =====`\
` * //Priority:// Low`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Chris Mutel`

//Description of task:// Implement tool for handling geographical
location (e.g. How to define the Rest of the World? Global? or Europe
without Switzerland?)

Matching geographically specified data (handling how flows are specified
between source and sink activities at different locations, "transforming
activity - market - transforming activity" and "environmental mechanism
- source/sink mixes - environmental mechanism")

//Technical specifications://

Example of a
[repository](https://bitbucket.org/cmutel/constructive-geometries/overview "wikilink")
that contains the scripts and data needed to build a consistent topology
of the world (provinces, countries, and states). It also includes the
ability to define recipes to generate custom locations. The repository
is a mix of SQL, bash scripts, and Python. See the file
[topology-journal.rst](https://bitbucket.org/cmutel/constructive-geometries/src/d8a6026e510a58765e0e2fa2b363d8c0462d0ce7/topology-journal.rst?at=default&fileviewer=file-view-default "wikilink")
for instructions and journal of what was done and why.

------------------------------------------------------------------------

`===== Markets and marginal production mixes routines ===== `\
` * //Priority:// Low`\
` * //Estimated man-hour:// ...`\
` * //Volunteer(s)/Candidate(s):// Bo, Stefan, Konstantin, Stefano`

//Description of task://

Routines for markets and marginal production mixes. Identify marginal
suppliers as weighted average of the suppliers that can change their
capacity.

//Technical specifications://

Implement validations required to deal with all possible co-production
situations. Represent marginal suppliers in matrix form to match SUT.

------------------------------------------------------------------------

`====== Data access ======`

`==== Access requirements for beta version ====`

` * Add an Application Programming Interface for download of the database`\
` * Add a SPARQL interface`\
` * Allow users to obtain footprinting results from a free text search. Free text interface with query parser on pre-calculated footprints. We have nicknamed this the "match and lighter interface" from the illustrative example: The user should be able to ask a simple free text question like "What is best: A match or a lighter?" The interface then uses fuzzy text matching to find the most likely corresponding pre-calculated footprints for a match and a lighter, using default (functional) units. `

`==== Access requirements beyond the beta version ====`\
` * Auto-generated suggestions for improving a specific search may be proposed to the user, such as specifying units, or specifying geography and time.`\
` * Graphical tools for the Direct Requirement Matrix and Leontief inverse matrix, providing nice visualisations, like Sankey diagrams (examples by `[`Brandon`` ``Kuczenski`](http://www.slideshare.net/brandon_kuczenski/antelope-a-web-service-for "wikilink")` or `[`Google`](https://developers.google.com/chart/interactive/docs/gallery/sankey "wikilink")`) or `[`pymrio`](https://github.com/konstantinstadler/pymrio "wikilink")` (use initially existing tools to the extent possible).`\
` * Important challenge is to visualise the meaning of negative flows in an intuitive way, e.g. by using name changes instead of sign changes in the user interface.`\
` * Allow users to extract data from the SUT, using graphical user interface with pre-defined queries. Users only to see the download link.`

`==== Longer term: Introduce BONSAI data into wikipedia ====`

To introduce BONSAI data into wikipedia, BONSAI could be linked to other
general data providers like [Wolfram
Alpha](http://www.wolframalpha.com/participate/factsfigures.html "wikilink")
(open for any additional data source).

------------------------------------------------------------------------

###### User community group

The purpose is to support specific user communities, both within the
existing LCA/footprint community and outside (for example in the
material flow and economic modelling communities), in designing
web-tools for interacting with the basic data of the BONSAI database. A
higher number of users increases the interest in maintaintn and
improving the database.

The aim is to allow users to specify additional data filters and system
algorithms for specific needs (for example, using only data that have
been additionally reviewed, algorithms that support specific legal
requirements, and commercial add-ons to the otherwise Open Source
database).

` * Address CGE modellers: cross-elasticities can be interesting, dynamic aspects, scenario vs. short-term perturbation`\
` * Address detailed IAM modellers: MARKAL, IMAGE. `
