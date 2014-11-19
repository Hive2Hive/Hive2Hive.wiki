In order to improve the stability and performance of the Hive2Hive library, some optimizations have been built-in.

* [[Concurrency|optimizations#concurrency]]
* [[Caching|optimizations#caching]]

***

## Concurrency

Some operations in the [[User Management|user-management]] and [[File Management|file-management]] might take quite some time du to:
* Key Pair Generation
* Network Latency

For this reason, all operations are executed in an asynchronous manner such that they can be run in parallel. Furthermore, each operation is compound using process components of the [[Hive2Hive Process Framework|processes]]. This allows to fine-tune the concurrency of process-internal steps even more.

## Caching

Oftentimes, some data objects have to be fetched from the DHT for more than only one operation. Instead of *getting* and *putting* such objects multiple times, they get cached locally instead.

### User Profile Caching

### User Encryption Public Key Caching

Since a user's [[User Encryption Public Key|security-concepts#user-encryption-public-key]] is never changed and used a lot by other users, these other user's [[User Clients|p2p-concepts#user-client]] cache this key for some time. On every usage of the key, the lifespan of this cache is extended for a little longer.

This cache is stored locally on the user client's disk such that it can be re-used once it reconnects to the network.