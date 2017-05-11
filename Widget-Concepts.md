# Reactivity

The main purpose of a widget is to express it properties and potentially children as virutal DOM.  In most use cases, the widget other doesn't have to worry about instantiation, where it virtual DOM is actually being displayed and if there are changes which might effect how it renders itself.  These sorts of concerns are handled by the widgeting system.

# Virtual DOM

The concept of the virtual DOM is one where a developer doesn't directly interact with the DOM, but an abstraction layer converts representations of the DOM into actual DOM elements.  This concept provides several benefits:

* Provides an easier to learn and consistent API for interacting with the DOM.
* Allows changes to the DOM to be batched up and reduced to only the necessary changes, providing a better end user experience.

The way the virtual DOM manages the DOM is by introducing the concept of a _projector_.  You can think of this as an overhead projector that is put on a wall with the virtual DOM engine going along and tracing out the DOM on the wall that is being projected.  Every time the projector renders, the engine looks for differences from the last render and then applies those to the DOM.

In order to be efficient, the virtual DOM has some intentional constraints.  First, it only pays attention to changes from its previous render.  That means if someone were to manipulate the DOM directly, the virtual DOM wouldn't see any of those changes.

Another constraint is that if you have two nodes that are peers of each other and you make changes to them, if they happen to be the same tag, and cannot be uniquely identified, the virtual DOM may not be able to differentiate between them.  For example, if you had `<div>foo</div><div>bar</div>` and the next render you express just `<div>qat</div>` were you trying to remove both nodes and replace it with a new node?  Were you deleting the second node and changing the text on the first node?  Or maybe it was the opposite and you were deleting the first node and changing the text on the second one?  In many cases, it doesn't matter, but if it does there are ways to deal with this described below.

The last constraint listeners/event handlers cannot be added or changed between renders.  This would mean that on every render, the virtual DOM engine would have to remove and re-add the listener, because it would be a different reference to the listener.  Usually this is unintentional by the developer, caused by generating the listener _within_ the virtual DOM node, instead of passing in a reference that is created _outside_ of the node.

While the Dojo 2 widgeting system uses a virtual DOM engine named [Maquette](http://maquettejs.org/) the system abstracts the developer from the implementation details.  There were two main reasons why this was felt to be a good idea:

* It isolated the widgeting system from the virtual DOM implementation, meaning if required in the future, the engine could be changed without impacting the widgeting system.
* Give the end developer an abstraction that closer aligned to the way the widgeting system worked.

## Virtual DOM Creation Functions

There are two core virtual DOM creation functions, `v()` and `w()`.

`v()` is the function to express _normal_ HTML elements in the DOM.  It returns an object called an `HNode` (HTML node).  There are up to three arguments that can be passed to `v()`:

* `selector` - This is similar to a CSS selector, a string which describes the HTML node.  Typically, the element's tag name is specified (e.g. `div` would generate a `<div></div>` node and `span` would generate a `<span></span>`).  Also the `.` and `#` are recognised.  `.` is like CSS, and sets a class on the node (e.g. `div.foo.bar` would generate a `<div class="foo bar"></div>`).  `#` is also like CSS, and sets the ID of the node (e.g. `div#foo` would generate a `<div id="foo"></div>`).  Using `.` and `#` have some disadvantages, as changes to this string are not applied to the node after it is created.  Therefore it is recommended that setting these in properties are better.
* `properties` - This is an object which specifies properties for the node.  Most of these properties are _passed through_ to the DOM node, though there are a few that have special meaning:
  * `key` - Because the virtual DOM is fluid and by design the engine cannot tell the difference between a sibling that has the same virtual DOM selector, it cannot always determine which node is being changed.  The `key` property allows _labelling_ of peers.  It can also be used in other situations, like testing, to try to identify parts of the virtual DOM.
  * `afterCreate` - A method which is called after when the real DOM node is created.  Relying on the actual DOM nodes is _dangerous_ and can cause unexpected behaviours.  It is strongly recommended that developers do not use this.  There are other tools available from `@dojo/widget-core` which should provide a way for a developer to abstract themselves from knowing directly about the DOM.
  * `afterUpdate` - A method which is called after there has been a change to the DOM node.  Like `afterCreate` above, it is strongly recommended that developers not use this.
* `children` - This is an array of other virtual DOM, which can addition `v()` children, `w()` children, test for the node as a `string` or an _empty_ placeholder of `null`.

`w()` is very similar to `v()` except instead of describing a HTML element, it describes a widget.  It returns what is called a `WNode` (a widget node).  It also takes up to three arguments:

* `widgetClass` - This is either a widget constructor/class, `string`, or a `symbol`.  When using a `string` or `symbol`, the constructor/class is looked up in the widget registry that the enclosing widget/projector is aware of.
* `properties` - These are properties that will be set on the widget once instantiated.  It is up to the implementation of the widget to interpret these properties in order to effect its render or behaviour.
* `children` - These are children that will be set on the widget once instantiated.  How the children are represented in the render or up to the implementation of the widget, though typically, there will be part of the rendered virtual DOM that will contain these as an array of children.

`w()` does not directly instantiate/create the widget.  A widget is lazily instantiated, when a projector needs to _project_ it onto the DOM.

# Lifecycle

Because widgets are reactive and instantiated lazily, there is no over arching lifecycle.  The basic concept boils down to properties and children in, render out.  There are some subtleties and flexibility to allow advanced use cases.

## Setting Properties

![Widget Lifecycle Diagram](https://g.gravizo.com/source/svg/graph_002?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdojo%2Fwidget-core%2FWidget-Concepts.md)
<details> 
<summary></summary>
graph_002
  digraph G {
    ".__setProperties__()" [shape=box, style=filled];
    "@diffProperties" [shape=box, style=dotted];
    "@onPropertiesChanged" [shape=box, style=dotted];
    ".invalidate()" [shape=box];
    ".__setProperties__()" -> "@diffProperties";
    "@diffProperties" -> ".__setProperties__()";
    ".__setProperties__()" -> "@onPropertiesChanged";
    ".__setProperties__()" -> ".properties";
    ".__setProperties__()" -> ".invalidate()";
  }
graph_002
</details>

## Setting Children

## Invalidation and Rendering

![Widget Lifecycle Diagram](https://g.gravizo.com/source/svg/graph_001?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdojo%2Fwidget-core%2FWidget-Concepts.md)
<details> 
<summary></summary>
graph_001
  digraph G {
    aize ="4,4";
    ".invalidate()" [shape=box];
    "@beforeRender" [shape=box, style=dotted];
    ".__render__()" [shape=box, style=filled];
    ".render()" [shape=box];
    "@afterRender" [shape=box, style=dotted];
    ".invalidate()" -> ".__render__()";
    ".__render__()" -> "@beforeRender";
    "@beforeRender" -> ".__render__()";
    ".__render__()" -> ".render()";
    ".render()" -> ".__render__()";
    ".__render__()" -> "@afterRender";
    "@afterRender" -> ".__render__()"; 
  }
graph_001
</details>

## Destruction
