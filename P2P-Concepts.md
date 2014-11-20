* [[TomP2P|p2p-concepts#tomp2p]]
  * [[Location Keys|p2p-concepts#location-keys]]
  * [[Domain Keys|p2p-concepts#domain-keys]]
  * [[Content Keys|p2p-concepts#content-keys]]
  * [[Version Keys|p2p-concepts#version-keys]]
* [[Replication|p2p-concepts#replication]]
* [[Time-to-Live|p2p-concepts#time-to-live-ttl]]
* [[Peer Management|p2p-concepts#peer-management]]
  * [[User Client|p2p-concepts#user-client]]
  * [[Client Session|p2p-concepts#client-session]]

***

## TomP2P

Hive2Hive relies on modern peer-to-peer (P2P) technology that is implemented by [TomP2P](https://github.com/tomp2p/TomP2P), the most advanced open-source [[DHT|overall-concept#distributed-hash-table-dht]].

TomP2P provides a distributed, multi-key value infrastructure that uses an iterative routing approach. This enables the DHT *put* and *get* operations to use up to 4 different key dimensions to distinguish different data objects that are stored in the DHT. All keys have a key length of 160 bits.

Hive2Hive makes use of the location-, content- and version key dimensions.

| **Object** | **[[Location Key|p2p-concepts#location-keys]]** | **[[Content Key|p2p-concepts#content-keys]]** | **[[Version Key|p2p-concepts#version-keys]]** |
|------------|------------------|-----------------|-----------------|
| [[User Profile|overall-concept#user-profile]] | hash([[User Credentials|security-concepts#user-credentials]]) | `USER_PROFILE` | no version control |
| [[User Locations|overall-concept#user-locations]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_LOCATIONS` | no version control |
| [[User Encryption Public Key|security-concepts#user-encryption-public-key]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_PUBLIC_KEY` | no version control|
| [[User Profile Task|messaging#user-profile-tasks]] | hash([[User ID|security-concepts#user-credentials]]) | timestamp | no version control |
| [[Meta File|overall-concept#meta-file]] | hash([[File Encryption Public Key|security-concepts#file-encryption-public-key]]) | `META_FILE` | no version control |
| [[File Chunk|overall-concept#file-chunk]] | hash(random String) | `FILE_CHUNK` | timestamp + hash(file chunk) |

### Location Keys

The *location key* is the first key dimension considered in the [[TomP2P|p2p-concepts#tomp2p]] DHT routing. It refers to a peer ID in the DHT.

In Hive2Hive, data objects are stored by using such location keys because they refer to the peer which is responsible for it. A data object's location key is derived from either a public key or custom string:
* Public Key: Because a public key cannot be chosen manually, a (uniform) distribution of the data is achieved in the long-run.
* Custom String: This method allows to explicitly select a peer for the storage.

![Location Keys](http://hive2hive.com/wp-content/uploads/2013/12/LocationKey.png)

*Example: The figure shows the concept of a location key graphically on an example. If the location key is Alice’s user ID Alice (5147), the content is stored on node 4607 because it is the closest one. In contrast, the user ID Bob (1375) would lead to peer 1032. If a public key of an asymmetric key pair is used as the location key, the content gets statistically randomly distributed over the whole DHT. In the example, the target node of the public key’s hash is 243. A good balance of the data is required for a stable network.*

### Domain Keys

The *domain key* is the second key dimension considered in the [[TomP2P|p2p-concepts#tomp2p]] DHT routing. It allows an application to store data objects under the same [[Location Key|p2p-concepts#location-keys]], but in different domains.

This key dimension is not used with Hive2Hive.

### Content Keys

The *content key* is the third key dimension considered in the [[TomP2P|p2p-concepts#tomp2p]] DHT routing. It allows to store multiple data objects under the same [[Domain Key|p2p-concepts#domain-keys]]), each having a different content key.

In Hive2Hive, such content keys are used to distinguish data objects that are stored under the same location key, such as the [[User Profile|overall-concept#user-profile]], the [[User Locations|overall-concept#user-locations]] and the [[User Encryption Public Key|security-concepts#user-encryption-public-key]]. Hive2Hive uses hashes of predefined constants, depending on the type of the data object to be stored. This reduces the probability of hash collisions. In the case of [[User Profile Tasks|messaging#user-profile-tasks]], timestamps are used as content keys in order to guarantee a chronological ordering.

### Version Keys

The *version key* is the fourth key dimension considered in the [[TomP2P|p2p-concepts#tomp2p]] DHT routing. It allows to store multiple versions of data objects under the same [[Content Key|p2p-concepts#domain-keys]]), each having a different version key.

In Hive2Hive, these version keys consist of a timestamp and a hash over the data to be put. They are used to implement the [[Versioning & Conflict Management|versioning-&-conflict-management]] of [[File Chunks|overall-concept#file-chunk]].

## Replication

In a DHT, all data is spread over the network. On each participating peer, some storage space is used to store (foreign) data. Since a peer-to-peer network has to deal with churn (i.e., high fluctuation of online/offline switches), that data needs to be *replicated* on multiple peers. This is due to the replication factor that typically is between 3 and 6. Hive2Hive allows to configure this replication factor. The replication work itself is managed by the [[TomP2P|p2p-concepts#tomp2p]] library.

This introduces the usage of a multiple of the storage space in the network, compared to the space used on the local disk. Thus, Hive2Hive uses a so-called [[Time-To-Live|p2p-concepts#time-to-live-ttl]] mechanism since a careful clean-up management is crucial.

## Time-To-Live (TTL)

The *time-to-live* concept helps to keep the network clean in the long-run. Content that is stored in the DHT and reaches the TTL is automatically removed from the network. By default TTL for all data objects is more than 1 year, but can be cofigured. Moreover, the TTL on an active data object is refreshed from time to time.

***

## Peer Management

### User Client

A so-called *user client* refers to one of a user's machines in the network. This terminology is required because Hive2Hive allows users to use multiple client machines simultaneously. These different machines represent different peers, with different peer IDs, in the network. Each peer is responsible for another key-range in the [[DHT|overall-concept#distributed-hash-table-dht]].

#### Master Client

The *master client* refers to the *main* [[User Clients|p2p-concepts#user-client]] in the network. Normally, this is just the first client that joined. Upon *friendly leave*, another user user client becomes the master client. In case of an *unfriendly leave*, the remaining user clients detect the absence of a master client because it cannot be contacted anymore. The selection of a new master client is implicit: The user client with the smallest peer ID becomes the new master client.

The master client is responsible for the following:
* Processing the [[User Profile Task|messaging#user-profile-tasks]] queue.

### Client Session