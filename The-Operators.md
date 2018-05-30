
Keep in mind that (mutating the containers that hold its attributes or children). Operations that replace the attributes or children replace the contents of the container, not the container itself.

The idea that elements and documents are just mutable containers that can be rendered as HTML is where HTME began. It is really important for the containers that the elements are constructed from to be mutated in place.


The four most important are *update children*, *replace children*, *update attributes* and *replace attributes*.

You can append one or more children to an element like this:

``` python
element *= childA, childB, childC …
```

You can replace all of the children of an element with one or more elements like this:

``` python
element /= childA, childB, childC …
```

You can update one or more of an element's attributes like this:

``` python
element **= { A: value, B: value, C: value … }
```

And, you can replace all of the attributes of an element with one or more attributes like this:

``` python
element //= { A: value, B: value, C: value … }
```
The mnemonic maps one star to child arrays and two stars to attributes dicts, then swaps any stars for slashes to replace (not update) the items in the container.

#### Square Bracket Operators

You can use square brackets to reference and assign to the attributes of an element by key:

``` python
>>> p = P()
>>> p['id'] = 'synopsis'
>>> print(p)
<p id="synopsis"></p>
>>> p['id']
'synopsis'
```

You can also use square brackets to reference children by index (recursively). This expression evaluates to the second child of the first child of `element`:

``` python
element[0][1]
```

Naturally, you can assign to an index, replacing the child that was there:

``` python
>>> div = DIV(P("first"), P("second"))
>>> div[0] = ASIDE("replacement")
>>> div
<div><aside>replacement</aside><p>second</p></div>
```

If you assign more than one child to an index, all of the children are inserted (in the same order):

``` python
>>> div = DIV(P("first"), P("second"))
>>> div[0] = SPAN("one"), SPAN("two"), SPAN("three")
>>> div
<div><span>one</span><span>two</span><span>three</span><p>second</p></div>
```

#### Equality Operators

When elements are compared for equality (using the `==` and `!=` operators), it is their HTML string representations that are actually compared. Attributes are rendered deterministically (the names are sorted alphabetically), so this always works:

``` python
>>> DIV({'class': 'A', 'id': 'B'}) == DIV({'id': 'B', 'class': 'A'})
True
```

#### Element Iteration

You can directly iterate over an element’s children:

``` python
ids = [ child["id"] for child in element ]
```

Each element has properties named `attributes` and `children` that refer to its attributes dict and child array, so you can do stuff like this too:

``` python
for key, value in element.attributes.items(): print(key, "->", value)
```

#### Slicing Children

You can slice an element just like a list:

``` python
element[:]  # a list of every child
element[2:] # a list of all but the first two children
```

Slice operations actually evaluate to an instance of `Children`, which is a pure superset of `list`. Instances of `Children` do everything that lists do, but also support all of the element operators, operating on every element in the slice. For example, the following statement updates the `class` attribute of each child of `element`, except the first two:

``` python
element[2:] **= {"class": "button"}
```

#### Compound Expressions

Naturally, you can combine operators in anyway that makes sense:

``` python
element[0][-1] **= {"class": "button"}
```

Note that, as only one attribute is being assigned to in the last example, this would be more idiomatic:

``` python
element[0][-1]["class"] = "button"
```
