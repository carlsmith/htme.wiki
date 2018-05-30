Once you know our API well, it is trivial to define *magic element classes*, which inherit from one of the standard HTML element classes, but then do something non-standard, normally with the constructor (`__init__`) or the renderer (`__repr__`). For example, the following code defines a `Bullets` class that wraps each child passed to its constructor with `LI` (expanding on this example is left as an exercise for the reader):

``` python
class Bullets(UL):

    def __init__(self, *signature):

        self.attributes, children = self.signature(signature)
        self.children = Children(LI(child) for child in children)

Bullets("Coffee", "Tea", "Milk") # <ul><li>Coffee</li><li>Tea</li><li>Milk</li></ul>
```

Note: HTME bundles a collection of generic magic elements (`Comment`, `Legacy`, `Favicon`, `Mobicon`, `Anchor`, `Style` and `Logic`).

Note: Extensions will provide support for things like analytics, search engine microdata, metadata for sharing pages on Facebook and Twitter, using Google Fonts et cetera (but are unimplemented at this time).
