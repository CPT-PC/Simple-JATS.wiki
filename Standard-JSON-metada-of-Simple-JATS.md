The XML-JSON convertions are acomplished by [jsonML standards and plgins](https://github.com/mckamey/jsonml), but the JSON structure is so complex for direct consume as metadata.

The main XML fragments, usefull as metadata are at `front` and `back` JATS elements. Here some usual XPathes to get relevant metadata directly from JATS:

 * `/article/@*`: the attributes *article-type*, *dtd-version*, *specific-use* and *xml:lang* are directly used as keys in the JSON object.  

 * `/article/front/journal-meta`: ... instead of a hierarchical *journal-id/journal-id-type*, represent all as keys in the same JSON  object, at the first level. So the JSON keys are 
*journal-id, journal-id-type,* (no *journal-title-group*), *journal-title, abbrev-journal-title, abbrev-type, issn, publisher-name, ...* The only exception is  *issn*'s *pub-type* that needs a prefix, *issn-pub-type*.

 * `/article/front/article-meta`: ...

 * `/article/back//ref-list`: ...

##  Rationale ##
With samples of [jats4r.org/validator](http://jats4r.org/validator/)...
