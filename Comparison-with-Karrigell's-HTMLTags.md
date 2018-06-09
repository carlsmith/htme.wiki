HTME shares some similarities with the `HTMLTags` module from the Karrigell framework. Both use roughly the same approach to defining elements, but HTME is more advanced (and actively maintained).

The `HTMLTags` module does not have a boilerplate generator (like the HTME engine), so we can only compare how each library expresses DOM fragments.

## Karrigell Constructors

Both libraries provide concrete element classes for all HTML elements (`DIV`, `SPAN` et cetera), but HTME is based on HTML5, and it supports inline SVG and MathML seamlessly too.

Karrigell uses keywords for attributes (like Stan and friends), requiring you to remember and capitalize any attribute names that are invalid keyword arguments (Stan uses a leading underscore instead):

``` python
DIV('bar', Class='title')
```

## HTME Constructors

HTME uses dictionaries for attributes, so you never need to escape any attribute names. That approach also allows constructors and operators to behave more consistently (as you can not use keyword args with an operator, but can use a dict or an implicit tuple of children).

The HTME signature places any attributes before any children (while attributes must go after the children with libraries like Karrigell and Stan):

``` python
DIV({'class': 'title'}, 'bar')
```

## Operators

Karrigell overloads operators in a similar way to HTME, but Karrigell only implements a few operators for working with children. HTME has those operators (with variants that reset the list of children first, and variants of those variants that work with attributes too!).

HTME implements square bracket operators for accessing attributes by key and children by index, and supports slicing elements into subsets of their children.

HTME implements equality operators, iteration and more.

## Summary

HTME has an engine for generating boilerplate, uses more elegant constructor signatures, and implements a nicer set of operators. It is also actively maintained.