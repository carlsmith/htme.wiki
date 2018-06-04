HTML documents consist of a doctype tag, followed by an HTML element that contains the actual document. The HTML element contains the HEAD element (that contains the metadata) and the BODY element (that contains the content).

# The Directive Elements

The HTML element is a tree of recursively nested child elements, however there are no trees in the HEAD element. In practice, the head only contains a flat list of elements that are essentially *directives*. These *directive elements* use HTML syntax, but could potentially be expressed as a flat hash of simple properties, something like this:

```
title: HTME Docs
author: Jim Cricket
description: The official HTME documentation.
favicon: /static/favicon.png
ie_version: edge
scale: 1
```

The head ends with an optional list of directive elements for loading CSS and JavaScript files ahead of the body is parsed (the *installation*). The body ends with a similar list (the *augmentation*). In practice, only the guts of the body ever contains a tree of nested elements.

## The Engine

The `Engine` class is used to generate documents. It has a `tree` attribute that is used to define the guts of the body, and another twenty or so attributes that *configure* the document.

Most of the engine's attributes have common defaults, so you can usually configure it to generate a complex HTML5 document in a four or five lines of code, with only the guts of the body left to define. The engine also ensures that all of the directive elements are rendered in the correct order (as recommended by the HTML5 Boilerplate Project).

## The Elements

We want the elements to work like the engine (as simple containers that use HTML syntax to represent their current state when rendered).

## Element State

Looking at a normal HTML element, a DIV for example, it basically has a tagname, zero or more attributes and zero or more children. Representing that as a Python class is simple. Each class has a unique name that can be used to represent the tagname, so we just need to give the class two properties, `attributes` (a dictionary that maps attribute names to values) and `children` (a list of child elements and text nodes (which are just strings)).

Void elements (like IMG, BR and LINK) are like normal elements, but without children.

Special elements (comments and CDATA elements) do have children (normally just a text node), but do not have attributes or tagnames.

Foreign elements (SVG and MathML elements) have the same properties as normal elements (a tagname, attributes and children).

All four of the abstract element types in HTME (*special*, *void*, *normal* and *foreign*) are implemented as simple containers, needing no more than a name, a dict and a list to represent their state.

## Element Methods

For simple convenience, we extend all elements with `freeze` and `write` methods, which are explained elsewhere.

Elements have a set of methods for mutating the element's internal containers, which are all implemented as overloaded operators. Which operators an elements has depends on which type of element it is.

There a two sets of operators (internally implemented as a pair of mixins). One set defines the operators for elements with attributes (like void elements). The other set defines the operators for elements with children (like special elements). Those elements that have attributes and children (like normal elements and foreign elements) simply use both sets of operators.

## The Hierarchy

The abstract class that an element's concrete class is derived from determines whether the element has a tagname or attributes or children, which of the two sets of operators it supports (which may be both), and the grammar it uses when it is rendered as HTML.

Users do not really think about the abstract classes, as they only ever use the concrete classes (like `DIV` or `SECTION`) that all behave the way users expect from their knowledge of HTML. It is useful to quickly familiarize yourself with the abstract classes though, as it helps you understand how elements work.

### The `SpecialElement` Class

The `SpecialElement` class only exists to cover a couple of edge cases (comments and CDATA).

This class supports children (though these elements often only contain a single text node in practice).

These elements have unique `opener` and `closer` attributes that define their opening and closing tags, and a rendered by simply concatenating the `opener`, the `children` and the `closer` together.

Users only really need to know about the `Comment` and `CData` classes, which simply wrap their children in the appropriate opening and closing tags.

### The `VoidElement` Class

The `VoidElement` class is used to define `IMG`, `BR` et cetera (regular elements that cannot have children).

This class supports attributes (with the attribute operators).

The class uses this template for rendering: `<tagname attributes>`

### The `NormalElement` Class

The `NormalElement` class is used to define `DIV`, `SECTION` et cetera (regular elements that can have children).

This class supports attributes and children (with both sets of operators).

The class uses this template for rendering: `<tagname attributes>children</tagname>`

### The `ForeignElement` Class

The `ForeignElement` class is used to define all SVG and MathML elements, with two exceptions:

- SVG elements that share a tagname with HTML5 elements (A, TITLE, SCRIPT and STYLE).
- The DESC element.

The A, TITLE, SCRIPT, STYLE and DESC elements are all implemented as normal elements, which makes sense in practice.

This class supports tagnames and attributes (with both sets of operators).

The class uses the same template as normal elements when the element has children.

The class uses this template when it has no children: `<tagname attributes/>`

## The Concrete Element Classes

The *concrete* element classes (`DIV`, `ASIDE`, `RECT`, `CIRCLE` et cetera) are the classes you actually create instances of (abstract classes only exist to be inherited from).

All of the concrete element classes inherit from exactly one abstract class, and none of the concrete element classes implement anything beyond their tagname. Each of their bodies just contains a pass statement, so they inherit all of their functionality from their abstract class.

Now that you understand how the abstract classes work, you no longer need to think about them. In practice, you always use the concrete element classes, which are intuitive. You just naturally never want to append children to a BR or LINK tag, or assign attributes to a comment. Each element will do the things you naturally want it to do, and raise appropriate errors if you try something irrational.

You do not need to think about how elements are rendered either. You just mutate their containers, and the element uses the correct grammar automatically.