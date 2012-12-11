This page collects features that came out of a number of discussions on the mailing lists.

### Accessibility

* See [[Accessibility goals]]
* Improve support for screen readers
    * See [this discussion](https://groups.google.com/group/mathjax-users/browse_thread/thread/d9141c849835300e/8361b101a1f504ef?lnk=gst&q=readwrite#8361b101a1f504ef)
* Generate alt-text for screen readers

### Localization

See [[MathJax v2.x potential feature: localization]]

## Testing

Besides MathJax's [own testing suite](https://github.com/mathjax/MathJax-test) for our development, MathJax is being used in other environments.

To enable reliable use of MathJax, the ability to integrate MathJax testing into other environments is critical.


### Testsuite for content

A key MathJax goal is further the adoption of MathML in HTML. Content producers are still hesitant to output MathML in HTML and prefer images despite using an internal XML/MathML workflow.

Creating a test environment for authors to test their content will allow users to reliably switch to MathML output.

Additionally, content testing could allow content producers to find optimal configurations.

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
    * should we offer a js-tool that would allow to open gateway to test content on other people's server?
* How about feedback to mathjax so that we get to know more limitations, can add new features?
* This is related to platform testing (desktop, mobile, apps)


### Speed testing

MathJax doesn't have any performance tests which makes it hard to track down misconfigurations and other speed related issues.

peter: Sean Hogan's code has some tests -- can we do something with it?

* Provide basic statistics on what speed to expect
* Create optimized configurations that are designed specifically for the content, loading all components that will be needed on the page right away
    * this would also be great for local installations where perceived speed issues are really only the inital load -- could we load all of MathJax on load? Could we optimize calculations given the browser context e.g. on a mobile device? 

### Internal testing

* functional testing 
* regression testing
* [[Fuzz-testing]]
* jasmine, mocha 

### Using MathJax outside the DOM

In its current model, it depends on the DOM. This is a serious restriction for certain testing scenarios.

* Simplify integration into javascript runners (Rhino, node.js etc)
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

### TeX input enhancements

One of MathJax's core goals is emulation of (parts of) LaTeX. Currently, the basic TeX and LaTeX math-mode commands are supported.

* implement TeX commands for commutative diagrams (AMS suggestion). Options:
    * [LaTeX package amscd](http://ctan.org/pkg/amscd) -- PRO easier to implement (in fact, **solved**) CON less powerful
    * [LaTeX package xymatrix](http://ctan.org/pkg/xymatrix) -- PRO more powerful, widespread use CON bad syntax, requires xypic -> hard to implement (see [this MathJax fork](https://github.com/sonoisa/XyJax))
* Add Cyrillic fonts in math (AMS suggestion)
    * requires: new TeX input commands, probably new web-font as well
* implement \thickfracwithdelims (AMS suggestion)
    * **solved**
* offer instiki syntax as input -> **not a priority** (instiki never exposes its TeX syntax but converts to MathML). fred: actually instiki just uses itex2MML and I think has an option to use blahtex. Both tools are open source so the syntax is known. peter: true but we should probably open up another section for "input processors"?


### User Interface

MathJax provides an interface to the mathematical content. This is key part to its accessibility goals but also goes beyond this to giving users better ways to find and interact with mathematical content.

* optional effects to indicate MathJax content & abilities ("discoverability")
    * Functionality is already in place (move over etc) TODO Example link
    * Design Questions/Scenarios:
        * how to improve "visibility" of MathJax content, i.e., indicate those parts rendered with MathJax
        * create configurations for mobile, desktop, app scenarios to improve interaction (zoom, copy&paste, screen readers)


### Latest Browser Versions and their bugs

MathJax is designed to support all modern browsers equally. One challenge is to deal with bugs in browsers. While we aim to solve them upstream, we have to deal with them downstream when necessary.

See [[Browser Bugs]]


## Typesetting/Rendering

MathJax is, at its core, a MathML rendering engine. One of the key goals of MathJax is to enable users to get the same typesetting experience they would expect from a native browser implementation.

### Fonts & Characters

Font and character support is a basic (and endless) problem of typesetting. MathJax currently supports its own fonts (based on Computer Modern) as both locally installed and in various webfont formats. STIX fonts are supported when locally installed. MathJax needs to know the metrics of the fonts involved to correctly calculate the CSS for the HTML-CSS output. This makes it hard to add more font options. MathJax also lacks a certain basic typesetting abilities that we were not yet able to implement.

* Ability to extend coverage to additional characters
* Make font switching easier (sansserif, different fonts, cf. mailing group requests)
* font detection can always be improved...
* STIX fonts future -- should we fork? Make svg outlines, woff on our own?
* Browser extensions with WOFF fonts to speed up Mathjax. Can be easier to install than local fonts, especially on mobile platforms. (see [this discussion](http://groups.google.com/group/mathjax-users/browse_thread/thread/2b60cff3d6fd5319))
* Update some glyphs from the MathJax fonts used to stretch operators (see [this issue](https://github.com/mathjax/MathJax/issues/316) and [this dicussion](https://groups.google.com/forum/#!msg/mathjax-dev/1Nm6l-TMDAA/NtGzWL2DszEJ))

### MathML support

One of the key goals of MathJax is to enable MathML3 support in all modern browsers. We currently support almost all Presentation MathML and no Content MathML.

Missing MathML features.
* in-table alignments, colspan, rowspan
* elementary math
* annotation-xml (to include non-mathml content, e.g., svg , (in particular in epub?))
* Improve linebreaking

Content Mathml. We should investigate David Carlisle's javascript based solution using his xslt. 

Yet another David-Carlisle-based feature would be to use [this](http://code.google.com/p/web-xslt/source/browse/trunk/pmml2tex/) for MathML to TeX output.

### CSS

MathJax faces several issues with CSS interaction and support.

* problem: Internet explorer has a limitation of 32 stylesheets. (See [issue #60](https://github.com/mathjax/MathJax/issues/60))
    * This is a problem on some content management systems that already use many stylesheets themselves
    * Possible solution: combine MathJax CSS into one
* Could MathJax's SVG-CSS adapt to the page's HTML-based CSS?
* Could MathJax's HTML-CSS adapt to the page's MathML-based CSS?

## Plugins

MathJax is designed in a modular fashion, allowing both input and output plugins.

Additionally, other software with plugin models (such as CMS, LMS etc) have the need to incorporate MathJax into their systems as easily as possible.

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