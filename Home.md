![Hive2Hive Logo](http://hive2hive.com/wp-content/uploads/2014/11/github-wiki-logo1.png)

## What is Hive2Hive?

**Hive2Hive** is an open-source library, written in Java, for secure, distributed, P2P-based file synchronization and sharing. It is built on top of [TomP2P](https://github.com/tomp2p/TomP2P), an advanced, high-performance DHT for multi-key-value pairs. The Hive2Hive project is licensed under the [MIT License](http://opensource.org/licenses/MIT) and any contribution is welcome.

**Problems of common sync and sharing services**

Although many well-known synchronization and sharing services exist, most of them base on centralized client-server approaches and thus store all user data in large external data centers. Regrettably, such private data is often not encrypted and just stored as clear text. This revokes the user’s control over her data because she cannot check who else might have access to it. In addition, such centralized systems suffer from the single-point-of-failure property and hence are vulnerable to targeted attacks. Furthermore, users are bound to such services’ respective pricing and terms of service.

**Hive2Hive is the solution!**

The Hive2Hive library addresses these issues by providing a **free** and **open-sourced**, **distributed** and **scalable** solution that focuses on maximum **security** and **privacy** of both users and data. It supports the whole feature set known from similar centralized approaches, such as *Dropbox*, *OneDrive* or *Google Drive*, all packed in a **clean, simple API**.

There are many simple ways to improve this experience even more.

[[Start to contribute now!|Contribution]]

## Features

Hive2Hive offers the same basic functionality known from popular synchronization services. (e.g., *Dropbox*)
On top of that, the library includes additional features such as security and versioning.

* File Synchronization
* File Sharing (including user permissions (*write*, *read-only*))
* File Versioning (including conflict detection)
* File Watchdog / Change Detection (automated, configurable)
* Security (configurable, [see more](http://hive2hive.com/security-aspects/))
  * Encryption of files
  * Encryption of messages
  * Authenticity of data and messages
* Users can use multiple clients *(simulatenously)*
* Multiple users can use the same machine *(simultaneously)*

## Advantages

Using the Hive2Hive library is very simple and has several advantages.

* P2P Decentralization
  * Scalability
  * Heterogeneity
  * Reliability & Fault-Tolerance
* no file size limits (configurable)
* platform independent (JVM)
* headless deployment possible<sup>*</sup> (e.g., on a [Raspberry Pi](http://www.raspberrypi.org/))  
* free & open-source
* generously configurable & customizable
* highly extendable
* detailed documentation

<sup>*</sup> Try our console-based [`org.hive2hive.client`](https://github.com/Hive2Hive/Hive2Hive/tree/master/org.hive2hive.client) by just executing the library `.jar`.