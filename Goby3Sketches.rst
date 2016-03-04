== Ideas ==

 * Use enumerations for "groups" instead of strings
 * Change wire protocol from /[uint32]MARSHALLING_SCHEME/[string]group/[string]protobuf-name to
[uint32]MARSHALLING_SCHEME[uint32]group-enum[uint32]protobuf-type-hash/dccl id?

 * Perhaps change inheritance hierarchy from
node_interface -> protobuf_node ... 
to
zeromq_service -> protobuf_service ...
and include the desired service in the end application

 * Implement database logging with DBO using protobuf plugin to generate the required methods.

 * Redo application / zeromq_application to remove loop() method and instead add ability to register synchronous events (similar to subscribe, but with time based event).
