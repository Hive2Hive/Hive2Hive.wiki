![Hive2Hive Logo](http://hive2hive.com/wp-content/uploads/2014/11/github-wiki-logo1.png)

## What is Hive2Hive?

**Hive2Hive** is an open-source library, written in Java, for secure, distributed, P2P-based file synchronization and sharing. It is built on top of [TomP2P](https://github.com/tomp2p/TomP2P), an advanced, high-performance DHT for multi-key-value pairs. The Hive2Hive project is licensed under the [MIT License](http://opensource.org/licenses/MIT) and any contribution is welcome.

### Problems of Common Sync and Sharing Services

Although many well-known synchronization and sharing services exist, most of them exhibit the following drawbacks:
* centralized client-server approaches, data resides in large, external data centers
  * single-point-of-failure, vulnerable to targeted attacks
  * often not scalable
* private data is not encrypted
* user control is revoked, no control over who has access to the private data
* user is bound to the respective pricing and terms of service
* no version control, no conflict management

### Hive2Hive is the Solution!

The Hive2Hive library addresses these issues by providing a **free** and **open-sourced**, **distributed** and **scalable** solution that focuses on maximum **security** and **privacy** of both users and data. Aside of this, it supports the whole feature set known from similar centralized approaches, such as *Dropbox*, *OneDrive* or *Google Drive*, and adds functionality for file **versioning** and **conflict management**. All packed in a **clean, simple API**.

There are many simple ways to improve this experience even more.

[[Start to contribute now!|Contribution]]

Learn more about [[How To Use|how-to-use]] and [[How It Works|how-it-works]].

## Features

Hive2Hive offers the same basic functionality known from popular synchronization services (e.g., *Dropbox*).
On top of that, the library includes additional features such as security and versioning.

* File Synchronization
* File Sharing and Access Permissions *(read/write and read-only)*
* File Versioning and Conflict Management
* File Watchdog / Change Detection *(automated, configurable)*
* [[Security|security-concepts]] *(configurable)*
  * [[Encryption|security-concepts#encryption]] of files and messages
  * [[Authentication|security-concepts#authentication]] of data and messages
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