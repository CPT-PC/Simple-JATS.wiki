[Context analysis](https://en.wikipedia.org/wiki/Context-sensitive_grammar) is a parsing or convertion procedure, that must be avoid when is not precise and objective... 

## Perfect mapping HTML5-JATS tags ##

With these tags, the convertion from a XHTML-Simple-JATS to XML-Simple-JATS is context-free, not need any context analysis to confirm its semantic.
    
| JATS tag  |  HTML5 tag |
|-----  |  ------|
[abbrev](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/abbrev.html) | [abbr](https://www.w3.org/TR/html-markup/abbr.html)
[article](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html) | [article](https://www.w3.org/TR/html-markup/article.html)
[p](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/p.html) | [p](https://www.w3.org/TR/html-markup/p.html)
[sec](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sec.html) | [section](https://www.w3.org/TR/html-markup/section.html)
[table](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/table.html) | [table](https://www.w3.org/TR/html-markup/table.html)
...|...

... See also bold/b, italic/i, sub/sub, sup/sup, etc.


## Perfect XSLT JATS-to-HTML5 mapping  ##

With these *XPath*es, the convertion from a XHTML-Simple-JATS to XML-Simple-JATS not need any context analysis to confirm its semantic. 

* JATS's `graphic` and `@xlink:href` to HTML5's `img` ad `@src`
* JATS inline [`//p//preformat`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/preformat.html) (valid?? render as inline??) to  [`kbd`](https://www.w3.org/TR/html-markup/kbd.html).
* JATS full block [`//preformat[not(../p)]`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/preformat.html) to HTML5 [pre](https://www.w3.org/TR/html-markup/pre.html).
* ...see table...


