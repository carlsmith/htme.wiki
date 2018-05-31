The project uses the [`doctest`][1] module from the Standard Library for all of its tests.  Most of the docstrings in `htme.py` include simple inline tests which double as examples of how the API works.

Doctests might not suit every project, but they work well for testing a modular code generator.

## The Tests

Doctests work like an interactive interpreter session. As HTME rendering is deterministic, we can just evaluate an element and provide its HTML equivalent. The `doctest` module checks that they match. For example, we can include the following code in a docstring, and `doctest` will check that the expression after the prompt (`>>>`) generates the output on the following line:

```
>>> DIV({"class": "button"})
<div class="button"></div>
```

Using `doctest` keeps things simple, with each block of code and its tests in the same place. It also makes it easy for new contributors to update the test suite when they edit something.

## The Test File

To save have example HTML documents in the docstrings, we have an external file (`test.htme`) that is still being developed. It currently contains one HTML document (it will soon contain a collection of them) which is used to test the engine's output against.

All of the `Engine` methods are already doctested, but we still want to make sure the output all comes together exactly as we expect. The deterministic rendering process makes this simple (compare two strings for equality), so we still use `doctest` to ensure the generated docs match the test docs.

## The Runner

You import `htme` as a module to use the library (normally with `from htme import *`). You run the library as a script to execute its test suite. You can pass arguments to the script as documented in [the `doctest` docs][1].

The `doctest` approach allows us to use the same tests for Python 2 and 3, by just running `htme.py` as a script with each interpreter.

[1]: https://docs.python.org/2/library/doctest.html
