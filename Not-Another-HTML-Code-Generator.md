> Simple is better than complex.

One obvious advantage that HTME offers over other libraries is that it generates most of the document (including the doctype, the HEAD and BODY elements, everything inside the HEAD element, and all of the resource loading elements at the end of the BODY element), from user friendly attributes, like `title`, `author` and `scale`. You only need to build the guts of the BODY element manually.

The other good reason to consider using HTME is its Pythonic API. The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that use flexible signatures and overloaded operators to express and mutate DOM trees in an elegant and intuitive way.

As HTME is object oriented, you can subclass any of its elements (or the engine) and extend the library with whatever functionality makes your life easier. The library bundles a small collection of *magic elements* to get you started.