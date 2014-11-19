## vDHT

## Version Conflicts

If multiple [[User Clients|p2p-concepts#user-client]] try to [[modify|file-management#modify]] and put files simultaneously, a *version conflict* may appear. So in order to detect and avoid such version conflicts, Hive2Hive uses a versioning approach based on [[Version Keys|p2p-concepts#version-keys]].

As soon as version-controlled data needs to be put, a version key must be generated for that data item. This version key consists of a timestamp and a hash over the data to be put.

With this mechanism, the storing peer is able to control whether the requested put contains data that is based on the already stored data. For this reason, every user client that tries to put modified data to the DHT has to provide a the new version key.

The following data objects are version-controlled:
* [[File Chunk|overall-concept#file-chunk]]

**Example 1**

Due to due to [[Replication|p2p-concepts#replication]], version X of some data object is stored on multiple peers.

![Version Conflict Example 1](http://hive2hive.com/wp-content/uploads/2014/03/VersionConflictExample1.png)

1. [[User Client|p2p-concepts#user-client]] U1 of user U modifies version X.
2. U1 puts the new version Y1, which bases on version X, to all replication peers.
3. Another user client of the same user U, U2, modifies the version X as well.
4. U2 tries to put the new version Y2, which also bases on version X, to all replication peers.

This version conflict is detected because all storing peers check whether the new version key bases on the stored one. If not, they deny the put request. For this reason, U2 cannot put its version Y2 because U1 was faster with putting its version Y1.

**Example 2**

Due to due to [[Replication|p2p-concepts#replication]], version X of some data object is stored on multiple peers: A, B, C, D and E.

![Version Conflict Example 2](http://hive2hive.com/wp-content/uploads/2014/03/VersionConflictExample2.png)

* 1a. [[User Client|p2p-concepts#user-client]] U1 of user U modifies version X  
* 2a. U1 successfully puts its new version Y1 on peers A, B and C.  

* 1b. Another user client of user U, U2, modifies the version X as well.
* 2b. U2 successfully puts its new version Y2 on peers D and E.  

* 3a. Version Y1 is denied on peers D and E, because there U2 was faster and Y1 does not base on Y2.
* 3b. Version Y2 is denied on peers A, B and C, because there U1 was faster and Y2 does not base on Y1.

## Concurrent Modification