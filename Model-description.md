#Constraints
I strongly believe in simplification. Any model has to implement only those features it is meant to study. For example, if we study routing, it's not reasonable to pay major attention to power savings evaluation.

A simplified approach is used in this model. Let's examine several assumptions.

## No collisions
Collisions are out of concern for examined attacks. As it's not correct to ignore delays, transmissions are delayed: any time a new packet is about to be transferred, the node waits for some time (actual delays for various MAC technologies are calculated in the paper for the model). Then transmission is performed immediately.

Let us give another explanation. There are several types of delays. Almost all delayes are ignored: we're not interested in queueing (although such functionality may be added later), actual delay for transmission of signal - spreading delay is about several nanoseconds, which is far far less than timing values in the model. The only delay which can not be ignored - delay of transmission, which means time which is required to "push" another one bit into the medium. Actually when some speak about transmission rate, they mean exactly rate of this delay.

## Static topology
By topology we mean two things:

1. Number of nodes;

2. Average frequency.

There is a significant reason for such a constraint: statictical education. The purpose of this model is constructing a Intrusion Detection System based on statistical values (such as number of packets in several seconds). Change of number of nodes or packet creation rates will lead to change of statistics. In such case maleficent behavior for previous state may transform into normal behavior for a new state and vice versa.

#System structure

As mentioned before, the system is very simple and consists of several nodes:

1. For every attack (15 types of attacks are examinde) there is a special node with special way of behavior (increased frequency of packet generation, specified destination address and so on);

2. There is a special collector node, which periodically writes to file statistics for previous T seconds. It provides public methods which are called by other nodes in the system. Collection protocol/algorithm is still out of our concern (yet in future such functionality may be added).

3. Special network descriptions are created for:

3.1 Two topologies: mesh & cluster tree;

3.2 Various number of nodes: 10, 15, 20

3.3. Various packet generation policy:

3.3.1 Stochastic addresses, equal periods;

3.3.2 Stochastic addresses, various periods;

3.3.3 Determined addresses, equal periods;
