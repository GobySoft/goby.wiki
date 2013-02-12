= MCCI: Protocol Test Cases =

These test cases describe (and verify) the basic [[MCCIWireProtocol|wire protocol]] of [[MCCIDesignNotes|MCCI]].

The cases will consider the following topology:

{{{#!GraphViz dot
 graph G11 {
    rankdir=LR
    Client1 -- Server1 -- Client2 [dir=both color=red ]
  }
}}}

These components will be abbreviated '''C1''', '''S1''', and '''C2'''.
