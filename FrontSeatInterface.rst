{{{#!GraphViz dot

digraph G {

    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];

    subgraph cluster_0 {
        node [style=filled];
        "Item 1" "Item 2";
        label = "Container A";
        color=blue;
    }

    subgraph cluster_1 {
        node [style=filled];
        "Item 3" "Item 4";
        label = "Container B";
        color=blue;
    }

    subgraph cluster_2 {
        node [style=filled];
        "Item 5" "Item 6";
        label = "Container C";
        color=blue;
    }

    // Edges between nodes render fine
    "Item 1" -> "Item 2";
    "Item 2" -> "Item 3";

    // Edges that directly connect one cluster to another
    "Item 1" -> "Item 3" [ltail=cluster_0 lhead=cluster_1];
    "Item 1" -> "Item 5" [ltail=cluster_0 lhead=cluster_2];
}
}}}

== MIT FSM ==

{{{#!GraphViz dot
 digraph frontseat_fsm2 {

    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];

   subgraph cluster_0
   {
     node [style=filled];
     start -> payload_standby
   }

   subgraph cluster_1
   {
    node [style=filled];
    payload_standby -> payload_ready  [ label="Helm in Drive & Clear"];
    payload_ready -> payload_init [ label="Send .. ?"];
    payload_init -> frontseat_ready [ label="BFMSC with behavior name"];
   }
   frontseat_ready -> payload_standby  [ltail=cluster_1 label="Helm in Park or Allstop"];

}
}}}

== BF FSM ==

{{{#!GraphViz dot
 digraph bf_fsm {
   start -> payload_init  [ label="Operator powers payload"];
   payload_init -> payload_ready [ label="Connected, CTD, ...?" ];
}
}}}
