# Orion-LD Implementation Notes 

## Reference documents 

* [Gap Analysis. Summary of the main differences between NGSIv2 and NGSI-LD ](https://docs.google.com/spreadsheets/d/186QYvbRo2IlRdvJmjP9oKSsawrVey8-A7ncRjBrzihw/edit#gid=0)
* [NGSI-LD. Preliminary Specification](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/004/01.01.01_60/gs_CIM004v010101p.pdf)

## Design Review Meeting Notes

* In the mongoDB documents associated to Entities it is preferred not to overload the metadata dictionary, to ensure that future compatibility with serialized NGSIv2 Entities. 

* It is not needed to serialise Core @context terms as the Core @context is always implicitly present. 

* s/cSourceRegistrations/csourceRegistrations/g

* URNs shall be validated against the grammar defined at IETF RFC 8141: "Uniform Resource Names (URNs)".