= MCCI: Mission-Centric Communications Infrastructure =
 (working title)

A communications system for cooperative mobile autonomous agents (specifically, AUVs), whose communication is subject to uncontrollable loss, latency, and complete disconnection.  Beyond enabling reliable communication over unreliable links, this system enables autonomous balancing of communication needs with mission completion.

== Motivation ==
{{{#!GraphViz dot
digraph SomeGraph {
  $STD_GRAPH_HEADER
  A -> { B C }
  B -> C
}
}}}


{{{#!GraphViz neato
 graph MOOS6 {
    MOOSDB -- { pHelmIvp iBellhop pAcommsHandler pEnvtGrad iHuxley } [dir=both color=red]
    iBellhop -- { 1 2 3 } [dir=both color=blue]
graph [overlap=false]
  }
}}}

{{{#!GraphViz dot
 graph G11 {
    a -- b [dir=both color=red]
    a -- c [dir=both color=red]
  }
}}}

{{{#!GraphViz dot
digraph G
{
 a -> b -> c;
 b -> d;
 a [shape=polygon,sides=5,peripheries=3,color=purple,style=filled];
 c [shape=polygon,sides=4,skew=.4,label="hello world"]
 d [shape=invtriangle];
 e [shape=polygon,sides=4,distortion=.7];
 }
}}}
{{{#!GraphViz dot
 digraph E {
 main -> parse -> execute;
 main -> init;
 main -> cleanup;
 cleanup -> main;
 execute -> make_string;
 execute -> printf
 init -> make_string;
 main -> printf;
 execute -> compare;
 }
}}}

We seek to enable the following use cases for AUVs in unified manner:
 1. Vehicle A requests any known value from vehicle B
