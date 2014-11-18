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

1. [[Unshare|]] all shared folders.
2. Remove the [[User Encryption Public Key|security-concepts#user-encryption-public-key]] from the DHT.
3. Remove the [[User Locations|overall-concept#user-locations]] list from the DHT.
4. Remove the [[User Profile|overall-concept#user-profile]] from the DHT.

However, in case a user does not unregister from the network but remains absent for long time, the [[Time-To-Live |p2p-concepts#time-to-live-ttl]] (TTL) mechanism will remove all of the user's files, that are not shared, from the network.

## Login

## Logout