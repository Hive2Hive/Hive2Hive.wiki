To understand how Hive2Hive works under the hood, it is necessary to understand the overall concept. This page explains how the components are associated and interact.

## Distributed Hash Table (DHT)

Hive2Hive relies on modern *peer-to-peer* (P2P) technology that is implemented by [TomP2P](https://github.com/tomp2p/TomP2P), the most advanced open-source DHT.

A DHT is a so-called overlay network. A computer can join this overlay network; it is then a peer (or node) of the DHT. All peers together form a ring (or a tree). In a DHT, every node receives an ID (within the namespace of the DHT), which is used to find and locate peers. Data can now be stored in the DHT in a distributed manner, by randomly asking peers to store it. Thus, every peer can store and retrieve data from other peers. 

Each peer in the DHT has a unique peer ID, being in the same range as the DHT's location keys. The peer ID helps to find and locate a peer. Having the same ID ranges helps assigning responsibilities over data objects: For any given object ID, the peer with the closest peer ID is responsible for the storage and replication of this object.

### Location Keys

Having the basic DHT concept in mind, let's explore how this storage-mechanism is used in Hive2Hive. Hive2Hive uses the term *location key*, as used with TomP2P, which refers to a peer ID in the DHT.

Data objects are stored by using such location keys because they refer to the peer which is responsible for it.
A data object's location key is derived from either a public key or custom string:
* Public Key: Because a public key cannot be chosen manually, a (uniform) distribution of the data is achieved in the long-run.
* Custom String: This method allows to explicitly select a peer for the storage.

In case of TomP2P, a location key consists of 160 bits, allowing 2160 different keys. 
For each object stored in the DHT, the location key must always be known, otherwise the data is not retrievable because the responsible peer cannot be contacted.

![Location Keys](http://hive2hive.com/wp-content/uploads/2013/12/LocationKey.png)

The figure shows the concept of a location key graphically on an example. If the location key is Alice’s user ID Alice (5147), the content is stored on node 4607 because it is the closest one. In contrast, the user ID Bob (1375) would lead to peer 1032. If a public key of an asymmetric key pair is used as the location key, the content gets statistically randomly distributed over the whole DHT. In the example, the target node of the public key’s hash is 243. A good balance of the data is required for a stable network.