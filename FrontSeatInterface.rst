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



== command substate FSM ==

{{{#!GraphViz dot
 digraph fs_substate {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
     

    subgraph cluster_1
    {
     label = "command";
     receive_mail -> { checking_queue}
     checking_queue -> {sending receive_mail}
     sending -> waiting_on_ack
     waiting_on_ack -> dequeuing [label="got ack"]
     dequeuing -> receive_mail
     waiting_on_ack -> fs_demerits [label="timeout"]
     fs_demerits -> receive_mail
    }
   
    subgraph cluster_2
    {
     label = "error";
     fs_demerits -> fs [style = dotted color = red]
     receive_mail -> {fs helm} [style = dotted color = red]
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
