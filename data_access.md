====== Data access ======

 ==== Requirements for beta version ====

  * Add an Application Programming Interface for download of the database
  * Add a SPARQL interface 
  * Allow users to obtain footprinting results from a free text search. Free text interface with query parser on pre-calculated footprints. We have nicknamed this the "match and lighter interface" from the illustrative example: The user should be able to ask a simple free text question like "What is best: A match or a lighter?" The interface then uses fuzzy text matching to find the most likely corresponding pre-calculated footprints for a match and a lighter, using default (functional) units. 
==== Access requirements beyond the beta version ====
  * Auto-generated suggestions for improving a specific search may be proposed to the user, such as specifying units, or specifying geography and time.
  * Graphical tools for the Direct Requirement Matrix and Leontief inverse matrix, providing nice visualisations, like Sankey diagrams (examples by [[http://www.slideshare.net/brandon_kuczenski/antelope-a-web-service-for|Brandon Kuczenski]] or [[https://developers.google.com/chart/interactive/docs/gallery/sankey|Google]]) or [[https://github.com/konstantinstadler/pymrio|pymrio]] (use initially existing tools to the extent possible).
  * Important challenge is to visualise the meaning of negative flows in an intuitive way, e.g. by using name changes instead of sign changes in the user interface.
  * Allow users to extract data from the SUT, using graphical user interface with pre-defined queries. Users only to see the download link.

==== Longer term: Introduce BONSAI core data and product footprint data into wikipedia ====

To introduce BONSAI data into wikipedia, BONSAI could be linked to other general data providers like  [[http://www.wolframalpha.com/participate/factsfigures.html|Wolfram Alpha]] (open for any additional data source).

-----------------------------------
