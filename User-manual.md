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

## Types of attacks

The model is capable of simulating several types of attacks

###