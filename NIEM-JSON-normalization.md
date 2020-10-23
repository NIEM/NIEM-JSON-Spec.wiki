We can define a "data normalization" process, during which the following transformations will be performed:

1. Attach a context to the JSON file
2. Convert literals to objects

This process enables *plain old json objects* to be converted to best-practice JSON-LD.

Additional options:

1. Do some conversion supporting `@graph` used for `@structures:relationshipMetadata`

# Attach a context to the JSON file

We expect a JSON-LD context to be a part of a message specification for a JSON exchange. We don't want to add JSON-LD contexts inline to runtime data. We also don't really want to clutter up JSON data with `@context` properties.

Provide this step to add the context from the message specification to an instance.

# Convert literals to objects

In 4.0, we specified literal-to-object conversion.

Enhance it by providing for explicit typing, applying RDF-friendly XML Schema data types.