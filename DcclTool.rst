discussion for the blueprint https://blueprints.launchpad.net/dccl/+spec/dccl-tool

 * -a [--analyze]: Load message (or file of messages), and display static information (bounds, etc.)
 * -e [--encode]: Encode message from protobuf text format version passed to STDIN to STDOUT.
 * -d [--decode]: Decode message to STDOUT from encoded format passed to STDIN
 * -l [--dlopen]: Open library containing protobuf messages 
 * -I [--proto_path]: Include directory containing protobuf messages
 * -m [--message]: Protobuf message(s) to load.
 * -f [--proto_file]: Proto file to open
 * --format: Format to encode/decode (bin|hex|base64)

Analyze (show breakdown of field sizes, etc., similar to existing analyze_dccl tool):
{{{
dccl -a [-I /some/proto/path] -f file.proto
dccl -a -l libsomething.so -m ProtoMessageName
}}}

Encode:
(binary [default], hex ascii, base64 ascii)
{{{
echo "x: 23 y: 60 z: 57" | dccl -e -l libsomething.so -m ProtoMessageName --format=[bin|hex|base64]
echo "x: 23 y: 60 z: 57" | dccl -e [-I /some/proto/path] -f file.proto -m ProtoMessageName --format=[bin|hex|base64]
}}}

Decode:
{{{
echo "23059A523EFF034" | dccl -d -l libsomething.so -m ProtoMessageName --format=hex
echo "lkaj0vzlk09qa35" | dccl -d [-I /some/proto/path] file.proto -m ProtoMessageName --format=base64
echo "x: 23 y: 60 z: 57" | dccl -e -l libsomething.so -m ProtoMessageName | dccl -d -l libsomething.so -m ProtoMessageName
}}}
