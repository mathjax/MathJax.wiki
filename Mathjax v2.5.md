This release focuses on speed improvements.

## improve HTML-CSS speed

*Goal:* get HTML-CSS to SVG speed

* Eliminate some measurements that modern browsers don't need anymore
* eliminate lots of measurements for simple output
* see [this branch and config option](https://github.com/dpvc/MathJax/blob/no-reflows/unpacked/jax/output/HTML-CSS/config.js#L38)

## two pass rendering mode

*Goal:* enable a first, faster but less precise pass, followed by a second, precise pass. 

* develop “simple” HTML-output (faster but potentially lower quality) 
  * focused on speed
  * stable across browsers.
  * development in [this branch](https://github.com/dpvc/MathJax/tree/common-html)
* incorporate two-pass mode
  * see [this extension](https://github.com/dpvc/MathJax/blob/common-html/unpacked/extensions/CHTML-preview.js)
## Leftovers

* ship the new ContentMML extension