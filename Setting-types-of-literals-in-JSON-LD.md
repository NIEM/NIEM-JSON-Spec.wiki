Here's how you set the type of a literal in JSON-LD

You can set the type in the data:

```json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#"
  },
  "nc:PersonBirthDate": {
    "rdf:value": {
      "@value": "1970-01-01",
      "@type": "xs:date"
    }
  }
}
```

You can create a date value property in a context:

```json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#",
    "dateValue": {
      "@id": "rdf:value",
      "@type": "xs:date"
    }
  },
  "nc:PersonBirthDate": {
    "dateValue": "2020-03-04"
  }
}
```

Both yield the same RDF:

```
_:b0 <http://release.niem.gov/niem/niem-core/5.0/PersonBirthDate> _:b1 .
_:b1 <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "2020-03-04"^^<http://www.w3.org/2001/XMLSchema#date> .
```

