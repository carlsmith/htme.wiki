HTME recognises that the doctype, HTML, HEAD and BODY elements are just boilerplate, and all of the elements inside the HEAD element, as well as the LINK and SCRIPT elements at the end of the BODY element, are expressed using HTML syntax, but they never contain trees of children. This allows us to treat them as two simple lists of *directives*, one at the start of the document, and one at the end.

Automatically generating the boilerplate and directive elements obviously saves you having to type them all out, but it also means you no longer have to remember a long and growing list of dull technicalities.

## The Directive Attributes

The engine constructs all of the boilerplate and directive elements, based on the state of the *directive attributes*. They are the only attributes the `Engine` class defines. They all have sensible defaults, so you normally only need to interact with a few of them.

Note: Every directive attribute can also be passed as a keyword argument to the engine's constructor. It takes no other arguments.

This is a list of the main directive attributes, their defaults and short descriptions:

``` python
lang = 'en'            # required ISO 639-1 language code string
charset = 'utf-8'      # required character encoding string
ie_version = 'edge'    # X-UA-Compatible element or IE version string
title = ''             # the required title element or its content string
author = None          # the required author element or attribute string
description = None     # the required description element or attribute string
favicon = None         # the required favicon element or URL attribute
manifest = None        # the optional web manifest element or URL attribute
icons = []             # zero or more optional favicon and mobicon elements
installation = []      # zero or more optional HEAD resource-loading elements
augmentation = []      # zero or more optional BODY resource-loading elements
html_attributes = {}   # optional hash of extra HTML element attributes
head_attributes = {}   # optional hash of HEAD element attributes
body_attributes = {}   # optional hash of BODY element attributes
```

## Optional Elements and their Directive Values

The attributes that correspond to *optional* directive elements (`charset`, `ie_version`, `base`, `author`, `description` and `manifest`) can be set to one of three value types:

- Null: If the value is `None`, the corresponding element is omitted from the doc entirely.
- String: If the value is a string, the element is constructed automatically using the value.
- Element: If the value is an instance of an `Element` subclass, that element is used directly.

## The Installation & Augmentation

The *installation* is our term for the LINK and SCRIPT tags at the end of the HEAD element that load any CSS and JavaScript resources that should be installed before the page is rendered. The *augmentation* is how we describe the similar resource elements that are appended to the BODY.

There are helper methods (`install`, `uninstall`, `augment` and `unaugment`) that make the installation and augmentation easier to manage, and *magic element classes* (`Style` and `Logic`) that make it easier to define the individual elements.

## The Lists of Elements

The `installation`, `augmentation` and `icons` attributes are each a list of elements. There are magic classes to help with creating and removing the elements in these lists.

## The Hashes of Attributes

The `html_attributes`, `head_attributes` and `body_attributes` attributes are each dictionaries of attributes to add to the HTML, HEAD and BODY elements when the engine creates them automatically.

Note: The `lang` attribute is set on the HTML element (unless its value is currently `None`).

## The Viewport Attributes

The remaining attributes are used to configure the viewport element (which has many subattributes, making it a bit more complicated than the other directive elements).

As with all similar directive attributes, if `viewport` is `None`, no viewport element is included in the output, and if `viewport` is an instance of an `Element` subclass, the element is used directly. However, if `viewport` is `True` (the default), the element is constructed automatically from the `scale`, `scalable`, `minimum_scale`, `maximum_scale`, `width` and `height` attributes:

``` python
viewport = True
scale = 1
scalable = None
minimum_scale = None
maximum_scale = None
width = 'device-width'
height = None
```

Based on those defaults, the engine will generate this element for configuring the viewport:

``` html
<meta content="width=device-width, initial-scale=1" name="viewport">
```

## Rendering

Rendering an instance of the engine is no different to rendering elements: Rendering converts the state of the object into HTML. It *never mutates the object being rendered*.