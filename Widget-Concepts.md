![Alt text](https://g.gravizo.com/source/svg/graph_001?https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2Fdojo%2Fwidget-core%2FWidget-Concepts.md)
<details> 
<summary></summary>
graph_001
  digraph G {
    aize ="4,4";
    main [shape=box];
    main -> parse [weight=8];
    parse -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf};
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
graph_001
</details>
