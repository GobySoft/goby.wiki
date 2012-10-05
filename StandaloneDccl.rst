discussion for the blueprint https://blueprints.launchpad.net/goby/+spec/dccl-breakout-api

=== Notes for making DCCL separate library from Goby and having Goby use it as a dependency ===

 1. --(split and rename projects to 3.0.)-- done: see https://launchpad.net/dccl
 1. logging. Requirements:
   1. Looks like or is a std::ostream
   1. Can pass in custom class for where output goes
   1. Supports "low cost" switch (no recompilation) between lots of debug and no debug output (minimal runtime overhead).
   1. Optional thread safety with minimal overhead
 1. Run hooks stuff
 1. singleton / normal class for DCCLCodec
 1. wiki (still part of Goby wiki?)
 1. webpage (gobysoft.org/dccl?)
 1. documentation (doxygen and/or other?)

=== Ugly API Draft 0 ===

{{{#!highlight cpp

namespace dccl {
 // Interface TBD - derived from FlexOstream
 class Logger : public std::ostream {
 public:
     Logger();
     ~Logger();
 };

 // TypeRegistry wraps/replaces the functionality of DynamicProtobufManager and
 // FieldCodecManager and the like. Perhaps they still exist, but this is the
 // public API.
 class TypeRegistry {
 public:
     TypeRegistry(Logger& logger);
     ~TypeRegistry();

     // Pass dccl_load() a pointer to this type registry, not a codec.
     void load_shared_library_codecs(void* dl_handle);

     template<typename FieldCodecType>
     void register_field_codec(const std::string& name);

     template<typename ProtobufMessage> void register_message();
     void register_message(const google::protobuf::Descriptor& desc);

     template<typename ProtobufMessage> void info(std::ostream& os) const;
     void info(const google::protobuf::Descriptor& desc, std::ostream& os) const;
     void info_all(std::ostream& os) const;
 };

 class MessageCodec {
 public:
     MessageCodec(TypeRegistry&);
     ~MessageCodec();

     // ID Codec is any field codec in the type registry with type uint32.
     configure(Logger& logger, const TypeRegistry& reg,
               const std::string& idCodec);

     // If crypto string is empty, don't use encryption.
     // There are some limitations to DCCL Crypto and support may change
     // in the future? This is a reasonable place to start.
     void set_crypto_passphrase(const std::string& passphrase);

     // Return the message size in bytes
     unsigned size(const google::protobuf::Message& msg);

     void encode(std::string* bytes, const google::protobuf::Message& msg);
     void decode(const std::string& bytes, google::protobuf::Message* msg);

     template <typename ProtobufMessage> unsigned id() const;
     unsigned id(const google::protobuf::Descriptor* desc) const;
     unsigned id(const std::string& encoded_bytes);
 };
}
}}}

TES (10/1/12)

 * MessageCodec looks good, in general. I'm not sold on discarding the DCCLConfig protobuf message, but would consider having a simpler overload for configure (like you have above) without it. 
 * As a point of style, I prefer to use pointers instead of non-const reference. This makes it clear from reading the calling code that your object is going to be modified. See encode / decode methods above.
 * TypeRegistry needs a way to load a *.proto file directly. I think DynamicProtobufManager and FieldCodecManager are still separate concepts. Perhaps rather than having TypeRegistry at all, we put the reduced (simplified) loading of messages & codecs in MessageCodec?
 * if we're getting rid of "decode_repeated", decode needs a way to be called recursively, either by returning the remaining part of the unused byte string or taking a string pointer and removing the used bytes. That is,
 {{{#!highlight cpp
std::string decode(const std::string& bytes, google::protobuf::Message* msg); // returns remainder
// or
void decode(std::string* bytes, google::protobuf::Message* msg); // "eats" the part of `bytes` used to decode
 }}}
