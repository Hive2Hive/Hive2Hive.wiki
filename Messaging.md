Hive2Hive discriminates between two different types of *messages*:

* [[Notifications|messaging#notifications]]
* [[User Profile Tasks|messaging#user-profile-tasks]]

Both types of messages are [[encrypted|security-concepts#encryption-of-messages]] and [[authenticated|security-concepts#authentication-of-messages]].

***

## Notifications

For the direct and fast synchronization between currently online [[User Clients|p2p-concepts#user-client]], so-called *notifications* are used.

**Example**

Alice wants to send a notification to Bob.

![Notification Mechanism](http://hive2hive.com/wp-content/uploads/2013/12/MessagingExample.png)

1. Alice gets Bob’s [[User Public Key|overall-concept#user-public-key]] from the DHT.
2. Then, she reads Bob's [[User Locations|overall-concept#user-locations]]. In this case, only one of Bob's [[User Clients|p2p-concepts#user-client]] is online.
3. Alice encrypts the notification with Bob’s [[User Encryption Public Key|security-concepts#user-encryption-public-key]], signs it with her own [[User Authentication Private Key|security-concepts#user-authentication-private-key]] and sends it to Bob’s user client.
4. After the authentication verification with Alice's [[User Authentication Public Key|security-concepts#user-authentication-public-key]], Bob decrypts the notification with his [[User Encryption Private Key|security-concepts#user-encryption-private-key]].

## User Profile Tasks

It may happen that no client of a given user is online. Thus, the user's [[User Locations|overall-concept#user-locations]] list is empty and cannot be used to fetch contact information. For such scenarios, Hive2Hive uses so called *user profile tasks* to achieve an indirect communication.

When a sending user (A) wants a receiving user (B) to modify her private [[User Profile|overall-concept#user-profile]], but the receiving user currently has no online client, the sending user cannot *send* a message. Instead, the sender can *put* a user profile task to a specific other peer (C).

Deriving the [[Location Key|p2p-concepts#location-keys]] of this other peer (C) in the receivers (B) stead can be achieved by hashing the User ID.

As soon as the receiving user (B) logs in to the network, it checks, fetches and processes the task queue stored on peer (C).

The peer responsible for a user's user profile tasks (C) stores all tasks in an ordered queue. The order needs to be conserved because there might be some dependencies between consecutive tasks. Hive2Hive achieves this ordering in the DHT by using [[Content Keys|overall-concept#content-keys]]: The current timestamp, instead of a constant, is encoded and used as content key. This way, it can easily be reconstructed.

*Example: Bob receives a user profile task from Alice that invites him to a shared folder. Some moments later, Alice adds one or multiple files to the shared folder. Since Bob is not online, the tasks are queued in the network until he logs in the next time. The sharing task needs to be processed first, otherwise Bob does not know what to do with Alice’s files if he does not know that she shared the encircling folder with him.*)