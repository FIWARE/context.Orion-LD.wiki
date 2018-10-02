## Fermín's raw notes on September 27th 2018 audio

* Current functionality in the reviewed PR covers basically entity creation plus retrieval of context documents (including several levels of indirection?)
* A review of the functional tests (news and old) is done. There wasn't time to review the code parts :(
* A cache of context is hold in memory (not sure of having understanding this correctly... I could be wrong)
* Types and attributes in NGSI are identified by URI+alias. URI can be a URL or a URN.
* Entity IDs are URI
* URI syntax is check by the own code (i.e. no extra lib for that)
* Concerns about how the current data model ("entities" collection in MongoDB) is used. The most important concerns are: 1) alias should be used in the key-map to align with NGSIv2, 2) context URL should be added as an extra field, 3) metadata should not be overloaded to store alias (would break NGSIv2 compatibility). It is important to define a good data model, otherwise interoperability scenarios will not be possible.
* One of the function tests (0000_ngsild/ngsild_url_parse.test) is a good summary of all the URL requests patterns that JSON-LD  support. Note that some pieces of the URL can be URL in sequence.
* Fermín thinks that the URL routing currently implemented in Orion could cope with the above case with small changes. He will try to confirm/discard it with a real test in the code.
* The are modifications in existing .test but seems to be minor things that, eventually, will be re-aligned with the existing .test if this is merged sometime into Orion main code. Similar changes to align in the functional .test framework (testHarness.sh / harnessFunctions.sh).
* Part of the unit tests (the ones which "bother") has been disabled.
