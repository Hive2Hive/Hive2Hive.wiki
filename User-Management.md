The *user management* encapsulates the following operations:

* [[Register|user-management#register]]
* [[Unregister|user-management#unregister]]
* [[Login|user-management#login]]
* [[Logout|user-management#logout]]

***

## Register

Every user that wants to be connected to the network, needs to be announced first. This is done with a one-time *registration*. This registration requires the [[User Credentials|security-concepts#user-credentials]] as parameters. These credentials are used for the following:
* Avoid user ID conflicts
* Avoid multiple registration of the same user
* [[User Profile Encryption|security-concepts#user-profile-encryption]]

The registration process includes the following steps:

1. Check if a user with the provided user ID already exists.
2. If not, a new [[User Profile|overall-concept#user-profile]] is created.
3. The created user profile is put to the DHT. (see [[User Profile Location|security-concepts#user-profile-location]])
4. A new [[User Locations|overall-concept#user-locations]] list is created.
5. The created user locations list is put to the DHT.
6. A new [[User Encryption Key Pair|security-concepts#user-encryption-key-pair]] is created.
7. The created [[User Encryption Public Key|security-concepts#user-encryption-public-key]] is put to the DHT.
8. A new [[User Authentication Key Pair|security-concepts#user-authentication-key-pair]] is created.

## Unregister

A registered user might want to leave the network and not come back. In this case, the user can be *unregistered*.

This operation has not yet been implemented, but would comprise the following steps:

1. [[Unshare|file-management#unshare]] all shared folders.
2. Remove the [[User Encryption Public Key|security-concepts#user-encryption-public-key]] from the DHT.
3. Remove the [[User Locations|overall-concept#user-locations]] list from the DHT.
4. Remove the [[User Profile|overall-concept#user-profile]] from the DHT.

However, in case a user does not unregister from the network but remains absent for long time, the [[Time-To-Live |p2p-concepts#time-to-live-ttl]] (TTL) mechanism will remove all of the user's files, that are not shared, from the network.

## Login

Users that are [[registered|user-management#register]] to the network can *login* to the network from one of their [[User Clients|p2p-concepts#user-client]] and present themselves as *online*. This login requires the [[User Credentials|security-concepts#user-credentials]] as parameters.

Upon successful login, the connected user client is triggered to synchronize its local state with the network. Also, since this client now is online, it is able to receive [[Notifications|messaging#notifications]].

The login process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
2. A new [[Client Session|p2p-concepts#client-session]] is created.
3. The [[User Locations|overall-concept#user-locations]] list is fetched from the DHT.
  1. The connecting clients' location information is added to the list.
  2. Possible *unfriendly leaves* of other user clients are detected.
  3. It's evaluated whether the connecting user client is the [[Master Client|p2p-concepts#master-client]].
  4. The user locations list is put back to the DHT.
4. [[File Synchronization|]] takes place.
5. If the connecting user client is the master client, all [[User Profile Tasks|messaging#user-profile-tasks]] are processed.

## Logout

A user that is logged in with one of her [[User Clients|p2p-concepts#user-client]] might want to disconnect the connected client. In this case, the user client can be *logged out*. As soon as all user clients of a user are logged out, the user is presented as *offline*.

A proper logout is referred to as *friendly leave* from the network. (As opposed to *unfreindly leave*.)

In order to detect file changes during the offline phase of a user client, the last synchronized state is persisted on the client’s local disk. This information is considered during the next login.

The logout process includes the following steps:

1. The [[User Locations|overall-concept#user-locations]] list is fetched from the DHT.
  1. The disconnecting clients' location information is removed from the list.
  2. The user locations list is put back to the DHT.
2. The [[User Clients|p2p-concepts#user-client]] state is persited on the local disk.