== GenericMate FSM ==

{{{#!GraphViz dot
 digraph interface {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
     

    subgraph cluster_1
    {
     label = "running";
     listen -> command
     command -> listen
    }
    subgraph cluster_2
    {
     label = "idle"; 
     standby
     start -> standby
     standby -> listen

    subgraph cluster_2_1
    {
     label = "error";
     {listen command} -> helm [style = dotted color = red]
     {listen command} -> fs [style = dotted color = red]
    }

    standby -> helm [style = dotted color = red]
    standby -> fs [style = dotted color = red]
    helm -> standby [style = dotted color = green]
    fs -> standby [style = dotted color = green]

    }
}
}}}


== Frontseat FSM ==

{{{#!GraphViz dot
 digraph fs {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
     
    start -> idle
    {accepting_commands} -> {frontseat_mission idle}
    {frontseat_mission} -> {accepting_commands idle}
    {idle} -> {accepting_commands frontseat_mission}

}
}}}


== Helm FSM ==

{{{#!GraphViz dot
 digraph helm {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
 start -> park
 subgraph cluster_1
 {
    label="running"
    park->drive
    drive->park
 }
   }
}}}
