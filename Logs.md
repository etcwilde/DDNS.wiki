# Logs

These logs help mark the progress of the Chord project, along with the contributor's name.

## May 9 2015 | Starting the implementation | Evan Wilde  

Implementation began in python 3.x. We add the chord node, which is a
collection of the successor node, the predecessor node, the finger table, and
the nodes unique id. We also add the chord key, which is used for looking up a
specific node (It is the key in the hash table). Chord uses the SHA1 algorithm,
though it may be interesting to look into implementing chord with other hashing
algorithms and see how they distribute the values.

## May 16 2015 | Reimplementing in C++ | Evan Wilde

I've switched to using C++ as the implementation language. I've gone ahead and
implemented a simple C++ SHA1 hash wrapper class for the OpenSSL functions.
I've reimplemented the chord key, but in C++. The keys are comparable based on
the last 32 bits. This lets us determine an ordering of keeping the keys in the
Chord ring. We can get the id used to generate the key and we can get the hash
key. Finally, the chord node has been reimplemented in C++.

## May 19 2015 | Chord Algorithm and Fingers | Evan Wilde

I've started implementing the larger overall manager of the chord system. This
joins nodes together to help build the Chord ring. I've also started
implementing the finger tables, which bring the number of lookups down from
O(n) to O(log n).

## May 20 2015 | Socket Interface | Evan Wilde

I've started implementing a basic socket interface for C++ which allows an easy
way of transferring a message across a socket. I also started making the logs
about what is happening in the project, and I wrote the logs for the things
that have happened in the past as well.

## May 21 2015 | UDP Socket Interface | Evan Wilde

Today I got a simple UDP socket interface working. I'll be adding a reliable
socket interface next since that is what I want. I may add a TCP interface if
it is simple, just for completeness of the wrapper. I've got a very simple
client-server setup right now.

## June 2 2015 | Top down approach | Evan Wilde

I've switched to using a top-down approach for the implementation. The
bottom-up approaches kept leading to something that would not work over a
network. The top-down approach appears to be giving more promising results.

We are using a heartbeat to call the synchronization method and alert the
neighbouring nodes that this node is still alive. We will store the heartbeat
information of the neighbouring nodes so that we can quickly determine when one
of them has died and hopefully more accurately determine when one is actually
dead vs when the network is slow or the system is under high load.

## June 6 2015 | Google Protocol buffers | Evan Wilde

I've added the use of google protocol buffers to chord to make it easier to pass data from one node to another without me having to implement extra error checking. These simplify and condense any data that needs to be passed from one node to another down into a serialized binary form.

## June 7 2015 | Base HashTable | Evan Wilde

I've added a hash table class to behave as the underlying requirements for the hash table. Chord will extend this hash table, but will also contain a hash table for actually storing the contents. The implementation of the hashtable class separates the key and value, allowing any value to be stored at any key. The basic hash table stores the value at a key derived from the value. For fast, supported lookups, we are using the standard `unordered_map` container to hold the elements.

## June 8 2015 | Started working on the request handler | Evan Wilde

I began implementing a simple multi-threaded request handler which will be able to handle and process the various request packets moving through the systems asynchronously. This will allow the system to service more packets if the Chord ring gets large. Most of the contents of the Chord class have been replaced and re-implemented.

## June 9 2015 | Request Handling and class design | Evan Wilde

In the main hashtable class, the distributed hash table and local hash table organization has been separated to better describe the requirements of each table. Basic message passing within chord was established.

## June 16 - 18 2015 | Node Joining | Evan Wilde

Over the course of the three days, the system was set up to establish the chord ring. At this point, the ring is able to establish itself and recognizes when there is a hash collision between nodes.

## June 19 2015 | Node Failure Stage 1 | Evan Wilde

The predecessor node can determine when its successor has failed and disconnect from it. Right now I'm simply storing each nodes previous connection and if it is possible for it to revert to that node, it will after death. If not, well, I don't handle that yet. Also, if there was never a successor node, it also doesn't really know what to do with that and leads to all kinds of issues. That will be fixed later though. It is possible now for me to use the heart beat pings to determine who is my successor. How I'm planning on going about this is by sending a ping out to a node. If it is my predecessor, cool I'll set some flag, if not I'll send back my current predecessor's ID, IP, and port, and the node that though it was my predecessor will be able to use that to try to connect with my predecessor. Then that will continue until the lost node finds its place in life. With that, I'll be able to get back to the algorithm as described in the paper.

## June 28, 29 2015 | Socket-level hostname resolution and logging platform | Evan Wilde

I have added hostname resolution to allow the usage of names like "localhost" rather than forcing users to provide an ip address. I've also added a simple logging interface, which allows messages to be written to a file when an event occurs. The date and time are recorded as well, providing information about the ordering of events.

## July 3 2015 | Added Logging and starting DNS Resolution

The logging module appends strings to a file. It prepends the time and date to each line, making it easier to figure out what is happening in the system.

This is also the date we started working on performing the actual get requests.

## July 14 | System Relaxation

We are relaxing the requirements of the system, making implementation much simpler. We are still using the general concept of Chord, mixed with a distributed circularly linked list. 

I've been having issues with the Google protocol buffers leaving out pieces of the data. I will be looking into using Capt'n Proto, Flatbuffers, or another protocol replacement.

## July 15 2015 | Changing Protocols... Or maybe not | Working Code

I've spend the day trying to migrate from Protocol Buffers to Capt'n Proto or Google FlatBuffers.
This hasn't been very successful.

I found a small bug in my socket wrapper which caused null termination to take effect when reading from the buffer into the string. It is handled correctly now, and the Google Protocol buffers appear to be working, so I've reverted a bunch of code.

I also managed to get everything kind of working under perfect conditions. If a node fails, the whole system dies, but when everything is working, queries are made and it works quite well.
The current design of the system doesn't scale very well, with O(n) hops to make a lookup. If I have enough time to figure out the finger table, this number can be brought down to O(log n) hops per lookup. Far more work is needed to ensure that the system is durable and reliable though.