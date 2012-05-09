### Accessibility

* Improve support for screen readers
    * See [this discussion](https://groups.google.com/group/mathjax-users/browse_thread/thread/d9141c849835300e/8361b101a1f504ef?lnk=gst&q=readwrite#8361b101a1f504ef)
* Generate alt-text for screen readers

### Localization

See [this discussion at mathjax-dev](https://groups.google.com/group/mathjax-users/browse_thread/thread/60d297302abd062d/91cb4ef911c97286?lnk=gst&q=internationalization#91cb4ef911c97286)
* What requirements are there? What does e.g. Wikipedia need?
* What are good models?


### Using MathJax as as Preprocessor

Simplify integration into javascript runners (Rhino, node.js etc)

* Create sample scripts that pipe different pieces together.
    * Examples to build on
    * well documented
* For example,
    * TeX2MathML
    * hooking MathJax into text/math editors
    * PDF output
    * epub output
    * png/SVG fallbacks via noscript tags 
        * could even be helpful for kindle kf8 generation

### Testsuite for content

Create a test environment for authors to test their content.

* Hooks for different errors are already in place
    * command error
    * fonts missing
    * character missing
* configuration checker
* Possible solutions:
    * create a configuration that focuses on these signals
    * create data collector for these
    * Additionally: hook up multiple pages via iframes -> generate report for larger projects
* should we offer this as a webservice? What could be considered?
    * Create frontend for 
        * individual equations (copy & paste)
        * HTML+TeX, HTML+MathML
        * TeX
    * Like a validator?
    * shoud we offer a js-tool that would allow to open gateway to test content on other people's server?
* How about feedback to mathjax so that we get to know more limitations, can add new features?
* This is related to platform testing (desktop, mobile, apps)


### TeX input enhancements

* implement TeX commands for commutative diagrams (AMS suggestion). Options:
    * [LaTeX package amscd](http://ctan.org/pkg/amscd) -- PRO easier to implement (in fact, **solved**) CON less powerful
    * [LaTeX package xymatrix](http://ctan.org/pkg/xymatrix) -- PRO more powerful, widespread use CON bad syntax, requires xypic -> hard to implement (see [this MathJax fork](https://github.com/sonoisa/XyJax))
* Add Cyrillic fonts in math (AMS suggestion)
    * requires: new TeX input commands, probably new web-font as well
* support texvc input (used on wikipedia)
    * **solved** via macros at [texvc/wikipedia](http://svn.wikimedia.org/viewvc/mediawiki/trunk/extensions/Math/modules/MathJax/extensions/TeX/texvc.js?view=markup)
    * For the record: some problems remain: texvc follows TeX when it comes to braces (e.g. \sqrt without braces), texvc offers euro symbol, conversion of some predefined XML entities like &amp;amp; &amp;gt; &amp;lt; (maybe &amp;apos; and &amp;quot; too?).
* implement \thickfracwithdelims (AMS suggestion)
    * **solved**
* offer instiki syntax as input -> **not a priority** (instiki never exposes its TeX syntax but converts to MathML)

### Web-presence re-organisation

Goals: designate which content goes where, simplify future maintenance

* mathjax.org
     * make mathjax.org a stable landing page -- initial information, explain basic usage/scenarios, contacts/support, sponsors.
     * reduce amount of wordpress hacks -- create/use plugins to do the job
     * reduce amount of potentially outdated information (e.g., MathJax on the web, screencasts)
     * update outdated content (e.g. FAQ)
     * Add examples from `/test` to the demos.
* github-wiki
     * add more "in-between" content -- bridging mathjax.org and the documentation
     * Use its flexibility to keep content updated (e.g. MathJax on web) 
     * Possibly move development part elsewhere -- so as to allow public to change pages that need frequent updates (e.g., MathJax on web)
     * Create Mailing list digest as a base for content (might be picked up by users to create proper pages)
* documentation
     * move from mathjax.org to github-pages? Pro:
          * docs with the code 
          * better for long-term stability of mathjax.org (the current setup creates unnecessary work when changing design at mathjax.org)
     * needed: create design to work on github
     * move frequently changing material like "Using MathJax in Web Platforms" and "The MathJax Community" into the wiki.
* Identify current interactions/linking, e.g.
     * Documentation references some www.mathjax.org pages
     * check for old dev-wiki references
     * MathJax Menu references www.mathjax.org Help Pages

### User Interface

* optional effects to indicate MathJax content & abilities ("discoverability")
    * Functionality is already in place (move over etc) TODO Example link
    * Design Questions/Scenarios:
        * how to improve "visibility" of MathJax content, i.e., indicate those parts rendered with MathJax
        * create configurations for mobile, desktop, app scenarios to improve interaction (zoom, copy&paste, screen readers)


### Latest Browser Versions and their bugs

See [[Browser Bugs]]


### Fonts & Characters

* Ability to extend coverage to additional characters
* Make font switching easier (sansserif, different fonts, cf. mailing group requests)
* font detection can always be improved...
* STIX fonts future -- should we fork? Make svg outlines, woff on our own?
* Browser extensions with WOFF fonts to speed up Mathjax. Can be easier to install than local fonts, especially on mobile platforms. (see [this discussion](http://groups.google.com/group/mathjax-users/browse_thread/thread/2b60cff3d6fd5319))

### MathML support

* in-table alignments, colspan, rowspan
* elementary math
* annotation-xml (to include non-mathml content, e.g., svg , (in particular in epub?))
* Improve linebreaking

### CSS

* problem: Internet explorer has a limitation of 32 stylesheets. (See [issue #60](https://github.com/mathjax/MathJax/issues/60))
    * This is a problem on some content management systems that already use many stylesheets themselves
    * Possible solution: combine MathJax CSS into one
* Could MathJax's SVG-CSS adapt to the page's HTML-based CSS?
* Could MathJax's HTML-CSS adapt to the page's MathML-based CSS?

### PlugIN (x-into-MathJax)

* Should we have a formal submission process, review process, repository?
* Should we have a macro repository like TeX packages (cf. texvc)? Do we want to offer some macros on the CDN?
* Should we host user contributed configurations on the CDN? For example, sponsors might find it useful, but also other interesting configurations could be of general interest.

### PlugOUT (MathJax-into-y) and Helpers

* check CHM compatibility (cf. mailing list)
* Create minimal inline javascript to reduce load for pages with low/no math. The script should check the page for math, then load MathJax if needed.
     * see for example [this discussion](http://meta.cogsci.stackexchange.com/questions/48/when-will-we-get-latex-mathematics-support-i-e-mathjax)
* Create ready-to-use releases // kits
     * Goal: kit ready to be integrated into apps
     * Example: for Readium Davide created a slim version that offered all functionality but had a small footprint
     * Mozilla/gecko & webkit specific.
     * could also be in the form of a small shell script, asking questions about what to remove from the full release