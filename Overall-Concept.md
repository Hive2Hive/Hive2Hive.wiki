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

## User Management

### The User Profile
The central element of the user management in Hive2Hive is the *user profile*. This user profile contains all relevant information about a user in the network. Thus, a user’s profile has not much in common with those profiles on social platforms like Facebook. In contrast, it must be kept private!

A user profile holds the following information:
* [[File Index Tree|overall-concept#file-tree]]
* [[Default Protection Key|#protection-key]]
* [[Encryption Key|#encryption-key]]

#### File Tree

For every file or folder that gets stored with Hive2Hive, an index is created:
* [[File Index|overall-concept#file-index]]
* [[Folder Index|overall-concept#folder-index]]

In order to keep track of a user's files, her user profile contains a tree of indices. This index tree is equitable to the file tree on the user's local disk.

##### File Index

A *file index* holds the per-file encryption RSA key pair. The public and the private key have two functions: The public key is used as the location key to store and retrieve the MetaFile; the private key is used to decrypt it (the purpose of a MetaFile is explained below). Next to the key pair, the FileIndex holds a MD5 hash of the newest file version such that the synchronization process is easier. Changes on disk and in the network can be compared much faster using this hash, than re-hashing all files when the comparison takes place. As a drawback, the hash needs to be updated when the content of the file is updated. Despite, to enable a fast file synchronization during the login it has been implemented this way.

##### Folder Index

In contrast to the file index, a *folder index* does not have a MD5 hash or an encryption key pair. A folder has additional sharing functionality and needs to hold a protection key in case it is shared with other users. The reason and mechanics of this key is described in the authenticity section.
To be able to keep track over all sharers, a list of users having access to the folder is kept in the FolderIndex in the UserProfile. Knowing which users have access to which files are required for the push notifications: clients currently online receive messages when a file has been added, updated, moved or deleted.

### UserPublicKey