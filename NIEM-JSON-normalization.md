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

# Example

Take the following XML example:

```xml
<?xml version="1.0" encoding="US-ASCII"?>
<nc:Person xmlns:nc="http://release.niem.gov/niem/niem-core/5.0/"
           xmlns:unece="http://release.niem.gov/niem/codes/unece_rec20/5.0/">
  <nc:PersonAgeMeasure>
    <nc:MeasureDecimalValue>42.5</nc:MeasureDecimalValue>
    <unece:TimeUnitCode>ANN</unece:TimeUnitCode>
  </nc:PersonAgeMeasure>
  <nc:PersonBirthDate>
    <nc:Date>1978-01-01</nc:Date>
  </nc:PersonBirthDate>
</nc:Person>
```

We'd like to enable a very simple JSON representation, utilizing properties preferred by the developers of the message specification:

```json
{
  "person": {
    "age": {
      "decimalValue": 42.5,
      "unit": "ANN"
    },
    "birth": {
      "date": "1978-01-01"
    }
  }
}
```

This can be facilitated with a context:

``` json
{
  "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
  "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#",
  "person": "nc:Person",
  "age": "nc:PersonAgeMeasure",
  "decimalValue": "nc:MeasureDecimalValue",
  "unit": "unece:TimeUnitCode",
  "birth": "nc:PersonBirthDate",
  "date": "nc:Date"
}
```

JSON-LD compaction yields the following JSON-LD instance. For maximum readability, we here use a context that only has aliases for namespaces. [playground link](https://json-ld.org/playground/#startTab=tab-compacted&json-ld=%7B%22%40context%22%3A%7B%22nc%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fniem-core%2F5.0%2F%23%22%2C%22unece%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fcodes%2Funece_rec20%2F5.0%2F%23%22%2C%22person%22%3A%22nc%3APerson%22%2C%22age%22%3A%22nc%3APersonAgeMeasure%22%2C%22decimalValue%22%3A%22nc%3AMeasureDecimalValue%22%2C%22unit%22%3A%22unece%3ATimeUnitCode%22%2C%22birth%22%3A%22nc%3APersonBirthDate%22%2C%22date%22%3A%22nc%3ADate%22%7D%2C%22person%22%3A%7B%22age%22%3A%7B%22decimalValue%22%3A42.5%2C%22unit%22%3A%22ANN%22%7D%2C%22birth%22%3A%7B%22date%22%3A%221978-01-01%22%7D%7D%7D&context=%7B%22nc%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fniem-core%2F5.0%2F%23%22%2C%22unece%22%3A%22http%3A%2F%2Frelease.niem.gov%2Fniem%2Fcodes%2Funece_rec20%2F5.0%2F%23%22%7D)

```
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/#",
    "unece": "http://release.niem.gov/niem/codes/unece_rec20/5.0/#"
  },
  "nc:Person": {
    "nc:PersonAgeMeasure": {
      "unece:TimeUnitCode": "ANN",
      "nc:MeasureDecimalValue": 42.5
    },
    "nc:PersonBirthDate": {
      "nc:Date": "1978-01-01"
    }
  }
}
```

Within this instance, there are 3 places where the values are literals, but the NIEM data model says they should be objects:

- `unece:TimeUnitCode`, which has a string literal, but should have an object with a value based on `xs:token`.
- `nc:MeasureDecimalValue`, which has a number literal, but should have an object with a value based on `xs:decimal`. Note that JSON-LD by default will type a non-integer number literal as `xs:double`.
- `nc:Date`, which has a string literal, but should have an object with a value of type `xs:date`.

Step 2: literal-to-object conversion

This stage converts literal values to objects holding properly-typed literal values. Each step includes examples from above.

- Iterate over each property that has a literal value, where the property's definition requires an object value
    - In the above example, `unece:TimeUnitCode`, `nc:MeasureDecimalValue`, and `nc:Date` have literal values that should be objects.
- On each property, identify the expected simple type of the simple content of the property according to the NIEM data model.
    - `unece:TimeUnitCode` has type `unece:TimeCodeType`, which has simple content of type `unece:TimeCodeSimpleType`.
    - `nc:MeasureDecimalValue` has type `niem-xs:decimal`, which has simple content of type `xs:decimal`.
    - `nc:Date` has type `niem-xs:date`, which has simple content of type `xs:date`.
- Identify the nearest base type that appears within the list provided by [RDF Concepts Section 5.1, The XML Schema Built-in Datatypes](https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/#xsd-datatypes)
    - `unece:TimeCodeSimpleType` restricts `xs:token`, which is on the list.
    - `xs:decimal` is on the list.
    - `xs:date` is on the list.
- Replace the literal value of the property with an object that follows the template, where:
    - `$literal-value` is the literal value
    - `$type` is the nearest base type on the list

    ```
    {
      "rdf:value": {
        "@value": "$literal-value",
        "@type": "$type"
      }
    }
    ```
    
    - For example, replace `"unece:TimeCode": "ANN"` with:

        ```
        "unece:TimeCode: { 
          "rdf:value": { 
            "@value": "ANN", 
            "@type": "xs:token"
          }
        }
        ```
        
        The remaining properties are listed in the full instance below.

```
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#"
  },
  "nc:Date": {
    "rdf:value": {
      "@value": "1970-01-01",
      "@type": "xs:date"
    }
  }
}
```
