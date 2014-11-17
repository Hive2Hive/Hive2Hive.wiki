To understand how Hive2Hive works under the hood, it is necessary to understand the overall concept. This page explains how the components are associated and interact.

**Don't be shocked, it's actually pretty easy!**

* [[Distributed Hash Table (DHT)|overall-concept#distributed-hash-table-dht]]
  * [[Location Keys|overall-concept#location-keys]]
  * [[Content Keys|overall-concept#content-keys]]
* [[User Management|overall-concept#user-management]]
  * [[User Profile|overall-concept#user-profile]]
  * [[User Public Key|overall-concept#user-public-key]]
  * [[User Locations|overall-concept#user-locations]]
* [[File Management|overall-concept#file-management]]
  * [[File Tree|overall-concept#file-tree]]
    * [[File Index|overall-concept#file-index]]
      * [[File RSA Key Pair|overall-concept#file-rsa-key-pair]]
      * [[MD5 Version Hash|overall-concept#md5-version-hash]]
    * [[Folder Index|overall-concept#folder-index]]
      * [[Sharer List|overall-concept#sharer-list]]
  * [[Meta File|overall-concept#meta-file]]
    * [[File Version|overall-concept#file-version]]
    * [[File Chunk|overall-concept#file-chunk]]
* [[Hive2Hive Model|overall-concept#hive2hive-model]]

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

### Content Keys

Hive2Hive uses so-called *content keys*, as used with TomP2P, and refers to another key dimension after the [[Location Keys|overall-concept#location-keys]]. Simply speaking, it allows to store multiple data objects under the same location key, each having a different content key. For any given location key, one of 2^160 different content keys can be chosen.

Normally, the content keys used in Hive2Hive are hashes of constants, depending on the type of the data to be stored. This reduces the probability of hash collisions.  

| **Object** | **Location Key** | **Content Key** | **[[Encryption|security-concepts#encryption]]** |
|--------|--------------|-------------|------------|
| [[User Profile|overall-concept#user-profile]] | hash([[User ID, Password, PIN|security-concepts#user-credentials]]) | `USER_PROFILE` | Symmetric with password and pin (256 bit) |
| [[Meta File|overall-concept#meta-file]] | hash(public key) | `META_FILE` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[File Chunk|overall-concept#file-chunk]] | hash(random String) | `FILE_CHUNK` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[User Public Key|overall-concept#user-public-key]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_PUBLIC_KEY` | public, not encrypted |
| [[User Locations|overall-concept#user-locations]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_LOCATIONS` | public, not encrypted |
| [[User Profile Task|messaging#user-profile-tasks]] | hash([[User ID|security-concepts#user-credentials]]) | timestamp | Hybrid with RSA (2048 bit) and AES (256 bit) |

## User Management

### User Profile
The central element of the user management in Hive2Hive is the *user profile*. This user profile contains all relevant information about a user in the network. Thus, a user’s profile has not much in common with those profiles on social platforms like Facebook. In contrast, it must be kept private!

A user profile holds the following information:
* User ID
* [[File Index Tree|overall-concept#file-tree]]
* [[Protection RSA Key Pair|#protection-key-pair]]
* [[User RSA Key Pair|security-concepts#user-rsa-key-pair]]

Although the user profile itself must remain private, the *User ID* can be made public, e.g., to retrieve invitations.

### User Public Key

Each user owns a personal [[User RSA Key Pair|security-concepts#user-rsa-key-pair]] that is stored in the [[User Profile|overall-concept#user-profile]]. In Hive2Hive, the *public key* of this key pair is referred to as *User Public Key* and is published publicly in the DHT, such that everyone can find it.

Thus, deriving the [[Location Key|overall-concept#location-keys]] for this key is easy and can be achieved by hashing the *User ID*.

The user public key is used for the following:
* [[Message Encryption|]]
* [[Message Authentication|]]

### User Locations

Every user using Hive2Hive can potentially possess several client machines. These clients may even be online at the same time. So in order to know what clients of a user are online, some lookup mechanism for their respective locations is required. For this reason, a per-user list, called *user locations*, is published publicly in the DHT, such that everyone can find it.

Thus, deriving the [[Location Key|overall-concept#location-keys]] for these locations is easy and can be achieved by hashing the *User ID*.

The user location list contains a list of all online clients (IP address and port).

The user locations should always remain up-to-date. When a user's client logs in, a reference to it must be added to the list. When a user's client logs out, the reference must be removed (*friendly logout*). Since unfriendly logouts need to be considered as well, the user locations are checked and cleaned every time a client detects an inconsistent state.

The user locations are used for the following:
  * [[Messaging|messaging]]

## File Management

### File Tree

In order to keep track of a user's files, her [[User Profile|overall-concept#user-profile]] contains a tree of indices. This index tree is equitable to the file tree on the user's local disk.

For every file or folder that gets stored with Hive2Hive, an index is created:
* [[File Index|overall-concept#file-index]]
* [[Folder Index|overall-concept#folder-index]]

#### File Index

A *file index* comprises the following:
* [[Per-file RSA Key Pair|overall-concept#file-key-pair]]
* [[MD5 Version Hash|overall-concept#md5-version-hash]]

##### File RSA Key Pair

Each file index contains a per-file [RSA key pair](http://en.wikipedia.org/wiki/RSA_(cryptosystem)) for the encryption.

The *public key* has two functions. It is used to encrypt the file, but also serves as [[Location Key|overall-concept#location-keys]] for the associated [[Meta File|overall-concept#meta-file]].

The *private key* is used to decrypt the file.

##### MD5 Version Hash

Each file index also contains a [MD5 hash](http://en.wikipedia.org/wiki/MD5) of the newest version of the associated file. With the aid of this hash, the synchronization process is much easier. Comparing changes on the local disk and in the network is much faster than re-hashing all files when a comparison takes place. As a drawback, however, this hash needs to be updated as soon as the content of the associated file is updated.

#### Folder Index

In contrast to files, a folder can be shared. Thus, a *folder index* holds the following:
* Protection Key Pair
* [[Sharer List|overall-concept#sharer-list]]

##### Sharer List

In order to keep track of all users that share the associated folder, a list of users having access to the folder is kept in the folder index. This list is considered when sending [[Notifications|messaging#notifications]] as soon as a file within the folder has been added, updated, moved or deleted.

### Meta File

A *meta file* is a separate object in the DHT, stored on a random peer in the DHT. It contains the following meta information about the associated file:
* RSA Key-Pair
* List of [[File Versions|overall-concept#file-version]]

#### File Version

A *file version* represents a single version in time of a file. It contains the following information:
* Version Counter
* File Size
* Date
* List of [[File Chunks|overall-concept#file-chunk]]

#### File Chunk

For a better distribution of all data in the network, files are *chunked* to a user-configurable size. All chunks of a file are encrypted with the same public key that is stored in the [[Meta File|overall-concept#meta-file]]. 
The [[Location Key|overall-concept#location-keys]] of each chunk is randomly generated, ensuring a uniform distribution among all peers in the DHT.

Chunks are the essential data parts in the DHT. To achieve an efficient replication, the chunk size should be rather small and proportional to the assumed bandwith. The bandwidth may differ for each application: Some may need to synchronize chunks over the Internet while others only act in a LAN with higher throughput, lower error rates and latency.

## Hive2Hive Model

This class diagram shows the above mentioned components and shows their relations. All elements inherit from *NetworkContent* that ensures the proper handling of serialization, versioning, conflict handling and [[time-to-live|p2p-concepts#time-to-live-ttl]].

![Hive2Hive Class Diagram](http://hive2hive.com/wp-content/uploads/2013/12/ModelUML.png)