> Beautiful is better than ugly.

Some people really like templating languages. HTME aims to be the best option for those who do not. This document will not make a case either way, but we still need to at least make a *comparison*. This example is taken from [the homepage of the popular templating language, Jinja 2][1]:

``` html
<title>{% block title %}{% endblock %}</title>
<ul>
{% for user in users %}
  <li><a href="{{ user.url }}">{{ user.username }}</a></li>
{% endfor %}
</ul>
```

[1]: http://jinja.pocoo.org/docs/2.10

With HTME, you will normally generate a lot of the document automatically, but the dialect is still flexible enough to do it manually too. The previous Jinja 2 code could be written like this:

``` python
tree = Tree(TITLE(title)) # The Tree class defines an abstract container element
tree *= UL(LI(A({'href': user.url}, user.username)) for user in users)
```
