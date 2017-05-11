![Widget Lifecycle Diagram](https://g.gravizo.com/source/svg/graph_001?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdojo%2Fwidget-core%2FWidget-Concepts.md)
<details> 
<summary></summary>
graph_001
  digraph G {
    aize ="4,4";
    ".invalidate()" [shape=box];
    "@beforeRender" [shape=box, style=dotted];
    ".render()" [shape=box];
    "@afterRender" [shape=box, style=dotted];
    ".invalidate()" -> "@beforeRender";
    "@beforeRender" -> ".render()";
    ".render()" -> "@afterRender";
  }
graph_001
</details>
