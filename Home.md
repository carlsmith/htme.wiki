# The Hypertext Markup Engine

Welcome to the HTME Wiki. Our docs are all hosted here.

The Hypertext Markup Engine is a HTML5 code generator that is simple and Pythonic.

The [source is available][1] as a [GPL3 licensed][2], documented, doctested, 60K file (`htme.py`) that works with all modern versions of Python 2 and 3. HTME only depends on the Standard Library, so you can just copy the file into your project to get started.

[1]: https://github.com/carlsmith/htme/blob/master/htme.py
[2]: https://github.com/carlsmith/htme/blob/master/LICENSE.txt

## Not Another Python HTML Generator

One obvious advantage that HTME offers over other libraries is that it generates most of the document (including the doctype, the HEAD and BODY elements, everything inside the HEAD element, and all of the resource loading elements at the end of the BODY), from user friendly attributes, like `title`, `author` and `scale`. You only need to build the guts of the BODY element manually.

Another striking aspect of HTME is its Pythonic API. The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that use flexible signatures and overloaded operators to allow Python to express and mutate DOM fragments and HTML documents easily.

The library bundles a small collection of *magic elements* that extend standard HTML elements with extra functionality. As HTME is object oriented, you can also subclass any of its elements (or the engine) and add whatever functionality your project needs.

## Learn to use HTME

There is a simple example in [the project README][1] that will give you a quick idea of how HTME works.

All of the project's documentation is in [the GitHub wiki][2].

The [source code][3] is optimized for readability, and is fully documented with commentary. The docstrings also contain inline doctests that offer examples of how almost every function works.

[1]: https://github.com/carlsmith/htme/blob/master/README.md
[2]: https://github.com/carlsmith/htme/wiki
[3]: https://github.com/carlsmith/htme/blob/master/htme.py