## User Connection

### User Client

#### Master Client

### Client Session

## Versioning & Conflict Management (vDHT)

## Replication

In a DHT, all data is spread over the network. On each participating peer, some storage space is used to store (foreign) data. Since a peer-to-peer network has to deal with churn (i.e., high fluctuation of online/offline switches), that data needs to be *replicated* on multiple peers. This is due to the replication factor that typically is between 3 and 6. Hive2Hive allows to configure this replication factor.

This introduces the usage of a multiple of the storage space in the network, compared to the space used on the local disk. Thus, Hive2Hive uses a so-called [[Time-To-Live|p2p-concepts#time-to-live-ttl]] mechanism since a careful clean-up management is crucial.

## Time-To-Live (TTL)

The *time-to-live* concept helps to keep the network clean in the long-run. Content that is stored in the DHT and reaches the TTL is automatically removed from the network. By default TTL for all data objects is more than 1 year, but can be cofigured. Moreover, the TTL on an active data object is refreshed from time to time.