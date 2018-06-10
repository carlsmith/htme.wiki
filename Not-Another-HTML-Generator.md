HTME offers four main advantages to Full Stack Python devs (in no particular order)...

## The Language

- HTME is not a new language.

HTME is a domain specific dialect of Python, meaning you have the full power of Python available. For example, HTME is (naturally) object oriented, and we have add a few extra conveniences, so you can easily extend an element (or the engine) by simply subclassing it and weaving in whatever functionality makes your life easier.

## The Elements

- HTME is a new domain specific dialect.

The library implements a complete collection of custom element classes (covering HTML5, SVG and MathML) that implement flexible signatures and overloaded operators that allow you to express and mutate DOM trees in an elegant and intuitive way.

## The Engine

- No matter how good your dialect is, boilerplate is still boilerplate.

A unique and obvious advantage that HTME offers over other libraries is that it generates most of the document from user friendly attributes (like `title`, `author` and `scale`). You only need to build the guts of the BODY element (the *tree*) manually.

## The Freezers

- When you need a bunch of similar documents, HTME needs a few extra lines of code.

A demonstrated in [the Complete Example][1]), you can *freeze* the current state of the engine (or any element) as a string. This allows you to set the state that is common to a number of docs you want to create, and then in a loop, mutate the properties that change from doc to doc, freezing the current state at the bottom of the loop. You can then simply import the engine instance from the module you defined your docs in, making all of your docs readily available (with an optional post-processor (based on `str.format`) built in).

[1]: https://github.com/carlsmith/htme/wiki/Complete-Example