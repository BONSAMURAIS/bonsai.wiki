###### Product System Algorithms

All work on the RDF level:

` * Interaction between global and local datasets  (handles production volume conflicts)`\
` * Interaction between datasets for different time periods (forecasting)`\
` * Temporal linking (stock modelling)`

∑ Temporal linking of (waste treatment) datasets (handles flows between
activities with different time periods) ∑ Handling of temporal delays in
impact pathways

` * Propagation of uncertainty (from raw data to calculated/reconciled data)`\
` * Propagation of flow properties (propagates e.g. wood density; heating values from supplying activity to receiving activity or vice versa and handles conflicts between such property information)`\
` * Routines to combine data from different sources, years, classifications, layers, levels of aggregation in common database `

∑ Disaggregation (subtraction) routines for industries, commodities, ...
∑ Gap-filling algorithms ∑ Attaching quality-scores to conflicting data
from competing sources ∑ Handling interaction between flow-property
layers ∑ Routines for reconciling and re-balancing of the disaggregated
SUTs, including hSUTs

` * Routines for markets and marginal production mixes (Marginal suppliers as weighted average of the suppliers that can change their capacity)   `\
` * Matching geographically specified data (handling how flows are specified between source and sink activities at different locations, "transforming activity - market - transforming activity" and "environmental mechanism - source/sink mixes - environmental mechanism")`\
` * Procedures for generating data for future macroeconomic scenarios`\
` * Conversion of SUT to IO table (csv file)`

##### Existing code

Make explicit the currently applied procedures to identify missing data
and correct errors in SUTs (Konstantin and Stefano)
