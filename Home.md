# The Hypertext Markup Engine

The is the wiki for HTME, the Pythonic HTML5 code generator.

This wiki contains short articles about all sorts of stuff, from library features to the reasons for certain aspects of the design.

If you are new to HTME, you should read [the project README][1].

Our [source code][2] is optimized for readability, and is fully documented with commentary.

The project uses the `doctest` module with simple inline tests in almost all of our docstrings. These tests double as examples of how everything works (written just like an interactive interpreter session).

Doctests might not suit every project, but they work well for testing a code generator. It also keeps things simple, all in a single file.

You import `htme` as a module to use the library, and run the library as a script to execute its test suite. This also allows us to use the same tests for Python 2 and 3, by just running `htme.py` with each interpreter.

[1]: https://github.com/carlsmith/htme/blob/master/README.md
[2]: https://github.com/carlsmith/htme/blob/master/htme.py