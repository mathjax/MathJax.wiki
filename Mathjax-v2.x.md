*Note on modus operandi: rename this to `MathJax vN.m` (and update [Mathjax blacklog]) when it's decided so that this page name can be reused*

This release focuses on speed improvements.

## improve HTML-CSS speed

*Goal:* get HTML-CSS to SVG speed

* Eliminate some measurements that modern browsers don't need anymore
* eliminate lots of measurements for simple output

## two pass rendering mode

*Goal:* enable a first, faster but less precise pass, followed by a second, precise pass. 

* develop “simple” HTML-output (faster but potentially lower quality) 
  * jqmath(-like) output
    * (optional: jqmath input)
  * CSS stylesheet for MathML as preview/output 
    * cf. https://github.com/fred-wang/mathml.css

## Leftovers

* ship the new ContentMML extension