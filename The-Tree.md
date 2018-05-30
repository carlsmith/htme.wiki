The `Tree` class implements a container element (with children, but no tag name or attributes) which is used as a root container for building trees of HTML.

The engine has a `tree` attribute, which refers to an initially empty instance of `Tree`.

Whenever an engine instance is rendered or frozen, its `__repr__` method builds the document from the directive attributes and the `tree` attribute. The tree defines the guts of the document's BODY element.

## Operators

The operators work with engines (just like elements and slices), operating on the `tree`. For example, the following code creates an engine, then appends three empty DIVs to its tree:

``` python
doc = Engine()
doc *= DIV(), DIV(), DIV()
```

Note: When passing empty elements as children (to a constructor or operator), you can just pass in the class itself, so the following example is equivalent to the last:

``` python
doc = Engine()
doc *= DIV, DIV, DIV
```

## Limitations

You cannot operate on the tree’s attributes (it does not have any). Similarly, you cannot operate on the children of a void element. You do not need to remember these restrictions though, as you will not normally attempt irrational operations, like appending a child to a BR element. Even if you did, the exceptions would be logical:

```
>>> br = BR()
>>> br *= P
Traceback (most recent call last):
  File "docs.py", line 2, in <module>
    br *= P
TypeError: unsupported operand type(s) for *=: 'BR' and 'P'
```
