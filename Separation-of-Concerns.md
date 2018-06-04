Separating document generation into two independent concerns (where the engine generates the boilerplate and directive elements, and the DSL is used to define trees of elements) is an important aspect of the library’s design.

## The Standalone Engine

The engine has no special knowledge of the way elements work. It just converts everything to strings (that are not strings already), then concatenates it all together. With a blog site for example, you could use a Markdown parser to generate the guts of the BODY element:

``` python
doc = Engine(title='My Cool Journal', favicon='/static/favicon.png')
with open('article.md') as file: doc *= markdown.render(file.read())
```

## The Standalone DSL

The inverse is also true: Elements inherit a `__repr__` method that returns the HTML representation of the element’s current state, allowing you to define arbitrary DOM fragments that can be fed into anything that works the same way as the engine:

``` python
'<p>{CHILD}</p>'.format(CHILD=EM('hello world')) # <p><em>hello world</em></p>
```

Naturally, you can also evaluate HTME trees in the interpreter:

```
>>> DIV({'class': 'selected'}, 'spam')
<div class="selected">spam</div>
```