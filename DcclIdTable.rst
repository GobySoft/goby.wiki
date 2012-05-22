1 byte IDs (0-127) are reserved in blocks of 4 (currently skipping one block for future allocation)
2 byte IDS (128-32767) are reserved in blocks of 256 (matches first assigned 1 byte value << 8)

|| ID || Owner || Message Name ||
|| 0  || Goby || Not-a-valid-ID ||
|| 1-4 || Goby || Reserved ||
|| 5 || Goby || goby.acomms.protobuf.MACUpdate ||
|| 6 || Goby || goby.acomms.protobuf.!NetworkAck ||
|| 7-15 || Goby || Reserved ||
|| 16-19 || Unassigned || ||
|| 20 || MIT LAMSS || !LamssStatus ||
|| 21 || MIT LAMSS || !MinimalStatus ||
|| 22 || MIT LAMSS || ||
|| 23 || MIT LAMSS || ||
|| 24-27 || Unassigned || ||
|| 28-31 || Bluefin Robotics || ||
|| 32-35 || Unassigned || ||
|| 36-39 || Unassigned || ||
|| 40-43 || Unassigned || ||
|| 44-47 || Unassigned || ||
|| 48-51 || Unassigned || ||
|| 52-55 || Unassigned || ||
|| 56-59 || Unassigned || ||
|| 60-63 || Unassigned || ||
|| 64-123 || Unassigned || ||
|| 124-127 || Private / Testing || ||
|| 128-5119 || Unassigned || ||
|| 5120-5375 (0x14XX) || MIT LAMSS || ||
|| 5120 || MIT LAMSS ||  MSTiffPiece  ||
|| 5121 || MIT LAMSS ||  MSTiffImageRequest ||

---- /!\ '''Edit conflict - other version:''' ----
|| 5120 || MIT LAMSS ||  MSTiffPiece  ||
|| 5121 || MIT LAMSS ||  MSTiffImageRequest ||

---- /!\ '''Edit conflict - your version:''' ----

---- /!\ '''End of edit conflict''' ----
|| 5376-7167 || Unassigned || ||
|| 7168-7423 (0x1CXX) || Bluefin Robotics || ||
|| 7424-16383 || Unassigned || ||
|| 16384-32767 || Private / Testing || ||
