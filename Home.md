# MACChord Wiki
Evan Wilde


## Description
Mac Chord is a library for enabling communication between nodes where the IP is not known. By using a unique identifier for each node in the Chord ring, we can use the distributed hash table as a way of looking up the IP-port number pair for communication. Furthermore, it is possible to use this as a way of performing NAT hole-punching by using the heartbeat.

This will be a two-phase implementation. The first phase will be the implementation of the underlying Chord library. The second phase will be implementing a small application to demonstrate the utility of the library.

## Modules

### Hash Table
The Chord Distributed Hash table uses hash tables to allow fast access to the data. We provide a simple interface with all forms of hash tables, whether local or distributed, allowing insertions, queries, and removals from the hash table.

### Heartbeat
The heartbeat lies at the core of the algorithm, periodically resynchronizing a node with the Chord ring. The heartbeat helps to determine when a node has failed.