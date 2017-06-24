[Context analysis](https://en.wikipedia.org/wiki/Context-sensitive_grammar) is a parsing or convertion procedure, that must be avoid when is not precise and objective... 

## Perfect mapping HTML5-JATS tags ##

With these tags, the convertion from a XHTML-Simple-JATS to XML-Simple-JATS is context-free, not need any context analysis to confirm its semantic.
    
| JATS tag  |  HTML5 tag |
|-----  |  ------|
[abbrev](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/abbrev.html) | [abbr](https://developer.mozilla.org/en/docs/Web/HTML/Element/abbr)
[article](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html) | [article](https://developer.mozilla.org/en/docs/Web/HTML/Element/article)
[p](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/p.html) | [p](https://developer.mozilla.org/en/docs/Web/HTML/Element/p)
[sec](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sec.html) | [section](https://developer.mozilla.org/en/docs/Web/HTML/Element/section)
[table](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/table.html) | [table](https://developer.mozilla.org/en/docs/Web/HTML/Element/table)
...|...
[bold](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/bold.html) | [b](https://developer.mozilla.org/en/docs/Web/HTML/Element/b)
[italic](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/italic.html) | [i](https://developer.mozilla.org/en/docs/Web/HTML/Element/i)
[sub](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sub.html) | [sub](https://developer.mozilla.org/en/docs/Web/HTML/Element/sub)
[sup](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sup.html) | [sup](https://developer.mozilla.org/en/docs/Web/HTML/Element/sup)
...|...

Notice: the `table`, `sub`, `sup`  tags are also name-equivalences, but only `table`  is a module imported from HTML. 

## Perfect XSLT JATS-to-HTML5 mapping  ##

With these *XPath*es, the convertion from a XHTML-Simple-JATS to XML-Simple-JATS not need any context analysis to confirm its semantic. 

* JATS's `graphic` and `@xlink:href` to HTML5's `img` ad `@src`
* JATS inline [`//p//preformat`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/preformat.html) (valid?? render as inline??) to  [`kbd`](https://www.w3.org/TR/html-markup/kbd.html).
* JATS full block [`//preformat[not(../p)]`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/preformat.html) to HTML5 [pre](https://www.w3.org/TR/html-markup/pre.html).
* ...see table...

see also [JATS `fig`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/fig.html) [HTML5 `figure`](https://developer.mozilla.org/en/docs/Web/HTML/Element/figure), etc.

