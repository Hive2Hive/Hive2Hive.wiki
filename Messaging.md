## Notifications

For the fast and efficient synchronization of currently online clients, the clients push updates using direct messages. These messages are called notifications.

The procedure is shown with an example in the figure, where Alice wants to send a message to Bob.

* 1. Alice gets Bob’s [[User Public Key|overall-concept#user-public-key]] from the DHT.
* 2. Then, the [[User Locations|overall-concept#user-locations]] of Bob are read. In this case, Bob currently has only one client online.
* 3. Alice encrypts the message with Bob’s public key, signs it with her own private key and sends it to Bob’s client.
* 4. Before decrypting and executing the message with his own private key, Bob checks Alice’s signature with aid of her [[User Public Key|overall-concept#user-public-key]].

![Notification Mechanism](http://hive2hive.com/wp-content/uploads/2013/12/MessagingExample.png)