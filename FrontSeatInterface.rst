== MIT FSM ==

{{{#!GraphViz dot
 digraph frontseat_fsm2 {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
    
     start -> payload_standby
   subgraph cluster_0
   {
     label = "Payload Inactive";
     node [style=filled];

     payload_standby
   }

   subgraph cluster_1
   {
     label = "Payload Active";
    node [style=filled];
    payload_standby -> payload_init [ label="Helm posts Drive & Allstop = Clear /\nActivate"];
    payload_init -> ready [ label="BFMSC with behavior name /\nFrontseat is ready"];

    subgraph cluster_1_1
    { 
      label = "Normal BS Control";
      ready -> waiting [ label="Send $BP... /\nWait"];
      waiting -> ready  [ label="Receive $BF... /\nReady"];
      ready -> ready [ label="Receive FS data /\nReady"];
      ready -> ready [ label="Receive Helm data /\nReady"];

    }

    subgraph cluster_1_2
    { 
      label = "Surface FS Control";
    ready -> surface [label="Surface timer expires /\nSurface"]
    surface ->ready [label="Send BFMBE with GPS /\nResume"]

    }
   }
   ready -> payload_standby  [label="Helm: Park or Allstop=Not Clear /\n Deactivate"];

}
}}}

== BF FSM ==

{{{#!GraphViz dot
 digraph bf_fsm {
   start -> payload_init  [ label="Operator powers payload"];
   payload_init -> payload_ready [ label="Connected, CTD, ...?" ];
}
}}}
