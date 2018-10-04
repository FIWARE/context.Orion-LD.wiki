* Ken to check URI encoding as per suggested on the main page
* Ken to implement @context resolution as follows:

  * All Entity Types and Attribute Names shall be mapped to the user @context
  * The Core @context is assumed to be there so no need to try to map terms there
  * Better to parse the JSON payloads according to the structure defined by the Section 5 of the NGSI-LD specification.  