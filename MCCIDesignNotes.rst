= MCCI: Mission-Centric Communications Infrastructure =
 (working title)

A communications system for cooperative mobile autonomous agents (specifically, AUVs), whose communication is subject to uncontrollable loss, latency, and complete disconnection.  Beyond enabling reliable communication over unreliable links, this system enables autonomous balancing of communication needs with mission completion.

== Motivation ==
Assume AUVs '''A''', '''B''', '''C''', '''D''', '''E''' with the following data links (TODO: create graphviz object):
 * A-B Acoustic
 * B-C Acoustic
 * C-D Acoustic
 * D-E Acoustic
 * B-D Radio Ethernet

We seek to enable the following use cases for AUVs in unified manner:
 1. '''D''' requests information from '''E''', which is delivered via the acoustic link
 2. '''B''' requests information from '''D''', which is delivered via the radio link
 3. '''B''' requests information from '''E''', which is delivered via a combination of acoustic and radio links
 4. '''A''' requests the same information from '''E''', but '''B''' delivers a cached copy of it without forwarding the request
 5. '''B''' delivers information to '''D''' and disconnects.  Later, '''F''' connects to '''D''' and retrieves the cached information from '''B'''
 6. '''A''' needs a high volume of data from '''E''', so both vehicles decide to surface and establish a radio link between themselves

We require these cases to remain operable in situations where packet losses are at least 50%, and where single-hop delay is at least 5 seconds.  


== Desired Features ==
