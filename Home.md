# Orion-LD Implementation Notes 

## Reference documents 

* [Gap Analysis. Summary of the main differences between NGSIv2 and NGSI-LD ](https://docs.google.com/spreadsheets/d/186QYvbRo2IlRdvJmjP9oKSsawrVey8-A7ncRjBrzihw/edit#gid=0)
* [NGSI-LD. Preliminary Specification](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/004/01.01.01_60/gs_CIM004v010101p.pdf)

## Design Review Meeting Notes

### mongoDB Data Model

* In the mongoDB documents associated to Entities it is preferred not to overload the metadata dictionary, to ensure that future compatibility with serialized NGSIv2 Entities. 

* Performance-wise it could be a good idea to store the alias of attributes as that would be needed at entity rendering time. 

### @context issues

* It is not needed to serialise Core @context terms as the Core @context is always implicitly present. 

* When expanding terms of the user vocabulary (entity types, attributes, etc. ) the user @context shall be used and not the core @context. The Core @context is defining the
terms used by the API itself (the system) and as a result, in general, it should not be part of the user vocabulary. There is one exception though, the "location" attribute, that 

Example:

"name": "http://schema.org/name" shall take precedence over "name": "http://uri.etsi.org/ngsi-ld/name".

### misc issues

* s/cSourceRegistrations/csourceRegistrations/g

* URNs shall be validated against the grammar defined at IETF RFC 8141: "Uniform Resource Names (URNs)".