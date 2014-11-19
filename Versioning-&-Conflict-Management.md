## vDHT

## Version Conflicts

If multiple [[User Clients|p2p-concepts#user-client]] try to [[modify|file-management#modify]] and put files simultaneously, a *version conflict* may appear. So in order to detect and avoid such version conflicts, Hive2Hive uses a versioning approach based on [[Version Keys|p2p-concepts#version-keys]].

As soon as version-controlled data needs to be put, a version key must be generated for that data item. This version key consists of a timestamp and a hash over the data to be put.

With this mechanism, the storing peer is able to control whether the requested put contains data that is based on the already stored data. For this reason, every user client that tries to put modified data to the DHT has to provide a the new version key.

The following data objects are version-controlled:
* [[File Chunk|overall-concept#file-chunk]]

## Concurrent Modification