= MCCI: Server Operation =

The [[MCCIDesignNotes|MCCI]] server is the broker of all inter-client communication, including cases of inter-node communication. 


== Bootup ==

TBD: the order of these steps

1. The server configuration is loaded 
 a. Node Address
 a. Soft limit on clients' requests timeouts
 a. [[MCCIDistributionSchema|Distribution Schema]] to use
 a. [[MCCIDistributionPolicy|Distribution Policy]] to use
1. The [[MCCIDistributionSchema|Distribution Schema]] is loaded
 a. the SHA-1 of the distribution schema is calculated
1. The [[MCCIDistributionPolicy|Distribution Policy]] is loaded



== Server-published Variables ==

The server publishes several variables that describe its own operation.  All of these might be expanded to a set of time-varied data (e.g. last minute, last 5 minutes, last 10 minutes, all time, etc)

1. The list of clients connected
1. The list of local variables published
1. Map of clients to the variables they publish
1. Map of clients to the variables they request
1. Map of variables to the clients that have published them
1. Map of variables to the clients that have requested them
