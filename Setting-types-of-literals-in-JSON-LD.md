Here's how you set the type of a literal in JSON-LD:

```json
{
  "@context": {
    "nc": "http://release.niem.gov/niem/niem-core/5.0/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xs": "http://www.w3.org/2001/XMLSchema#",
    "@base": "http://example.org/instance/",
    "dateValue": {
      "@id": "rdf:value",
      "@type": "xs:date"
    }
  },
  "@id": "person_1",
  "nc:PersonBirthDate": {
    "dateValue": "2020-03-04"
  }
}
```

Yields RDF:

```
<http://example.org/instance/person_1> <http://release.niem.gov/niem/niem-core/5.0/PersonBirthDate> _:b0 .
_:b0 <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "2020-03-04"^^<http://www.w3.org/2001/XMLSchema#date> .
```

