Some people really like templating languages. HTME aims to be the best option for those who do not. This document will not make a case either way, but we still need to at least make a *comparison*. This example is taken from [the Jinja 2 homepage][1], a very popular templating language:

``` html
<title>{% block title %}{% endblock %}</title>
<ul>
{% for user in users %}
  <li><a href="{{ user.url }}">{{ user.username }}</a></li>
{% endfor %}
</ul>
```

[1]: http://jinja.pocoo.org/docs/2.10

With HTME, you will normally generate a lot of the document automatically, but the element API is still flexible enough to do it manually. The previous Jinja 2 code could be written like this:

``` python
Tree(TITLE(title), UL(LI(Anchor(user.url, user.username)) for user in users))
```

Note: The `Tree` class implements a container element that does not have a tagname or attributes, only children (with the appropriate signature and operators). When rendered, a tree just concatenates its children together.

Note: The `Anchor` class is *magic*. Magic elements have names that contain lowercase letters (standard elements do not). Magic elements subclass standard elements to implement non-standard signatures (as with `Anchor`) or other functionality. See [the Extending HTME article][1] for more information.

[1]: https://github.com/carlsmith/htme/wiki/Magic-Elements