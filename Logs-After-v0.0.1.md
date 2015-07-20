## July 18 2015 | Starting Stabilization

I've started adding the necessary stabilization code to allow monitoring of a successor and predecessor. This code will be run through the heartbeat to see when the predecessor or successor dies.

## July 19 2015 | Rebuilding the ring

I worked on having the nodes attempt to rebuild the ring. The repairs are very slowly due to the delays put in place under normal operations so as not to overload a peer or the network and to reduce the overhead, but when repairing the system, the heart rate should increase to decrease the elay in the time it takes to fix the ring.