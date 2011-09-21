{{{#!wiki note
'''Note'''

This page refers to Goby v2 and Goby v3, which are still in development. To learn about the (released) Goby v1, please visit http://gobysoft.com/doc/1.0
}}}

=== What is Goby? ===

 * '''Goby-Acomms''' (in v2) provides a field-tested networking system for acoustic modems, such as the WHOI Micro-Modem. Acoustic modems are widely used in subsea environments where light based (radio, microwave, etc.) systems fail. The interface between Goby-Core and Goby-Acomms relies on simple extensions to Google Protocol Buffers and the "in-water" marshalling scheme is the Dynamic Compact Control Language (DCCL), which provides (internally) high levels of compression for basic types (int, unsigned int, double, string, etc.) as well as the option to define custom codecs for any given Google Protocol Buffers message type (e.g. one could write a "lossy" codec that sends the shape parameter for a CTD cast instead of the full set of samples).

 * '''Goby-Core''' (in v3) is a collection of ideas and code to provide general purpose interprocess and interplatform communication based on messaging schemes drawn both from the existing marine robotics and global open source communities. The focus is on a high degree of runtime reliability and collaboration between development communities.

  * For introductory users, it provides an "template" application in C++ that allows object-based messaging (based on Google Protocol Buffers) between processes and platforms without any concern for serialization, routing, sockets, and so on.

  * For advanced users, it provides a transport layer built on ZeroMQ (which supports 20+ languages including C, C++, Java, .NET, Python, and major platforms) for communicating over reliable multicast (PGM) using one or more existing (e.g. MOOS, LCM, Protobuf, CCL, DCCL, ...) messaging schemes. Goby does not mandate a programming language, a messaging scheme, or a development system and thus intends to tie together groups with different goals, styles, and rules. Furthermore, Gateways can be written to interface the ZeroMQ based Goby transport with the native transport systems used by other architectures (e.g. MOOSDB, LCM multicast).
