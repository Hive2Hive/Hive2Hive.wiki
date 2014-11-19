The *file management* encapsulates the following operations:

* [[Add|file-management#add]]
  * [[Adding a File|file-management#adding-a-file]]
  * [[Adding a Folder|file-management#adding-a-folder]]
* [[Modify|file-management#modify]]
* [[Recover|file-management#recover]]
* [[Delete|file-management#delete]]
  * [[Deleting a File|file-management#deleting-a-file]]
  * [[Deleting a Folder|file-management#deleting-a-folder]]
* [[Move|file-management#move]]
* [[Share|file-management#share]]
  * [[Access Permissions|file-management#access-permissions]]
* [[Unshare|file-management]]

These operations become available for users that have successfully [[logged in|user-management#login]] to the network.

***

## Add

With Hive2Hive, files and folders can be *added* to the network. This means that they get stored in the DHT.

### Adding a File

The process for adding a file includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[File Index|overall-concept#file-index]] is added to the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
2. A new [[File Encryption Key Pair|security-concepts#file-encryption-key-pair]] is created.
3. The file is split up into multiple [[File Chunks|overall-concept#file-chunk]].
  1. Each file chunk is encrypted with the created [[File Encryption Public Key|security-concepts#file-encryption-public-key]].
  2. For each file chunk, a random [[Location Key|overall-concept#location-keys]] is created.
  3. Each file chunk is put to the DHT using its particular location key.
4. A new [[Meta File|overall-concept#meta-file]] is created.
  1. The created *File Encryption Public Key* is added to this meta file.
  2. All created location keys for the file chunks are added to this meta file.
  3. The meta file is put to the DHT.
5. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the file.

### Adding a Folder

Adding a folder is easier than adding a file, because a folder does *not* require a [[Meta File|overall-concept#meta-file]] or [[File Chunks|overall-concept#file-chunk]].

The process for adding a folder includes the following steps:

1. The file size (configurable) is validated.
2. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[Folder Index|overall-concept#folder-index]] is added to the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the folder.

## Modify

Hive2Hive supports file versioning, meaning that multiple [[File Versions|overall-concept#file-version]] of a file can be stored in the network. Once a file is [[added|user-management#add]] to the network, it can be *modified* according to the file modifications on the local disk. Such modifications can only be made to files, because folders don't have a version history.

The modify process includes the following steps:

1. The file size (configurable) is validated.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
3. The modified file is split up into multiple, new [[File Chunks|overall-concept#file-chunk]].
  1. Each new file chunk is encrypted with the [[File Encryption Public Key|security-concepts#file-encryption-public-key]] that resides in the meta file.
   2. For each new file chunk, a random [[Location Key|overall-concept#location-keys]] is created.
   3. Each new file chunk is put to the DHT using its particular location key.
   4. All created location keys for the file chunks are added to this meta file.
4. The meta file is put back to the DHT.
5. In the [[File Index|overall-concept#file-index]], the modified file's [[MD5 Version Hash|overall-concept#md5-version-hash]] is updated.
6. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the file.

For files that are stored to the DHT, the *maximum number of versions* and the *maximum number of bytes* can be configured. Together, these two values are used to determine the amount of space a file, with all its versions, can fill. In case this space is used up, old [[File Versions|overall-concept#file-version]] are removed from the [[Meta File|overall-concept#meta-file]] and the DHT.

## Recover

Hive2Hive supports file versioning, meaning that multiple [[File Versions|overall-concept#file-version]] of a file can be stored in the network. Once a file has been [[modified|user-management#modify]], it can be *recovered*, meaning that an older file version is fetched from the network. Such modifications can only be made to files, because folders don't have a version history.

Recovering an old file version does not overwrite the newest version on the local disk, but creates a new file with a predefined suffix to indicate that it is a recovered file.

Files that have previously been [[deleted|file-management#delete]] cannot be recovered, because the deletion operation includes all file versions.

The recover process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] us fetched from the DHT.
  1. The file's [[File Index|overall-concept#file-index]] in looked up in the [[File Tree|overall-concept#file-tree]].
  2. The [[Location Key|overall-concept#location-keys]] for the [[Meta File|overall-concept#meta-file]] is taken from this [[File Index|overall-concept#file-index]].
  3. The user profile is put back to the DHT.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
  1. All [[File Chunks|overall-concept#file-chunk]] of the recovered [[File Version|overall-concept#file-version]] are fetched from the DHT.
  2. The meta file is put back to the DHT.
3. The recovered file version is resembled from its [[File Chunks|overall-concept#file-chunk]].
4. A new name is created for the recovered file.
5. The recovered file version is [[added|file-management#add]] to the DHT, using the created name.

## Delete

Files and folders that have been [[added|file-management#add]] to the network can also be *deleted* from the network. This means that they get removed from the DHT. This deletion operation includes all [[File Versions|overall-concept#file-version]] of a file and is irreversible.

### Deleting a File

The process for deleting a file includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[File Index|overall-concept#file-index]] is removed from the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
  1. For each [[File Version|overall-concept#file-version]], all [[File Chunks|overall-concept#file-chunk]] are removed from the DHT.
  2. The meta file is removed from the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that had access to the file.

### Deleting a Folder

Deleting a folder is easier than deleting a file, because a folder does *not* require a [[Meta File|overall-concept#meta-file]] or [[File Chunks|overall-concept#file-chunk]].

The process for deleting a folder includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[Folder Index|overall-concept#folder-index]] is removed from the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that had access to the folder.

## Move

On a local disk, files and folders can be *moved* from one parent folder to another. This means that the [[File Tree|overall-concept#file-tree]] indices in the [[User Profile|overall-concept#user-profile]] need to be updated. With this, it is not required to undertake actual file movements in the DHT.

This operation is the same for files and folders.

The move process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. In the [[File Tree|overall-concept#file-tree]], move the [[File Index|overall-concept#file-index]] or [[Folder Index|overall-concept#folder-index]] to the new parent folder index.
  2. Put the user profile back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to [[User Clients|p2p-concepts#user-client]] that:
  * had access to the old location and have access to the new location.
  * had access to the old location, but don't have access to the new location. ([[Deletion|file-management#delete]] request.)
  * didn't have access to the old location, but have access to the new location. ([[Addition|file-management#add]] request.)

## Share

The *file management* encapsulates the following operations:

* [[Add|file-management#add]]
  * [[Adding a File|file-management#adding-a-file]]
  * [[Adding a Folder|file-management#adding-a-folder]]
* [[Modify|file-management#modify]]
* [[Recover|file-management#recover]]
* [[Delete|file-management#delete]]
  * [[Deleting a File|file-management#deleting-a-file]]
  * [[Deleting a Folder|file-management#deleting-a-folder]]
* [[Move|file-management#move]]
* [[Share|file-management#share]]
  * [[Access Permissions|file-management#access-permissions]]
* [[Unshare|file-management]]

These operations become available for users that have successfully [[logged in|user-management#login]] to the network.

***

## Add

With Hive2Hive, files and folders can be *added* to the network. This means that they get stored in the DHT.

### Adding a File

The process for adding a file includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[File Index|overall-concept#file-index]] is added to the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
2. A new [[File Encryption Key Pair|security-concepts#file-encryption-key-pair]] is created.
3. The file is split up into multiple [[File Chunks|overall-concept#file-chunk]].
  1. Each file chunk is encrypted with the created [[File Encryption Public Key|security-concepts#file-encryption-public-key]].
  2. For each file chunk, a random [[Location Key|overall-concept#location-keys]] is created.
  3. Each file chunk is put to the DHT using its particular location key.
4. A new [[Meta File|overall-concept#meta-file]] is created.
  1. The created *File Encryption Public Key* is added to this meta file.
  2. All created location keys for the file chunks are added to this meta file.
  3. The meta file is put to the DHT.
5. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the file.

### Adding a Folder

Adding a folder is easier than adding a file, because a folder does *not* require a [[Meta File|overall-concept#meta-file]] or [[File Chunks|overall-concept#file-chunk]].

The process for adding a folder includes the following steps:

1. The file size (configurable) is validated.
2. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[Folder Index|overall-concept#folder-index]] is added to the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the folder.

## Modify

Hive2Hive supports file versioning, meaning that multiple [[File Versions|overall-concept#file-version]] of a file can be stored in the network. Once a file is [[added|user-management#add]] to the network, it can be *modified* according to the file modifications on the local disk. Such modifications can only be made to files, because folders don't have a version history.

The modify process includes the following steps:

1. The file size (configurable) is validated.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
3. The modified file is split up into multiple, new [[File Chunks|overall-concept#file-chunk]].
  1. Each new file chunk is encrypted with the [[File Encryption Public Key|security-concepts#file-encryption-public-key]] that resides in the meta file.
   2. For each new file chunk, a random [[Location Key|overall-concept#location-keys]] is created.
   3. Each new file chunk is put to the DHT using its particular location key.
   4. All created location keys for the file chunks are added to this meta file.
4. The meta file is put back to the DHT.
5. In the [[File Index|overall-concept#file-index]], the modified file's [[MD5 Version Hash|overall-concept#md5-version-hash]] is updated.
6. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that have access to the file.

For files that are stored to the DHT, the *maximum number of versions* and the *maximum number of bytes* can be configured. Together, these two values are used to determine the amount of space a file, with all its versions, can fill. In case this space is used up, old [[File Versions|overall-concept#file-version]] are removed from the [[Meta File|overall-concept#meta-file]] and the DHT.

## Recover

Hive2Hive supports file versioning, meaning that multiple [[File Versions|overall-concept#file-version]] of a file can be stored in the network. Once a file has been [[modified|user-management#modify]], it can be *recovered*, meaning that an older file version is fetched from the network. Such modifications can only be made to files, because folders don't have a version history.

Recovering an old file version does not overwrite the newest version on the local disk, but creates a new file with a predefined suffix to indicate that it is a recovered file.

Files that have previously been [[deleted|file-management#delete]] cannot be recovered, because the deletion operation includes all file versions.

The recover process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] us fetched from the DHT.
  1. The file's [[File Index|overall-concept#file-index]] in looked up in the [[File Tree|overall-concept#file-tree]].
  2. The [[Location Key|overall-concept#location-keys]] for the [[Meta File|overall-concept#meta-file]] is taken from this [[File Index|overall-concept#file-index]].
  3. The user profile is put back to the DHT.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
  1. All [[File Chunks|overall-concept#file-chunk]] of the recovered [[File Version|overall-concept#file-version]] are fetched from the DHT.
  2. The meta file is put back to the DHT.
3. The recovered file version is resembled from its [[File Chunks|overall-concept#file-chunk]].
4. A new name is created for the recovered file.
5. The recovered file version is [[added|file-management#add]] to the DHT, using the created name.

## Delete

Files and folders that have been [[added|file-management#add]] to the network can also be *deleted* from the network. This means that they get removed from the DHT. This deletion operation includes all [[File Versions|overall-concept#file-version]] of a file and is irreversible.

### Deleting a File

The process for deleting a file includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[File Index|overall-concept#file-index]] is removed from the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
2. The [[Meta File|overall-concept#meta-file]] is fetched from the DHT.
  1. For each [[File Version|overall-concept#file-version]], all [[File Chunks|overall-concept#file-chunk]] are removed from the DHT.
  2. The meta file is removed from the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that had access to the file.

### Deleting a Folder

Deleting a folder is easier than deleting a file, because a folder does *not* require a [[Meta File|overall-concept#meta-file]] or [[File Chunks|overall-concept#file-chunk]].

The process for deleting a folder includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The [[Folder Index|overall-concept#folder-index]] is removed from the [[File Tree|overall-concept#file-tree]] in the user profile.
  2. The user profile is put back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to all [[User Clients|p2p-concepts#user-client]] that had access to the folder.

## Move

On a local disk, files and folders can be *moved* from one parent folder to another. This means that the [[File Tree|overall-concept#file-tree]] indices in the [[User Profile|overall-concept#user-profile]] need to be updated. With this, it is not required to undertake actual file movements in the DHT.

This operation is the same for files and folders.

The move process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. In the [[File Tree|overall-concept#file-tree]], move the [[File Index|overall-concept#file-index]] or [[Folder Index|overall-concept#folder-index]] to the new parent folder index.
  2. Put the user profile back to the DHT.
3. A [[Notification|messaging#notifications]] is sent to [[User Clients|p2p-concepts#user-client]] that:
  * had access to the old location and have access to the new location.
  * had access to the old location, but don't have access to the new location. ([[Deletion|file-management#delete]] request.)
  * didn't have access to the old location, but have access to the new location. ([[Addition|file-management#add]] request.)

## Share

Folders that have been [[added|file-management#add]] to the network can be *shared* with other users. Only whole folders can be shared. The sharing includes all [[File Versions|overall-concept#file-version]] of the files in the shared folder. Subfolders of an already shared folder cannot be shared again.

Hive2Hive supports different [[Access Permissions|file-management#access-permissions]] when sharing folders.

The share process includes the following steps:

1. The [[User Profile|overall-concept#user-profile]] is fetched from the DHT.
  1. The sharing is validated by parsing the [[File Tree|overall-concept#file-tree]] for already shared parent- or subfolders.
  2. A new [[Shared Authentication Key Pair|security-concepts#shared-authentication-key-pair]] is created.
  3. For the [[Meta File|overall-concept#meta-file]], replace the [[User Authentication Key Pair|security-concepts#shared-authentication-key-pair]] with the created, shared key pair.
  4. For all [[File Version|overall-concept#file-version]], replace the [[User Authentication Key Pair|security-concepts#shared-authentication-key-pair]] with the created, shared key pair, for all [[File Chunks|overall-concept#file-chunk]].
  5. In the [[Folder Index|overall-concept#folder-index]], add the new sharers to the [[Sharer List|overall-concept#sharer-list]].
  6. Put the user profile back to the DHT.
2. A [[Notification|messaging#notifications]] is sent to [[User Clients|p2p-concepts#user-client]] that:
  * had already access to the shared folder. (Update of [[Sharer List|overall-concept#sharer-list]].)
  * are new to the shared folder. ([[Addition|file-management#add]] request.)

### Access Permissions

Hive2Hive supports the distribution of different [[Access Permissions|file-management#access-permissions]] to various users when [[sharing|file-management#share]] folders.

**Read/Write Access**

This access permission allows a user to read from and write to ([[modify|file-management#modify]]) the files in a shared folder. Furthermore, it grants the right to invite or kick other users.

So as to be able to *write* to files, the [[Shared Authentication Key Pair|security-concepts#shared-authentication-key-pair]] is shared.

**Read-Only Access**

This access permission allows a user only to read from the files in a shared folder.

## Unshare

Folders that have been [[shared|file-management#share]] with other users can also be *unshared*. Only whole folders can be unshared. The unsharing includes all [[File Versions|overall-concept#file-version]] of the files in the unshared folder.

This operation has not yet been implemented, but would comprise the following steps: