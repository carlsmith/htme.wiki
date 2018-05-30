> Flat is better than nested.

Stan and Brevè are the only other libraries that I know of that generate HTML using a Python DSL. However, you still need to build the entire document manually, in this case, from s-expressions, defined using recursively nested lists and tuples. This is a typical Brevé example (based on [the project README][1]):

``` python
html [
    head [
        title [ 'A Brevé Template' ]
    ],

    body [
        h1 [ 'Briefly, Brevé' ], br,
        div ( _class = 'brevé', style = 'text-align: center') [
            span [ '''
                As you can see, Brevé maps very
		        directly to the final HTML output.
            ''' ]
        ]
    ]
]
```

[1]: https://github.com/cwells/breve

With HTME, you could reproduce the previous example (manually) something like this:

``` python
html = HTML(HEAD(TITLE('A HTME Template')), BODY(H1('Highly HTME'), BR))
html[1] *= DIV({'class': 'htme', 'style': 'text-align: center'})
html[1][2] *= SPAN('''
    HTME creates whole documents, which
    can be frozen, then post-processed.
    ''')
```

The Stan example nests everything in a one big compound expression. HTME can do that of course, but the operators make it easier to build trees over multiple smaller statements.

In HTME, an element renders its children when the element itself is rendered. Recursively rendering trees of children just happens implicitly. This is important as it allows you to *think about* rendering in terms of simply concatenating strings of HTML together (not explicitly flattening recursively nested sequences).
