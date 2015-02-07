To answer your first question: Yes Hive2Hive >1.2.0. works on Android. However, some key points need to be regarded.

### NAT traversal
Since mobile phones can be behind the NAT of the cellular network provider, NAT traversal using relay peers needs to be set up. This means, there need to be well-known relay peers in the network. To start relay peers, include the following dependency in your Hive2Hive client:
```
<dependency>
	<groupId>net.tomp2p</groupId>
	<artifactId>tomp2p-nat</artifactId>
	<version>...</version>
	<scope>compile</scope>
</dependency>

...

<repository>
	<id>tomp2p.net</id>
	<name>TomP2P Repository</name>
	<url>http://tomp2p.net/dev/mvn/</url>
</repository>
```


Then start a relay peer using a already connected Hive2Hive node:
```
new PeerBuilderNAT(h2hNode.getPeer().peer()).start();
```

Voilà, peers behind NAT devices / firewalls (like mobile phones) can now connect to this relay peer as follows:

```
PeerNAT peerNat = new PeerBuilderNAT(h2hNode.getPeer().peer()).start();
RelayClientConfig config = new TCPRelayClientConfig();
FutureRelayNAT futureRelayNAT = peerNat.startRelay(config, relayPeerAddress).awaitUninterruptibly();
```


### Energy consumption
As you can see, we used <code>TCPRelayClientConfig</code> above. This opens a steady TCP connection between the relay peer and the mobile phone to push messages through the NAT. In cellular networks, this connection drains much battery because it needs to be maintained using heartbeats.

You can use the Google Cloud Messaging service with a buffer to omit this TCP connection. It slows down requests because a latency of at least 20s is added. If the quota of mobile peers in the DHT is low, this may not reduce overall performance.

To use Google Cloud Messaging, include the following additional artifact in your client:
```
<dependency>
	<groupId>net.tomp2p</groupId>
	<artifactId>tomp2p-android</artifactId>
	<version>...</version>
	<scope>compile</scope>
</dependency>
```

At the relay side, you need to add the GCM ability separately:
```
MessageBufferConfiguration bufferConfiguration = new MessageBufferConfiguration().bufferAgeLimit(20 * 1000);
AndroidRelayServerConfig androidServer = new AndroidRelayServerConfig(gcmAuthenticationKey, 5, bufferConfiguration);
new PeerBuilderNAT(h2hNode.getPeer().peer()).addRelayServerConfiguration(RelayType.ANDROID, androidServer).start();
```
The <code>gcmAuthenticationKey</code> is the API key to use Google Cloud Messaging. It can be obtained <a href="https://console.developers.google.com/">here</a>.

At the Android side, you need to configure that you want to use the relay with GCM instead of an open TCP connection:
```
RelayClientConfig config = new AndroidRelayClientConfig(gcmRegistrationID);
FutureRelayNAT futureRelayNAT = peerNat.startRelay(config, relayPeerAddress).awaitUninterruptibly();
```
The <code>gcmRegistrationID</code> is the sender ID, which can also be obtained at the Google Developers Console, together with the authentication key.

### Encryption
### Serialization