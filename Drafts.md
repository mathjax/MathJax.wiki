This page is for collecting drafts of (potential)

* documentation pages
* technical blog posts
* anything else that can be public while working on it

## Wysiwyg math editors

Since not all of these use MathJax, it's not clear where to put them.

* http://ubermeatshield.github.com/MathEditor/ (open source)
* [wysiwhat](http://wysiwhat.github.com/Aloha-Editor/) (open source, not quite wysiwyg)
* http://www.wiris.net/demo/editor/demo/en/
* http://www.mathicando.com/en/
* http://sharemath.com/en/
* http://www.hostmath.com/Default.aspxen/
* http://formulasheet.com/#r%7Ced

## A MathJax Q&A -- fonts

A MathJax Q&A -- fonts

A topic that comes up regularly on the MathJax user group, on Twitter or through email is fonts. Fonts (for the web) are in themselves a complicated topic and the added complexities of MathJax’s typesetting makes this not as easy to explain as you might think.

# The basic question: which fonts can you use with MathJax?

MathJax currently only supports two sets of fonts

* MathJax fonts (based on Computer Modern)
* STIX fonts

You can imagine that we would love to offer a wider support of fonts. However, the technological and legal restrictions make this far less trivial that you might think.

# the next question: do I have to install these?

That’s the best part: No. 

MathJax is designed to “just work” -- no visitor to a website using MathJax is expected to have anything installed (well, ok, we do expect a [reasonably modern browser]() ;) ).

# How is that possible?

MathJax will dynamically download the MathJax fonts from the server that hosts MathJax. These fonts will be downloaded in a so-called [webfont format](). There are different such formats and MathJax will choose the one that’s suitable for the browser. Thankfully, WOFF is now an official W3C recommendation, so in the future, webfonts will simply equal WOFF.

# So I shouldn’t install these fonts?

It’s perfectly alright to install either font locally. MathJax will recognize their presence and use the locally installed fonts.

This has a practical benefit, too: when you visit a page using MathJax, MathJax will not have to download the fonts which will give you a small performance boost. 

(It’s not that big a boost for two reasons: 1) your browser will cache the webfonts after the first download 2) downloads are not the big performance hit, our beautiful typesetting is)

# Why can’t I get the STIX fonts as webfonts?

The STIX fonts are currently not available in a webfonts format. We’re working with the STIX group to create webfonts in the near future.

# Why can’t I just use an arbitrary font like Arial or Comic Sans?

There are very few fonts that contain mathematical characters so typesetting mathematical content is not possible with almost all fonts.

# Ok, but why can’t I just use any of the fonts that contain mathematical characters?

MathJax achieves the highest typesetting quality available on the web -- our goal is LaTeX-quality typesetting after all. This level of typesetting requires a lot of complicated computation of character placements so that  the mathematical content fitssmoothly into the surrounding text.

To be able to position the characters well, MathJax needs to have very specific knowledge of the dimensions of each character in the fonts. 

These dimensions can’t be calculated on the fly as javascript cannot access that kind of information of a font file -- so we collect that information in our development process.

# Ok, so why don’t you add support for those fonts that contain mathematical characters? 

We’re working on it. The problem is that there are few free fonts and even fewer open-source fonts with mathematical characters out there.

In addition, to fully support a font, we usually have to modify the font in two ways:

* add special characters to the font.
     * These are used to circumvent the problematic behavior of some browsers with respect to webfonts.
* create webfont versions of the font
     * This includes breaking up the font into a several pieces. To improve performance, MathJax will only load those “webfont-pieces” that contain characters actually used in a page.

In other words, to fully support a font (webfonts and even ship it), it needs to be available under a very flexible license, e.g., an open source license.

# Will you support non-libre fonts?

We would like to do so but licensing restrictions will most likely prevent us from supporting them fully.

Most likely, supporting locally installed fonts is the best we will be able to do. This would be enough for 

# Ok, let’s do specifics. Will you support Cambria Math?

No. This might surprise you, but there’s a really odd problem with Cambria Math: it stores mathematical characters outside the unicode range. This means we cannot address these characters in javascript -- at all.

 