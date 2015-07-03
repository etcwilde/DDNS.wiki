# MACChord Wiki
Evan Wilde


## Description
Mac Chord is a library for enabling communication between nodes where the IP is not known. By using a unique identifier for each node in the Chord ring, we can use the distributed hash table as a way of looking up the IP-port number pair for communication. Furthermore, it is possible to use this as a way of performing NAT hole-punching by using the heartbeat.

This will be a two-phase implementation. The first phase will be the implementation of the underlying Chord library. The second phase will be implementing a small application to demonstrate the utility of the library.

### The problem
Machines behind a dynamic IP address are difficult to locate through IP address. It is like a telephone number, but it keeps changing. It would be impossible to make phone-calls if the phone number wasn't static.
The issue is the same with the most online services. The IP address must be resolvable. Some services, like ssh (autossh), allow connection to machines with a dynamic IP, but the user must have direct access to the machine to initialize this service on a single-user basis. This does not scale well and is not secure for large-scale web services. In this system, a host could connect to a Chord ring. A client could then connect to the same Chord ring and make a request to that host. The Chord ring would then resolve the IP/port number pair of that host. This can be used on a larger-scale system too. A large chord ring could be established to cover regions. For example, users on the west coast could connect to one ring, and users on the east coast could connect to another. For services that have multiple servers in many locations, this would provide locality, improving the transfer times of a server by returning the IP/port number of the server on the local ring.

### Current Progress
We current have implemented node joining and querying a node to ensure that it is still alive. A node can find where it should sit in the chord ring, and is able to determine when its successor dies. What it does when the successor dies is still in the works. Currently, we store a previous successor, so when our successor dies we try to connect back to that. This method has issues and will be replaced later. We are planning on using the heartbeat to tell a node what a suspected predecessor is. If the predecessor is not set, a heartbeat will immediately set it. If the node receives a heartbeat from a node that is between it and its predecessor, it will replace the predecessor. Otherwise, it will send back the IP and port number of its predecessor, which will allow the node to eventually (in linear time) find who is its correct successor and predecessor. We may also be able to use the finger table once that is implemented.

As the project grows, the implementation is straying further away from the idea of Chord as a normal hash table and more toward a distributed DNS using concepts from Chord as the underlying mechanism for locating a computer. This is simplifying the implementation though, as I don't have to worry about keeping it as general.

## Modules

### Hash Table
The Chord Distributed Hash table uses hash tables to allow fast access to the data. We provide a simple interface with all forms of hash tables, whether local or distributed, allowing insertions, queries, and removals from the hash table.

### Heartbeat
The heartbeat lies at the core of the algorithm, periodically resynchronizing a node with the Chord ring. The heartbeat helps to determine when a node has failed.
