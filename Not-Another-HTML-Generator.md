HTME offers four main advantages to Full Stack Python devs (in no particular order)...

## The Language

HTME is not a new language. It is a domain specific dialect of Python, meaning you have the full power of Python available. For example, HTME is (naturally) object oriented, so you can extend an element (or the engine) by simply subclassing it, then adding whatever functionality makes your life easier.

## The Engine

A unique and obvious advantage that HTME offers over other libraries is that it generates most of the document from user friendly attributes (like `title`, `author` and `scale`). You only need to build the guts of the BODY element (the *tree*) manually.

## The Elements

The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that implement flexible signatures and overloaded operators that allow you to express and mutate DOM trees in an elegant and intuitive way.

## The Freezers

HTML gives you a very simple way to create a bunch of similar documents with a few extra lines of code (as in [the Complete Example][1]). You can *freeze* (capture and store) the current state of the engine (as a string) and later request a copy (optionally post-processing the copy in the process). This allows you to set the state that is common to all of the docs you want to create, and then in a loop, mutate the properties that change from doc to doc, freezing the current state at the bottom of the loop. You can then  import the engine instance from the module you define you docs in, with all of your frozen docs in its *freezer*.

[1]: https://github.com/carlsmith/htme/wiki/Complete-Example