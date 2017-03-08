# User manual

This manual contains brief description of how the model should be used.

## Model structure

The model, like any other model in OMNeT++ simulator, consists of three main parts:

1. NED files;
2. C++ files;
3. Configuration files.

NED files are descriptions of nodes and networks in special built-in NEtwork Description language. Such files exist for every object of the network (in our case - ZigBee modules). And also there are network descriptions for various types of attacks on ZigBee stack of protocols.

C++ files contain descriptions of behavior of the nodes. These files should not be used or comprehended by end-user.

Configuration files specify parameters of networks and are used by simulation environment to start simulations.

The model contains two implementation of networks:

1. Cluster tree;
2. Mesh network.

Still distinct implementations for these networks exist. Later they are to be conjucted in order to clarify the code and make development easier. But now the implementations are distinct. All files are stored in corresponding folders.

For every network there are multiple types of nodes which implement a certain type of malware behavior. A list of such nodes is given in section with descriptions of reviewed attacks.

There is a node of special type - collector node. It is used to collect statistical information according to [feature set] (https://github.com/Shtrikh17/ZigBee-attacks-model/blob/master/Feature%20set.pdf).

## On modelling assumptions

There are several assumtions used in this work:
### The Medium Access Layer
Actually this layer is not simulated. The model is used to study attacks on wireless sensor networks. And such attacks may take up to several minutes, when processes on MAC layer are run in milliseconds and microseconds. Thus a simplification is required. We use a following approach. The transmission delays were precalculated for several types of MAC layer specifications. When node is about to transfer a packet - it waits for some time and then immediately transfers the packet to the next node in the route. The probability of collisions is counted as negligible (again: the purpose of research are attacks, not stability of ZigBee network protocol or IEEE 802.15.4).
### Network topology is stable
Neither new nodes enter the network and nor some nodes leave it. The reason is simple: change of topology (same as change of frequency characteristics) leads to change of statistical information, which prevents data mining methods from accurate working. In further researches such a behavior may be added to the model. But those works would demand mathematical rationale for model stadiness or even modification of feature set.
### Stochastics in network modelling
Stochastic parameters are used in this model:

1. All addresses (by default) are chosen from a uniform distribution (an exception is described later);
2. Packet generation period for every node is defined by normal distribution (expectation and standard deviation are controlled by modeller);
3. Number of frames inside of packet is defined by geometric distribution (parameter is controlled by modeller).
## Types of attacks
Following attacks are possible to be simulated:
1. 