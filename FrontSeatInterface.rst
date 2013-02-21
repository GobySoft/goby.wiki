== iFrontSeat / FrontSeatInterfaceBase Finite State Machine (FSM) ==

 * Main 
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
     command [style = bold color = blue]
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

 * command substate FSM 

 {{{#!GraphViz dot
 digraph fs_substate {
    graph [fontsize=10 fontname="Verdana" compound=true];
    node [shape=record fontsize=10 fontname="Verdana"];
    edge [fontsize=10 fontname="Verdana"];
     

    subgraph cluster_1
    {
     style = bold; color =blue;
     label = "command";
     {queue_message receive_moos_mail} -> { receive_moos_mail}
     receive_moos_mail -> { queue_message }
     checking_queue -> {sending checking_queue}
     sending -> waiting_on_ack
     waiting_on_ack -> dequeuing [label="got ack"]
     dequeuing -> checking_queue
     waiting_on_ack -> fs_demerits [label="timeout"]
     fs_demerits -> checking_queue
     {publish_data receive_nmea} -> { receive_nmea}
     receive_nmea -> { publish_data }
 
    }
   
    subgraph cluster_2
    {
     label = "error";
     fs_demerits -> fs [style = dotted color = red]
     receive_moos_mail -> {fs helm} [style = dotted color = red]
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
