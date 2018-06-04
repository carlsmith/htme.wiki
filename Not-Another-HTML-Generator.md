There are many HTML code generators for Python, but none are very Pythonic. HTME offers three main advantages to Full Stack Python developers.

## The Language

HTME is not a new language. There is no HTME compiler. It is just a Python library that implements the objects you need to use Python to define HTML.

Using Python to define a domain specific dialect allows you to use the full power of Python in your document generators. It also makes it easy for library authors to implement OO features that would be complicated in a templating language. For example, you can extend HTME by subclassing its elements (or the engine) and extending them with whatever functionality makes your life easier.

## The Engine

Another obvious advantage that HTME offers over other libraries is that it generates most of the document (including the doctype, the HEAD and BODY elements and the *directive elements* (everything inside the HEAD element, and all of the resource loading elements at the end of the BODY element)), from user friendly attributes, like `title`, `author` and `scale`. You only need to build the guts of the BODY element manually.

## The Elements

The third good reason to consider using HTME is the Pythonic API. The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that use flexible signatures and overloaded operators to express and mutate DOM trees in an elegant and intuitive way.
