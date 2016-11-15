# Introduction

Official scientific, technical and legal documents are used as "proof of Truth", that is, as [evidence](https://en.wikipedia.org/wiki/Evidence_(law)) in scientific, technical and juridical decisions. The "official" classification comes with the "authoritative community" of each branch:

* "Oficial scientific documents" are produced by [academic journals](https://en.wikipedia.org/wiki/Academic_journal), and are titically *scholary articles* that was submited to a [scholarly peer review](https://en.wikipedia.org/wiki/Scholarly_peer_review) process and to a [legal deposit](https://en.wikipedia.org/wiki/Legal_deposit), and later are archived in a [permanent scientific repository](https://en.wikipedia.org/wiki/Digital_library) (as PubMed Central ou SciELO). The main document format in the repositories is [JATS](https://en.wikipedia.org/wiki/Journal_Article_Tag_Suite).

* "Official techinical documents" are produced by [standards developing organization](https://en.wikipedia.org/wiki/Standards_organization) (as ISO, W3C, and local ones), and are tipically [technical standards](https://en.wikipedia.org/wiki/Technical_standard) (plus some "oficial techinical reports"). They are tipically maintained in local repositories, like [RFC index](https://tools.ietf.org/rfc/index). The main document format in the repositories is HTML, but there are some effort to adopt a richer XML format as [ISOSTS](http://www.iso.org/schema/isosts/v1.0/doc/).

* Legal documents (legislation) are produced by  governing bodies  (typically a [legislatures](https://en.wikipedia.org/wiki/Legislature)), and are tipically [legal acts](http://legal.eli-legislation-schemaorg.appspot.com/Legislation) (enforceable or not). They are tipically maintained in local repositories, like [N-Lex](http://eur-lex.europa.eu/n-lex/). The main document format in the repositories is HTML, but there are some effort to adopt a richer XML format as [AKN](https://en.wikipedia.org/wiki/Akoma_Ntoso).

All these "official Truth" documents have a life cycle that starts with the [manuscript](https://en.wikipedia.org/wiki/Manuscript_(publishing)), and all has a big legacy &mdash; a large volume of old documents not yet converted to a richer and more structured XML format. In both process, the legacy convertion, and manuscript production, there are automated tools that helps in the task to transform poor/unstructued document in richer one. This automated process need an (standard!) [intermediate representation](https://en.wikipedia.org/wiki/Intermediate_representation), that we named **Simple Truth intermediate representation**.

## Levels of complexity

... Levels of complexity (validation complexity), or maturity in the process of converting free-HTML into controlled-XML...

## Split into specialized traditions

... level 0 and level 1 are "general formats".. level 2 and forward are specilized ...

* "Simple-JATS Level-0" = "Simple-AKN Level 0" = ... = **Simple-Truth Level 0**
* "Simple-JATS Level-1" = "Simple-AKN Level 1" = ... = **Simple-Truth Level 1**
* **Level 2** and forward exists only in a splitted form:

   * Science tradition: **Simple-JATS Level-2**, **Simple-JATS Level-3** 
   * Brasilian Legal tradition: **Simple-LexML Level-2**, **Simple-LexML Level-3** 
   * ... 
* ... **Level 4** is the final format, "pure JATS", "pure AKN", "pure LexML".


## Non-XML flavors

Levels 0,1,2,3 have "HTML [reversible](https://en.wikipedia.org/wiki/Reversible_process_(thermodynamics)) representations" ... HTML5 and HTML5 with Microdata or Microformat (RDFa Lite) ...

## Versions

... Versions of the reference-format (eg. JATS v1.0 and JATS v1.1) ... and versions of the format...

# Objectives

The Simple Truth Format conventions and recommendations serves  two main purposes:

1. to offer a less detailed XML format than JATS, AKN, etc. for each step of the tagging process, or each "maturity level" of a publication;

2. to offer a standard "consistent mapping-to-HTML5 rules", to be used as alternative representation in editing and tagging process.   

And the conventions can be used as a **_reference model_ in intermediate representations**,

3\. Reference model for workflow and [backtracking](https://github.com/CPT-PC/Simple-JATS/wiki/Reference-model-for-backtracking-in-intermediate-representations), in filtering, revision or pattern recognition tasks.
