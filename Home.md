# MACChord Wiki
Evan Wilde


## Description
Mac Chord is a library for enabling communication between nodes where the IP is not known. By using a unique identifier for each node in the Chord ring, we can use the distributed hash table as a way of looking up the IP-port number pair for communication. Furthermore, it is possible to use this as a way of performing NAT hole-punching by using the heartbeat.

This will be a two-phase implementation. The first phase will be the implementation of the underlying Chord library. The second phase will be implementing a small application to demonstrate the utility of the library.

### The problem

Machines behind a dynamic IP address are difficult to locate through IP address. It is like a telephone number, but it keeps changing. It would be impossible to make phone-calls if the phone number wasn't static.
The issue is the same with the most online services. The IP address must be resolvable. Some services, like ssh (autossh), allow connection to machines with a dynamic IP, but the user must have direct access to the machine to initialize this service on a single-user basis. This does not scale well and is not secure for large-scale web services. In this system, a host could connect to a Chord ring. A client could then connect to the same Chord ring and make a request to that host. The Chord ring would then resolve the IP/port number pair of that host. This can be used on a larger-scale system too. A large chord ring could be established to cover regions. For example, users on the west coast could connect to one ring, and users on the east coast could connect to another. For services that have multiple servers in many locations, this would provide locality, improving the transfer times of a server by returning the IP/port number of the server on the local ring.

### Current Status

We have simulated a large Chord ring to determine the behaviour of the system as nodes are added. We simulated it using 1000 nodes on the localhost and found desireable results. If there is time, I would like to try pushing it onto the GENI infrastructure to test how well it scales and behaves over a real network. I've further improved the robustness and reliability during testing due to some bugs that presented themselves with many nodes. For instance, since this is a blocking call, at some point there should be a timeout allowing the user thread to regain control. This was not implemented before, so if the ring was in the process of repairing itself and a request got lost, the user thread would never regain control since no response was ever generated. We remedy this by repeating the request every other heart beat for some number of times, until it timesout, at which point it returns with a bad request response.