* All tests that provide JSON-LD content shall have the Content-Type header set to “application/ld+json” i.e.

orionCurl --url /ngsi-ld/v1/entities -X POST --payload "$payload" -H "Content-Type: application/ld+json”

Note: When JSON-LD content is provided in a request payload the @context member is mandatory. Literally from the specification:

If the request verb is POST or PATCH and the Content-Type header is "application/ld+json", then the associated @context shall be obtained from the input payload itself. If no @context can be obtained from the input payload, then an HTTP error response of type BadRequestData shall be raised. 

For the time being I would suggest you deal only with JSON-LD content, but in any case it would be needed to support also JSON content. (application/json). And in that case the @context shall be obtained from the JSON-LD Link header. 

* When creating an Entity in the response (201 created) is not needed to add any Link header, so that would need to be removed. 

* As per our discussion yesterday the resulting location header should have percent-encoded the entity id i.e. it should  be

Location: /ngsi-ld/v1/entities/http%3A%2F%2Fa.b.c%2Fentity%2FE3