### Localization

See [[MathJax v2.x potential feature: localization]]

### Fonts & Characters

* Add STIX and Asana support
     * Create fontdata and webfonts
     * investigate potential for crowdsourcing fontdata generation
* Investigate font mixing/switching, using document font for alpha-numeric characters.

### TeX input enhancements

* incorporate Davide's amscd code.
* investigate a LaTeX2e extra symbols extension. 

### MathML support

Missing features (from [the documentation](http://docs.mathjax.org/en/latest/mathml.html))
* elementary math tags: mstack, mlongdiv, msgroup, msrow, mscarries, and mscarry.
* alignment groups in tables
* right-to-left rendering
* annotation-xml (to include non-mathml content, e.g., svg , (in particular in epub?))
* complete table attributes (e.g., columnspan and rowspan)

Other topics
* Improve line-breaking
* Investigate Davide Carlisle's Content to Presentation xslt/javascript solution.