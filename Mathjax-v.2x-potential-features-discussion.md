### Testsuite for content

* generate profile of content (fonts, chars, TeXcommands)
* Feedback to MJ so that we know limitations, can add new features
* offer as a web service (will present cross-domain issues)
* platform testing (desktop, mobile)
* configuration checker

### Localization

* long term integration into the codebase
* sustainable localization model
* ease of use for contributors/volunteers to add localizations

### Fonts & Characters

* Ability to extend coverage to additional characters
* Make font switching easier (sansserif, different fonts, cf. mailing group requests)
* font detection can always be improved...
* STIX fonts future
* data for local fonts other than STIX

### MathML support

* in-table alignments, colspan, rowspan
* elementary math
* annotation-xml (to include non-mathml content, e.g., svg , (in particular in epub?))
* Improve linebreaking

### CSS

* problem: IE limitations of 32 stylesheets → make MathJax combine its CSS’s into one
* SVG-CSS should respect/adapt more page-CSS

### Latest Browser Versions and their bugs

* IE 10beta -- now 32 different IE modes?
* Chrome 18 bugs (cf. tracker)

### PlugIN (x-into-MathJax)

* Submission, review process

### PlugOUT (MathJax-into-y)

* CHM (cf. mailing list)

### MathJax as as Preprocessor

* Use MathJax as MathML generator (editors, node.js etc)
* create fallback images
* PDF output
* epub output

### User Interface

* move-over effects to indicate MathJax content & abilities ("discoverability")
* Zoom // menu-trigger improvements
* Accessibility for screen readers

### TeX input enhancements

* commutative diagrams (AMS)
* wikipedia’s texvc commands
* instiki commands
* Cyrillic fonts in math (AMS)
* \thickfracwithdelims (AMS)

### Web-presence re-organisation

Goal: make the web-presence more stable for future maintenance

* mathjax.org
     * make mathjax.org a stable landing page -- initial information, explain basic usage/scenarios, contacts/support, sponsors.
     * reduce amount of wordpress hacks -- create/use plugins to do the job
     * reduce amount of potentially outdated information (e.g., MathJax on the web, screencasts)
     * update outdated content
* github-wiki
     * add more "in-between" content -- bridging mathjax.org and the documentation
     * Use its flexibility to keep content updated (e.g. MathJax on web) 
     * Possibly move development part elsewhere -- so as to allow public to change pages that need frequent updates (e.g., MathJax on web)
     * Create Mailing list digest as a base for content (might be picked up by users to create proper pages)
* documentation
     * move from mathjax.org to github-pages
          * docs belong with the code 
          * better for long-term stability of mathjax.org (the current setup creates unnecessary work when changing design at mathjax.org)
     * create design to work on github
     * move frequently changing material like "Using MathJax in Web Platforms" and "The MathJax Community" into the wiki.