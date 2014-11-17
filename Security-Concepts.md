In this section, the most fundamental security concerns and aspects, which are considered in the Hive2Hive project, are presented.

## User Protection

### User Credentials

So as to protect a user in the P2P network, she is required to provide a set of parameters:
* **User ID** - Unique identifier of the user in the network. This parameter is public.
* **User Password** - The password of the user to login. This parameter must be kept secret.
* **User PIN** - A per-password PIN of the user. In case the user password changes, it is required to change as well. This parameter must be kept secret.

In Hive2Hive, the set of these three parameters is referred to the term *user credentials*. The different parameters are required in different applications of the library in order to ensure a user’s privacy.

### User Profile Protection

All information about a user is stored in the [[User Profile|overall-concept#user-profile]]. Hence, it is of utmost importance to protect this profile as it contains all security keys needed by the user.

#### User Profile Encryption

To keep the content of the [[User Profile|overall-concept#user-profile]] private, it gets symmetrically encrypted as soon as it is put into the DHT. The according *AES* encryption key is derived from the user’s password and PIN by means of the *PBKDF2* key derivation function. For that matter, the PIN is used to generate a fixed ‘local’ salt (as opposed to client-server systems where the salt resides beneath the hashed password on the server side). The salting is required to counter attacks that fetch a user profile and try to crack the encryption password by brute-force dictionary attacks. (Because this library is open-sourced, the key derivation function is known to everybody.)

#### User Profile Location

Another improvement in protecting the [[User Profile|overall-concept#user-profile]] from unaithorized access is to hide it in the DHT. It should not be possible for an attacker to download and crack a very specific user profile. Therefore, the profile’s location is derived from a hash, out of a combination of all [[User Credentials|security-concerns#user-credentials]]. Doing it this way prevents a potential attacker to attack a specific user and instead can only fetch profiles of random users. However, the cracking of an encrypted user profile of an unknown user would be very improvident.