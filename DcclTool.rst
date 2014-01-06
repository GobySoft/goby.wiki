discussion for the blueprint https://blueprints.launchpad.net/dccl/+spec/dccl-tool

Analyze:

{{{
dccl -a [-I /some/proto/path] file.proto
dccl -a -l libsomething.so -m ProtoMessageName
}}}

Encode:
(binary [default], hex ascii, base64 ascii)
{{{
dccl -e -l libsomething.so -m ProtoMessageName "x: 23 y: 60 z: 57" --format=[bin|hex|base64]
dccl -e [-I /some/proto/path] file.proto -m ProtoMessageName "x: 23 y: 60 z: 57" --format=[bin|hex|base64]
}}}

Decode:
{{{
dccl -d -l libsomething.so -m ProtoMessageName --format=[bin|hex|base64]
dccl -d [-I /some/proto/path] file.proto -m ProtoMessageName --format=[bin|hex|base64]
}}}
