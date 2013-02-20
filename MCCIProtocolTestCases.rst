= MCCI: Protocol Test Cases =

These test cases describe (and verify) the basic [[MCCIWireProtocol|wire protocol]] of [[MCCIDesignNotes|MCCI]].

The cases will consider the following topology:

{{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    Client1 -- Server1 -- Client2 [dir=both color=red ]
  }
}}}

These components will be abbreviated '''C1''', '''S1''', and '''C2'''.  All cases assume a fresh launch of the server -- no order of test cases is implied.  The server is configured to be at a Node Address of 5.

At this stage, packets have fairly contrived names.  

<<TableOfContents()>>

== Connecting and Handshaking ==

TBD

== Publishing Data ==

Experimentally, we assume there is a special message that can be used to ask the server what the latest revision of a particular variable is.  This is different than requesting the latest of a given variable since the server only retains local data and we desire the freedom to ask about ANY variable known to the server, local or remote.

=== Un-acked ===

Response ID of zero is a special value indicating no response is desired.  

Client1 to Server1: 
|||| production packet ||
|| Variable ID || 37 ||
|| Response ID || 0 ||
|| Payload || "blah blah" ||

Server1:
( No response )

Client2 to Server1:
"get me the latest known revision number of variable 37 from local server (0)"
|||| revision query packet ||
|| Node Address || 0 ||
|| Variable ID || 37 ||

Server1 to Client2:
|||| revision answer packet ||
|| Node Address || 0 ||
|| Variable ID || 37 ||
|| Revision || 1 ||

=== Acked ===

Client1 to Server1: 
|||| production packet ||
|| Variable ID || 33 ||
|| Response ID || 47 ||
|| Payload || "boinggg" ||

Server1:
|||| acceptance packet ||
|| Response ID || 47 ||
|| Revision || 1 ||

Client2 to Server1:
"get me the latest known revision number of variable 33 from local server (0)"
|||| revision query packet ||
|| Node Address || 0 ||
|| Variable ID || 33 ||

Server1 to Client2:
|||| revision answer packet ||
|| Node Address || 0 ||
|| Variable ID || 33 ||
|| Revision || 1 ||


== Requesting Data ==

=== Data Available, Request exact ===

Client1 to Server1: 
|||| production packet ||
|| Variable ID || 37 ||
|| Response ID || 0 ||
|| Payload || "blah blah" ||

Client2 to Server1:
|||| request packet ||
|| Timeout || (60 seconds from now) ||
|| Node Address || 0 (localhost) ||
|| Variable ID || 37 ||
|| Revision || 1 ||
|| Quantity || 1 ||
|| Direction || - ||

Server1 to Client2:
|||| data packet ||
|| Node Address || 5 ||
|| Variable ID || 37 ||
|| Revision || 1 ||
|| Payload || "blah blah" ||

=== Data Available, Request Latest ===

Client1 to Server1: 
|||| production packet ||
|| Variable ID || 37 ||
|| Response ID || 0 ||
|| Payload || "blah blah" ||

Client2 to Server1:
|||| request packet ||
|| Timeout || (60 seconds from now) ||
|| Node Address || 0 (localhost) ||
|| Variable ID || 37 ||
|| Revision || 0 (latest)||
|| Quantity || 1 ||
|| Direction || - ||

Server1 to Client2:
|||| data packet ||
|| Node Address || 5 ||
|| Variable ID || 37 ||
|| Revision || 1 ||
|| Payload || "blah blah" ||

=== Data Unavailable, Request Exact ===

Note that the clients' ability to accept requests (forwarded from the server) should be implemented as publish/subscribe -- the clients subscribe to the types of requests that they can actually fulfill.  In other words, Server1's request packet that is sent to the clients is only conceptual.

Client2 to Server1:
|||| request packet ||
|| Timeout || (60 seconds from now) ||
|| Node Address || 0 (localhost) ||
|| Variable ID || 37 ||
|| Revision || 1||
|| Quantity || 1 ||
|| Direction || - ||

Server1 to Client1, Client2
|||| request packet ||
|| Timeout || (60 seconds from now) ||
|| Node Address || 0 (localhost) (''IK: should server remap this to 5?'')||
|| Variable ID || 37 ||
|| Revision || 1||
|| Quantity || 1 ||
|| Direction || - ||

Client1, Client2: no response.

Wait 10 seconds.

Client1 to Server1: 
|||| production packet ||
|| Variable ID || 37 ||
|| Response ID || 0 ||
|| Payload || "blah blah" ||

Server1 to Client2:
|||| data packet ||
|| Node Address || 5 ||
|| Variable ID || 37 ||
|| Revision || 1 ||
|| Payload || "blah blah" ||
