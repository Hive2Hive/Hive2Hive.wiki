* [[TomP2P|p2p-concepts#tomp2p]]
  * [[Location Keys|p2p-concepts#location-keys]]
  * [[Domain Keys|p2p-concepts#domain-keys]]
  * [[Content Keys|p2p-concepts#content-keys]]
  * [[Version Keys|p2p-concepts#version-keys]]
* [[Hive2Hive Key Mapping|p2p-concepts#hive2hive-key-mapping]]
* [[Replication|p2p-concepts#replication]]
* [[Time-to-Live|p2p-concepts#time-to-live-ttl]]
* [[Peer Management|p2p-concepts#peer-management]]
  * [[User Client|p2p-concepts#user-client]]
  * [[Client Session|p2p-concepts#client-session]]

***

## TomP2P

Hive2Hive relies on modern peer-to-peer (P2P) technology that is implemented by [TomP2P](https://github.com/tomp2p/TomP2P), the most advanced open-source DHT.

TomP2P provides a distributed, multi-key value infrastructure that uses an iterative routing approach. This enables the DHT *put* and *get* operations to use up to 4 different key dimensions to distinguish different data objects that are stored in the DHT. Hive2Hive makes use of all of these key dimensions.

Having the basic [[DHT concept in mind|overall-concept#distributed-hash-table-dht]], let's explore how this storage-mechanism is used in Hive2Hive.

### Location Keys

Hive2Hive uses the term *location key*, as used with TomP2P, which refers to a peer ID in the DHT.

Data objects are stored by using such location keys because they refer to the peer which is responsible for it. A data object's location key is derived from either a public key or custom string:
* Public Key: Because a public key cannot be chosen manually, a (uniform) distribution of the data is achieved in the long-run.
* Custom String: This method allows to explicitly select a peer for the storage.

In case of TomP2P, a location key consists of 160 bits, allowing 2160 different keys. For each object stored in the DHT, the location key must always be known, otherwise the data is not retrievable because the responsible peer cannot be contacted.

![Location Keys](http://hive2hive.com/wp-content/uploads/2013/12/LocationKey.png)

The figure shows the concept of a location key graphically on an example. If the location key is Alice’s user ID Alice (5147), the content is stored on node 4607 because it is the closest one. In contrast, the user ID Bob (1375) would lead to peer 1032. If a public key of an asymmetric key pair is used as the location key, the content gets statistically randomly distributed over the whole DHT. In the example, the target node of the public key’s hash is 243. A good balance of the data is required for a stable network.

### Domain Keys

### Content Keys

Hive2Hive uses so-called *content keys*, as used with TomP2P, and refers to another key dimension after the [[Location Keys|overall-concept#location-keys]]. Simply speaking, it allows to store multiple data objects under the same location key, each having a different content key. For any given location key, one of 2^160 different content keys can be chosen.

Normally, the content keys used in Hive2Hive are hashes of constants, depending on the type of the data to be stored. This reduces the probability of hash collisions.  

### Version Keys

## Hive2Hive Key Mapping

| **Object** | **Location Key** | **Content Key** | **[[Encryption|security-concepts#encryption]]** |
|--------|--------------|-------------|------------|
| [[User Profile|overall-concept#user-profile]] | hash([[User Credentials|security-concepts#user-credentials]]) | `USER_PROFILE` | Symmetric with password and pin (256 bit) |
| [[Meta File|overall-concept#meta-file]] | hash([[File Encryption Public Key|security-concepts#file-encryption-public-key]]) | `META_FILE` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[File Chunk|overall-concept#file-chunk]] | hash(random String) | `FILE_CHUNK` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[User Encryption Public Key|security-concepts#user-encryption-public-key]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_PUBLIC_KEY` | public, not encrypted |
| [[User Locations|overall-concept#user-locations]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_LOCATIONS` | public, not encrypted |
| [[User Profile Task|messaging#user-profile-tasks]] | hash([[User ID|security-concepts#user-credentials]]) | timestamp | Hybrid with RSA (2048 bit) and AES (256 bit) |

## Replication

In a DHT, all data is spread over the network. On each participating peer, some storage space is used to store (foreign) data. Since a peer-to-peer network has to deal with churn (i.e., high fluctuation of online/offline switches), that data needs to be *replicated* on multiple peers. This is due to the replication factor that typically is between 3 and 6. Hive2Hive allows to configure this replication factor. The replication work itself is managed by the [[TomP2P|p2p-concepts#tomp2p]] library.

This introduces the usage of a multiple of the storage space in the network, compared to the space used on the local disk. Thus, Hive2Hive uses a so-called [[Time-To-Live|p2p-concepts#time-to-live-ttl]] mechanism since a careful clean-up management is crucial.

## Time-To-Live (TTL)

The *time-to-live* concept helps to keep the network clean in the long-run. Content that is stored in the DHT and reaches the TTL is automatically removed from the network. By default TTL for all data objects is more than 1 year, but can be cofigured. Moreover, the TTL on an active data object is refreshed from time to time.

***

## Peer Management

### User Client

#### Master Client

### Client Session