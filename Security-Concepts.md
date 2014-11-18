In this section, the most fundamental security concerns and aspects, which are considered in the Hive2Hive project, are presented.

* [[User Protection|security-concepts#user-protection]]
  * [[User Credentials|security-concepts#user-credentials]]
  * [[User Profile Protection|security-concepts#user-profile-protection]]
    * [[User Profile Encryption|security-concepts#user-profile-encryption]]
    * [[User Profile Location|security-concepts#user-profile-location]]
* [[Encryption|security-concepts#encryption]]
  * [[User Encryption Key Pair|security-concepts#user-encryption-key-pair]]
    * [[User Encryption Public Key|security-concepts#user-encryption-public-key]]
    * [[User Encryption Private Key|security-concepts#user-encryption-private-key]]
  * [[File Encryption Key Pair|security-concepts#file-encryption-key-pair]]
    * [[File Encryption Public Key|security-concepts#file-encryption-public-key]]
    * [[File Encryption Private Key|security-concepts#file-encryption-private-key]]
  * [[Encryption of Data|security-concepts#encryption-of-data]]
  * [[Encryption of Messages|security-concepts#encryption-of-messages]]
* [[Authentication|security-concepts#authentication]]
  * [[User Authentication Key Pair|security-concepts#user-authentication-key-pair]]
    * [[User Authentication Public Key|security-concepts#user-authentication-public-key]]
    * [[User Authentication Private Key|security-concepts#user-authentication-private-key]]
  * [[Shared Authentication Key Pair|security-concepts#shared-authentication-key-pair]]
  * [[Authentication of Data|security-concepts#authentication-of-data]]
  * [[Authentication of Messages|security-concepts#authentication-of-messages]]

***

## User Protection

### User Credentials

So as to protect a user in the P2P network, she is required to provide a set of parameters:
* **User ID** - Unique identifier of the user in the network. This parameter is public.
* **User Password** - The password of the user to login. This parameter must be kept secret.
* **User PIN** - A per-password PIN of the user. In case the user password changes, it is required to change as well. This parameter must be kept secret.

In Hive2Hive, the set of these three parameters is referred to the term *user credentials*. The different parameters are required in different applications of the library in order to ensure a user’s privacy.

The user ID is used for the following:
* Serves as [[Location Key|overall-concept#location-keys]] for the [[User Profile|overall-concept#user-profile]].
* Serves as [[Location Key|overall-concept#location-keys]] for the [[User Locations|overall-concept#user-profile]].
* Serves as [[Location Key|overall-concept#location-keys]] for the [[User Encryption Public Key|security-concepts#user-encryption-public-key]].

### User Profile Protection

All information about a user is stored in the [[User Profile|overall-concept#user-profile]]. Hence, it is of utmost importance to protect this profile as it contains all security keys needed by the user.

#### User Profile Encryption

To keep the content of the [[User Profile|overall-concept#user-profile]] private, it gets symmetrically encrypted as soon as it is put into the DHT. The according *AES* encryption key is derived from the user’s password and PIN by means of the *PBKDF2* key derivation function. For that matter, the PIN is used to generate a fixed ‘local’ salt (as opposed to client-server systems where the salt resides beneath the hashed password on the server side). The salting is required to counter attacks that fetch a user profile and try to crack the encryption password by brute-force dictionary attacks. (Because this library is open-sourced, the key derivation function is known to everybody.)

#### User Profile Location

Another improvement in protecting the [[User Profile|overall-concept#user-profile]] from unaithorized access is to hide it in the DHT. It should not be possible for an attacker to download and crack a very specific user profile. Therefore, the profile’s location is derived from a hash, out of a combination of all [[User Credentials|security-concepts#user-credentials]]. Doing it this way prevents a potential attacker to attack a specific user and instead can only fetch profiles of random users. However, the cracking of an encrypted user profile of an unknown user would be very improvident.

***

## Encryption

### User Encryption Key Pair

Since different users might want to interact over the network, a mechanism is needed to guarantee a secure connection (e.g., to prevent *Man-In-The-Middle Attacks*) or to encrypt data before it is sent over the network.

Each user owns a personal *User Encryption Key Pair* that is created during the initial [[Registration|user-management#register]] and stored in the [[User Profile|overall-concept#user-profile]].

#### User Encryption Public Key

In Hive2Hive, the public key of a user's *User Encryption Key Pair* is referred to as *User Encryption Public Key* and is published publicly in the DHT, such that everyone can find it. It is used to encrypt data that will be decrypted with the [[User Encryption Private Key|security-concepts#user-encryption-private-key]].

Thus, deriving the [[Location Key|overall-concept#location-keys]] for this key is easy and can be achieved by hashing the [[User ID|security-concepts#user-credentials]]. So, as long as another user’s user ID is known, her public encryption key can be fetched and used to encrypt data that is intended to be read only by her.

This key is used for the following:
* [[Data Encryption|security-concepts#encryption-of-data]]
* [[Message Encryption|security-concepts#encryption-of-messages]]

#### User Encryption Private Key

In Hive2Hive, the private key of a user's *User Encryption Key Pair* is referred to as *User Encryption Private Key* and is kept secret in the [[User Profile|overall-concept#user-profile]]. It is used to decrypt data that was encrypted with the [[User Encryption Public Key|security-concepts#user-encryption-public-key]].

This key is used for the following:
* [[Data Decryption|security-concepts#encryption-of-data]]
* [[Message Decryption|security-concepts#encryption-of-messages]]

### File Encryption Key Pair

Hive2Hive provides a per-file encryption for all files in the network. Before getting stored in the DHT, each file is split up into multiple [[File Chunks|overall-concept#file-chunk]], each of them using this exact per-file *file encryption key pair*.

This file encryption key pair is stored in the [[File Index|overall-concept]] of the file.

#### File Encryption Public Key

In Hive2Hive, the public key of a file's *File Encryption Key Pair* is referred to as *File Encryption Public Key* and is stored in the [[File Index|overall-concept#file-index]] of the file. It is used to encrypt files that will be decrypted with the [[File Encryption Private Key|security-concepts#file-encryption-private-key]].

This key is used for the following:
* [[Data Encryption|security-concepts#encryption-of-data]] of all [[File Chunks|overall-concept#file-chunk]] of a file.
* Serves as [[Location Key|overall-concept#location-keys]] for the associated [[Meta File|overall-concept#meta-file]].

#### File Encryption Private Key

In Hive2Hive, the private key of a file's *File Encryption Key Pair* is referred to as *File Encryption Private Key* and is stored in the [[File Index|overall-concept#file-index]] of the file. It is used to decrypt files that was encrypted with the [[File Encryption Public Key|security-concepts#file-encryption-public-key]].

This key is used for the following:
* [[Data Decryption|security-concepts#encryption-of-data]] of all [[File Chunks|overall-concept#file-chunk]] of a file.

### Encryption of Data

The encryption of data depends on what the data represents. This is due to the fact that different data needs to be found and accessed in different ways or might even be decrypted by more than one user. See the table below to see the different encryption approaches.

Currently, the Hive2Hive library discriminates the following encryption modes:
* [AES](http://en.wikipedia.org/wiki/Advanced_Encryption_Standard), symmetric encryption (128 bit, 192 bit or 256 bit)
* [RSA](http://en.wikipedia.org/wiki/RSA_(cryptosystem)), asymmetric encryption (512 bit, 1024 bit, 2048 bit or 4096 bit)
* AES + RSA, hybrid encryption

Hybrid encryption is recommended for large data as it improves the encryption/decryption time by a factor of *~1000*. First, the content is symmetrically encrypted with a generated random *initialization vector* (IV) and a generated AES key. Then, these two encryption parameters are asymmetrically encrypted with the RSA public key.

| **Object** | **[[Location Key|overall-concept#location-keys]]** | **[[Content Key|overall-concept#content-keys]]** | Encryption |
|--------|--------------|-------------|------------|
| [[User Profile|overall-concept#user-profile]] | hash([[User Credentials|security-concepts#user-credentials]]) | `USER_PROFILE` | Symmetric with password and pin (256 bit) |
| [[Meta File|overall-concept#meta-file]] | hash([[File Encryption Public Key|security-concepts#file-encryption-public-key]]) | `META_FILE` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[File Chunk|overall-concept#file-chunk]] | hash(random String) | `FILE_CHUNK` | Hybrid with RSA (2048 bit) and AES (256 bit) |
| [[User Public Key|overall-concept#user-public-key]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_PUBLIC_KEY` | public, not encrypted |
| [[User Locations|overall-concept#user-locations]] | hash([[User ID|security-concepts#user-credentials]]) | `USER_LOCATIONS` | public, not encrypted |
| [[User Profile Task|messaging#user-profile-tasks]] | hash([[User ID|security-concepts#user-credentials]]) | timestamp | Hybrid with RSA (2048 bit) and AES (256 bit) |

### Encryption of Messages

Securing the communication in a P2P network is necessary when investigating the layers below. When TCP is used, the session is not necessarily secured. In case of UDP, a connection-less protocol, packet arrival is not verified and encryption at the application layer must be applied. Intermediate routers and *Internet Service Providers* (ISPs) could read and manipulate the message (*Man-In-The-Middle Attacks*). Encrypting the messages requires additional computation power but provides better security and privacy.

The [[User Encryption Key Pair|security-concepts#user-encryption-key-pair]] is used to secure all communication between different users and between different clients of the same user.

All [[messages|messaging]] in Hive2Hive are encrypted in a hybrid manner.
* AES, 256 bit key length
* RSA, 2048 bit key length

The message content is symmetrically encrypted with a generated random *initialization vector* (IV) and a generated AES key. Then, these two encryption parameters are asymmetrically encrypted with the RSA public key of the receiver.

***

## Authentication

### User Authentication Key Pair

In order to ensure authenticity, data that is stored in the network, as well as messages traversing it, are signed by owner or sender, respectively.

Each user owns a personal *User Authentication Key Pair* that is created during the initial [[Registration|user-management#register]] and stored in the [[User Profile|overall-concept#user-profile]].

This key pair is used for the following:
* [[Data Authentication|security-concepts#authentication-of-data]] of the [[User Profile|overall-concept#user-profile]].
* [[Data Authentication|security-concepts#authentication-of-data]] of the [[User Locations|overall-concept#user-locations]].
* [[Data Authentication|security-concepts#authentication-of-data]] of the [[User Encryption Public Key|security-concepts#user-encryption-public-key]].
* [[Data Authentication|security-concepts#authentication-of-data]] of private (not [[shared|]]) content, such as [[Meta Files|overall-concept#meta-file]] and [[File Chunks|overall-concept#file-chunk]].

#### User Authentication Public Key

In Hive2Hive, the public key of a user's *User Authentication Key Pair* is referred to as *User Authentication Public Key*. This key is provided to peers that store data objects of a user to guarantee the [[authentication of data|security-concepts#authentication-of-data]]. It is used to verify signatures that have been signed with the associated [[User Authentication Private Key|security-concepts#user-authentication-private-key]].

This key is used for the following:
* [[Data Signature Verification|security-concepts#authentication-of-data]]
* [[Message Signature Verification|security-concepts#authentication-of-messages]]

#### User Authentication Private Key

In Hive2Hive, the private key of a user's *User Authentication Key Pair* is referred to as *User Authentication Private Key*. This key is used to sign data on the first put to guarantee the [[authentication of data|security-concepts#authentication-of-data]]. It is used to sign data objects that will be verified with the associated [[User Authentication Public Key|security-concepts#user-authentication-public-key]].

This key is used for the following:
* [[Data Signature|security-concepts#authentication-of-data]]
* [[Message Signature|security-concepts#authentication-of-messages]]

### Shared Authentication Key Pair

By default, the [[User Authentication Key Pair|security-concepts#user-authentication-key-pair]] is used to guarantee authentication. However, as soon as content in the DHT is about to be shared between users this per-user key pair cannot just be used and things become a bit more complicated.

**Read/Write Access**

In case a user grants one or multiple other users with full read/write access, a new *Shared Authentication Key Pair* needs to be created and the shared content re-signed with its private key. Of course, the newly generated key pair must be shared between the users.

**Read-Only Access**

In case a user grants one or multiple other users with read-only access, the creation of a new key pair is not necessary. The reading users can just use the sharers [[User Authentication Public Key|security-concepts#user-authentication-public-key]].

This concept is used for:
* [[Data Authentication|security-concepts#authentication-of-data]] of Shared Folders
* [[Data Authentication|security-concepts#authentication-of-data]] of [[User Profile Tasks|messaging#user-profile-tasks]]

### Authentication of Data

Because *put* and *get* operations in a DHT are public, a major problem in P2P systems is the verification of authorized content access. In order to avoid unconscious (e.g., selection of an already used key) and conscious (e.g., manipulation attacks) network content modifications, such as overwrites or deletes, every accessor's modification permission has to be verified. Hive2Hive uses a mechanism that is referred to as *Content Protection* and is provided by the underlying TomP2P library. 

This mechanism allows a user to sign data objects with her [[User Authentication Private Key|security-concepts#user-authentication-private-key]] when they are put to the DHT the first time. The next time any user tries to modify a data object, the correct [[User Authentication Public Key|security-concepts#user-authentication-public-key]] must be provided. Thus, only users owning the correct key are able to modify the corresponding content.

As long as the DHT location (composed out of [[Location Key|overall-concept#location-keys]], [[Content Key|overall-concept#content-keys]] and [[Domain Key|]]) has not yet been allocated, it can be used.

### Authentication of Messages

All messages that traverse the network are signed beforehand. The signature is done using the [[User Authentication Private Key|security-concepts#user-authentication-private-key]] of the sending user. The receiver verifies the authenticity of the message with the aid of the senders [[User Authentication Public Key|security-concepts#user-authentication-public-key]], which can easily be fetched from the network. Thus, the origin of the message can be verified.

This mechanism does not only apply for communication between *different users*, but also for information flows between *different clients of the same user*.