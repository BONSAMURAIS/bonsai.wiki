###### Data provider interface

` * Make it simple to add data to database. Facilitate uploading of incomplete or conflicting datasets. Use templates.`\
` * Browser-based interface to upload and parse xls files with process information.`\
` * Specify requirements to uploader regarding the formatting of the raw data.`\
` * The six identifiers (activity, flow, flow-property, time, space, scenario) are parsed and the database parser suggests a machine-made interpretation of the data, which the provider of data can accept, modify, or use to refine her or his process description.`\
` * That helps the data provider as well, as it provides feedback on the readability of data.`\
` * Bonsai should provide data templates and sample datasets to set a standard.`\
` * Assist with matching of classifications.`\
` * Try to encourage experts to supply extra information: Template parser should keep comments and annotations. RDF can handle this. `

Three options:

` - Take extra data, user provides label (suggestions are provided from drop-down), `\
` - Just store additional data without user refinement), `\
` - Discard additional information`

For the beta version:

` * Some kind of xls parser should be there. Identify numbers, system location (six dimensions), and metadata, and display the parsed inforamtion to the user for additional corrections. For the beta version the work amount should be less than what is required for a master thesis.`\
` * Result: parsed dataset, unvalidated (except by uploader) and not matched to the rest of the data.`\
` * Use rigid xls template for showing the parsed data, user confirms and then the template content is converted to RDF`
