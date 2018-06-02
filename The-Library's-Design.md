HTML documents have a doctype tag, followed by an HTML element that contains the document. The HTML element always has two children, a HEAD element that contains the document's metadata, and a BODY element that contains its content.

## Metadata Directives

The HEAD and BODY elements are normally thought of as trees of recursively nested child elements. In practice though, the HEAD actually only contains a flat list of elements that are essentially *directives*. The HEAD element uses HTML syntax, but could potentially be expressed as a simple hash of properties, something like this:

```
title: HTME Docs
author: Jim Cricket
description: The official HTME documentation.
favicon: /static/favicon.png
ie_version: edge
scale: 1
```

The head ends with a list of zero or more elements, which are used to load CSS and JavaScript files before the body is parsed (the *installation*). The BODY element ends with a similar list, for loading resources after the body is parsed (the *augmentation*). In practice, only the guts of the body ever contains a tree of nested elements.

## The Engine

The `Engine` class is used to generate documents. It has a `tree` attribute that is used to define the guts of the body, and another twenty or so attributes that *configure* the document.

Most of the engine's attributes have common defaults, so you can usually configure it to generate a complex HTML5 document in a four or five lines of code, with only the guts of the body left to define. The engine also ensures that all of the directive elements are rendered in the correct order (as recommended by the HTML5 Boilerplate Project).

## The Elements

We want the elements to work like the engine (as simple containers that use HTML syntax to represent their current state when rendered).

## Element State

Looking at a normal HTML element, a DIV for example, it basically has a tagname, zero or more attributes and zero or more children. Representing that as a Python class is simple. Each class has a unique name that can be used to represent the tagname, so we just need to give the class two properties, `attributes` (a dictionary that maps attribute names to values) and `children` (a list of child elements and text nodes, which are just strings).

Void elements (like IMG, BR and LINK) are like normal elements, but without children.

Special elements (comments and CDATA elements) do have children (normally just a text node), but not have attributes or tagnames.

Foreign elements (most SVG and MathML elements) have the same properties as a normal element (a tagname, attributes and children).

All four types of element (special, void, normal and foreign) are implemented as simple containers, needing no more than a name, a dict and a list to represent their state.

## Element Methods

For simple convenience, we extend all elements with `freeze` and `write` methods, along with a set of operators. Which operators an elements has depends on the type of element it is.

The operators are internally implemented as two mixins. One defines the operators for elements with attributes (void elements), the other defines the operators for elements with children (special elements). Those elements that have attributes and children (normal elements and foreign elements) simply use both mixins.

## The Hierarchy

HTME defines four abstract element classes, one for each type of element (special, void, normal and foreign). The abstract class that an element's concrete class is derived from determines whether the element has a tagname or attributes or children, which of the two sets of operators it supports (or both), and its grammar.

The four abstract element classes are listed below with details of how they work:

- `SpecialElement`
  - This class only exists cover a couple of edge cases (comments and CDATA).
  - It only supports children and child operators.
  - These elements have unique `opener` and `closer` attributes that define their tags.
  - Renders by simply concatenating the `opener`, the `children` and the `closer`.
- `VoidElement`
  - Used to define `IMG`, `BR` etc. Supports tagnames, attributes and attribute operators.
  - Renders using this template: `<tagname attributes>`
- `NormalElement`
  - Used to define `DIV`, `SECTION` etc. Supports tagnames, attributes, children and all operators.
  - Renders using this template: `<tagname attributes>children</tagname>`
- `ForeignElement`
  - Used to define all SVG and MathML elements except DESC (which is a normal element).
  - Elements that are both HTML5 and SVG elements are all defined as normal elements.
  - Supports tagnames, attributes, children and all operators.
  - Renders using the normal element template when the element has children.
  - Renders using this template when the element has no children: `<tagname attributes/>`

All of the concrete element classes (`DIV`, `ASIDE`, `P` etc) inherit from exactly one of the abstract element classes. None of the concrete element classes implement anything beyond defining their tagname. Each of their bodies just contains a pass statement.
