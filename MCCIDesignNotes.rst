= MCCI: Mission-Centric Communications Infrastructure =
 (working title)

A communications system for cooperative mobile autonomous agents (specifically, AUVs), whose communication is subject to uncontrollable loss, latency, and complete disconnection.  Beyond enabling reliable communication over unreliable links, this system enables autonomous balancing of communication needs with mission completion.

== Motivation ==
Assume AUVs '''A''', '''B''', '''C''', '''D''', '''E''', and '''F''' with the following data links, red for underwater acoustic and blue for abovewater radio ethernet:
 

{{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    F [dir=both color=black]
    A -- B [dir=both color=red]
    B -- D [dir=both color=blue]
    B -- C [dir=both color=red]
    C -- D [dir=both color=red]
    D -- E [dir=both color=red]
  }
}}}

We seek to enable the following use cases for communication in unified manner:
 1. '''Simple one-off requests''': '''D''' requests information from '''E''', which is delivered via the acoustic link
 1. '''Multihop one-off requests''': '''C''' requests information from '''E''', which is delivered via the acoustic link
 1. '''Best-path''': '''B''' requests information from '''D''', which is delivered via the radio link
 1. '''Heterogeneous networking''': '''B''' requests information from '''E''', which is delivered via a combination of acoustic and radio links
 1. '''Distributed caching''': '''A''' requests the same information from '''E''', but '''B''' delivers a cached copy of it without forwarding the request
 1. '''[[http://en.wikipedia.org/wiki/Dead_drop|Dead drops]]''': '''B''' delivers information to '''D''' and disconnects.  Later, '''F''' connects to '''D''' in order to retrieve the information that originated from '''B''' {{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    F -- D [dir=both color=blue]
    F -- C [dir=both color=red]
    C -- D [dir=both color=red]
    D -- E [dir=both color=red]
  }
}}}
 1. '''Communicative behavior''': '''A''' needs a high volume of data from '''E''', so both vehicles decide to surface and establish a radio link between themselves {{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    A -- E [dir=both color=blue]
  }
}}}
We require these cases to remain operable in situations where packet losses are at least 50%, and where single-hop delay is at least 5 seconds.  


== Constraints and Relevance ==

MCCI is meant to be a pragmatic extension of (and in some areas, a replacement for) existing AUV software systems that are industry-accepted as correct approaches to the problem of AUV autonomy.  There are several paradigms that MCCI must integrate with if it is to be useful.
 
=== Middleware: MOOS, ROS, LCM, and (in general) Publish/Subscribe Architecture ===
 
The star-topology concept of MOOS is at the core of the MCCI design.  A vehicle's autonomy suite might be split into several (if not dozens) of individual software processes, and these process may be spread out over several individual computers (possibly running different OSes).  However, these processes and machines are integrated by connecting to a single communications server, over a LAN if necessary.  The communications server provides a blackboard-style architecture, where a set of named variables are constantly updated via messages sent from the individual clients.  Clients are able to request to be notified of any updates to these variables, along with the new values.

The server exerts no control over which clients might update a given variable, however it does offer the guarantee that the data type for each variable will remain constant (i.e., a string variable will always be a string).




== Design Goals ==

=== Interoperability ===

To avoid all conflicts between programming languages and OSes, MCCI is defined as a wire protocol.  The server will enforce "good behavior" on the part of its clients (in terms of proper handshaking and request/response), but there will be no code dependencies between the server and any of the clients.


=== Marshalling ===

MCCI will support structured data types, specifically employing Google Protocol Buffers for serialization and deserialization of published data.
