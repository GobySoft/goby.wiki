Discussion on the blueprint dccl-protobuf-overhaul registered at https://blueprints.launchpad.net/goby/+spec/dccl-protobuf-overhaul

The goal of this is to rewrite DCCL to use Google Protocol Buffers as the object typing instead of custom XML defined objects used in DCCL v1 and prior.

=== New Message Structure ===

As opposed to a fixed header + configurable body for prior DCCL, the new DCCL2 will have a minimal fixed header (CCL ID: 8 bits, always 0x20 and DCCL ID: 9 bits, identifies the message type) + configurable header + configurable body. The user is now responsible for making the configurable a [[http://en.wikipedia.org/wiki/Cryptographic_nonce|nonce]] if using encryption (adding time somewhere is a good way to do this).


Layout of the DCCL message (as a byte string: each char in the string is a single byte == 8 bits)

{{{
string index
0 1 2 3 4 ............... n 
[header][body]

[header] is 
[fixed header = 0x20, DCCL ID][zero padding to nearest full byte][variable header read MSB to LSB from left to right]

[body] is 
[variable body ''reversed'' to read LSB to MSB][zero padding to nearest full byte][any junk here will be ignored (above actual MSB)]

}}}


=== Custom codecs passed at runtime ===
