HTME offers three main advantages to Full Stack Python devs (in no particular order)...

## The Language

HTME is not a new language. It is a domain specific dialect of Python, meaning you have the full power of Python available. For example, HTME is (naturally) object oriented, so you can extend an element (or the engine) by simply subclassing it, then adding whatever functionality makes your life easier.

## The Engine

A unique and obvious advantage that HTME offers over other libraries is that it generates most of the document (including the doctype, the HTML, HEAD and BODY elements, every element inside the HEAD element, and all of the resource loading elements at the end of the BODY element) from user friendly attributes (like `title`, `author` and `scale`). You only need to build the guts of the BODY element (the *tree*) manually.

## The Elements

The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that implement flexible signatures and overloaded operators that allow you to express and mutate DOM trees in an elegant and intuitive way.