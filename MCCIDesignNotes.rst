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
 1. '''[[http://en.wikipedia.org/wiki/Dead_drop|Dead drops]]''': '''B''' delivers information to '''D''' and disconnects.  Later, '''F''' connects to '''D''' and retrieves the cached information from '''B''' {{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    F -- D [dir=both color=blue]
    F -- C [dir=both color=red]
    C -- D [dir=both color=red]
    D -- E [dir=both color=red]
  }
}}}
 1. '''Communicative behavior''': '''A''' needs a high volume of data from '''E''', so both vehicles decide to surface and establish a radio link between themselves
{{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    A -- E [dir=both color=blue]
  }
}}}
We require these cases to remain operable in situations where packet losses are at least 50%, and where single-hop delay is at least 5 seconds.  


== Desired Features ==
