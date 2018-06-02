HTML documents have a doctype tag, followed by an HTML element that contains the document. The HTML element always has two children, a HEAD element that contains the document's metadata, and a BODY element that contains its content.

The HEAD and BODY elements are normally thought of as trees of recursively nested child elements. In practice though, the HEAD actually only contains a flat list of elements that are essentially *directives*. The HEAD element uses HTML syntax, but could potentially be expressed as a simple hash of properties, something like this:

```
title: HTME Docs
author: Jim Cricket
description: The official HTME documentation.
favicon: /static/favicon.png
ie_version: edge
scale: 1
```

The head ends with a list of zero or more elements, which are used to load CSS and JavaScript files before the body is parsed (the *installation*). The BODY element ends with a similar list, for loading resources after the body is parsed (the *augmentation*). Only the guts of the body is ever a tree of nested elements.

## The Engine

The `Engine` class has a `tree` attribute that is used to define the guts of the BODY. The class defines about twenty attributes that *configure* the document.

Most of the engine's attributes have common defaults, so you can usually set up a complex HTML5 document in a few lines of code, with only the guts of the body left to build. The engine also ensures all of the directive elements are rendered in the correct order.

## The Elements

Although HTME can build a document from relatively few attributes, we still need a way to define trees of elements to define *the tree* (the guts of the body). We want the elements to work like the engine, as simple containers for state that use HTML syntax to represent their current state when rendered.

Looking at a HTML DIV element, it basically has a tagname, zero or more attributes and zero or more children. Representing that as a Python class is simple. Each class has a unique name that can be used to represent the tagname, so we just need to give the class two properties, `attributes` (a dictionary that maps attribute names to values) and `children` (a list of child elements and text nodes, which are just strings).

Void elements do not have children, and special elements (comments and CDATA elements) do not have attributes or tagnames, so void and special elements just use a subset of a normal element's functionality.

Foreign elements (most SVG and MathML elements) have the same properties as a normal element (a tagname, attributes and children).

All four types of element (special, void, normal and foreign) can be represented with simple container classes, combining (at most) a name, a dict and a list. We extend the elements with operators to make it easier to mutate their internal containers.

## The Hierarchy

HTME defines four abstract element classes:

- SpecialElement
  - Used to define comments and CDATA. Only supports children and child operators.
  - Renders its opening tag, its children then its closing tag.
- VoidElement
  - Used to define IMG, BR etc. Supports tagnames, attributes and attribute operators.
  - Renders using this template: `<tagname attributes>`
- NormalElement
  - Used to define DIV, SECTION etc. Supports tagnames, attributes, children and all operators.
  - Renders using this template: `<tagname attributes>children</tagname>`
- ForeignElement
  - Used to define all SVG and MathML elements except DESC (which is a normal element).
  - Elements that are HTML5 and SVG elements are all defined as normal elements.
  - Supports tagnames, attributes, children and all operators.
  - Renders using the normal element template when the element has children.
  - Renders using this template when the element has no children: `<tagname attributes/>`

All of the concrete element classes (`DIV`, `ASIDE`, `P` etc) inherit from exactly one of the abstract element classes. None of the concrete element classes implement anything beyond defining their tagname. Each of their bodies just contains a pass statement.
