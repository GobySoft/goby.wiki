= MCCI Wire Protocol =
Part of [[MCCIDesignNotes|MCCI]].

== Motivation ==
Specifying the MCCI system as a wire protocol removes platform-specific and language-specific dependencies from the codebase.  The goal of this system is to be interoperable with as wide of a platform base as possible.

The communications strategy should also be simple and efficient in terms of processing, favoring O(1) packing and unpacking of the basic data structures.  ''(IK: I'm not sure whether the ability to pack everything as a set of fixed-length fields followed by one variable-length field for accessing via a struct is better than just putting it in a protobuf and relying on the speed of their implementation).''


== Normal Operation ==

After the system is configured, launched, and running, there are several desired modes to be supported.  The currency of this system is named data ('''data packets'''), originating on a specific server node and having a specific variable name (a.k.a. "queue name", as it is called in PubSub).  The server assigns revision numbers to each named piece of data, starting from 1 and guaranteed to be increasing contiguously.  

A '''data packet''' is organized as follows:

|| Node Address || unsigned integer ||
|| Variable ID || unsigned integer ||
|| Revision || unsigned integer ||
|| Payload || byte array ||


=== Publishing Data ===

==== New Data ====

Data produced by a client is sent to the server as a '''production packet'''.

|| Variable ID || unsigned integer ||
|| Response ID || unsigned integer ||
|| Payload || byte array ||

 * The '''Variable ID''' represents the name of the data (a string) according to its entry in the [[MCCIDistributionSchema|Distribution Schema]].
 * The '''Response ID''' will be used by the server in response to this request.  See '''acceptance packet'''.  
 * The '''Payload''' is the value of the data.

* The '''Node Address''' is similar to an IP address.  It uniquely identifies the MCCI server -- each MCCI server in the system of autonomous vehicles must have a distinct address.  The value of 0 is a special case, indicating the "localhost" MCCI server.
