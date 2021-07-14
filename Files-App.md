The files app provides the cloud filesystem implementation.  It includes general file/folder management, with byte-level read/write access.  It allows any number of filesystems that can be either global or user-private, and run on a number of backend storage drivers, possibly with server-side encryption.  It includes social features including file/folder likes and comments, granular sharing of content via public links or to users or group, and granular statistics (e.g. bandwidth) gathering and limits.

Note that filesApp file storage has nothing to do with the core's optional data directory.

## User Functions

### General Filesystem

Andromeda functions as a hybrid object/traditional storage.  Everything is generally referenced by its object ID, but the traditional folder hierarchy still exists.  Files and folders collectively are often referred to as "items".  The folder hierarchy is defined by all items (other than the root folder) having a "parent".  All items have an optional "description" field and keep track of accessed, created and modified dates. They also keep track of download count and bandwidth usage.   

The `files getfolder` function lists the contents of a folder. You can specify a folder, or a filesystem to get its root, or nothing to get the root of the user's default filesystem.  The `files fileinfo` function fetches metadata for a file.  If `--details` is used, the metadata will include tags and shares. 

In order to optimize folder-based storages (like a FUSE client), the `files getitembypath` function can be used to fetch files/folders by their traditional path.  The first folder layer in the path is the list of the user's list of filesystems.  E.g. `/myfs/myfolder/myitem.txt` would reference a file called myitem.txt in a folder called myfolder on a filesystem called myfs.

The `files editfilemeta` and `files editfoldermeta` functions edit metadata for files/folder. Right now the only metadata that can be changed is the item's description field.  

The `files upload` function uploads a file into the specified folder.  The `files download` function is used to download files.  This function disables JSON output and will just output the content of the file.  You can also download multiple files in one request by using batch transactions.  This will use "multi-output" mode which will prefix each file output with its 8 byte length, and also output JSON.  E.g. when downloading 2 files you could get `(8 bytes length)(file 1 content)(8 bytes length)(file 2 content)(8 bytes length)(regular json output)`.  The download function supports the traditional byte range HTTP headers in addition to the `fstart` and `flast` parameters.  

The `files writefile` function can overwrite all or part of a file.  It takes a regular file input as the content to write, with an optional starting offset.  The `files ftruncate` function changes a file's size.

Other traditional filesystem functions include `createfolder`, `deletefile`, `deletefolder`, `renamefile`, `renamefolder`, `movefile`, and `movefolder`.  Copy functionality is provided by rename and move using the `--copy bool` parameter.  To copy a file to a new name, use `renamefile --copy` and to copy it to a new location, use `movefile --copy`.

As Andromeda is a REST-like transactional API, there is no concept of file handles or `fopen` or any equivalent.  All writes are done without handles and are committed immediately.  

### Social Features

Items support tracking "likes" by those with access to them.  Use the `files likefile`, `files likefolder` functions.  A user can only like/dislike an item once of course.  Items also can have "comments" made on them.  The `files commentfile`, `files commentfolder`, `files editcomment` and `files deletecomment` functions implement comments.  Likes and comments are not automatically returned in file/folder metadata due to the potentially large number of them.  They can be fetched in smaller chunks using `files getfilelikes`, `files getfolderlikes`, `files getfilecomments` and `files getfoldercomments`.

Note that if you only want the like/dislike count and not the individual objects, this information is returned in the `counters` field of the file/folder object metadata. 

Items also support category tagging.  The `files tagfile`, `files tagfolder` and `files deletetag` implement this.  Tags will be used for future server-side item-searching functionality.  

### Sharing and Permissions

Andromeda's basic permissions model gives every item a single "owner", and gives access to other users by allocating "shares".  A user can access an item if they own it or any of its parents, or if they were shared the item or any of its parents.  Shares therefore always grant cascading access to all items within a folder when the folder itself is shared.  As shared-type filesystems (different meaning! see below) are common between all users that can access it, a shared filesystem with no owner is "global" and also accessible to all users.

Both files and folders can be shared, either by link, or to specified users or entire groups, or to everyone on the server.  To create a share, use `files sharefile` and `files sharefolder`.  When creating a link-type share, a share ID and key will be returned.  To access the item using the share, add them to the `sid` and `skey` parameters in the request.  The `files shareinfo` function returns the item that you would be accessing with the given `sid` and `skey`.  The `files deleteshare` function deletes a share.

Shares also support individualized permissions.  `read` controls whether a user can read a file or list the folder (default true).  `upload` controls whether a user can overwrite a file or add content to a folder (default false).  `modify` controls whether a user can write to, rename, move, or delete a file or folder (default false).  `social` controls whether a user is allowed to like an item or create comments (default true).  `reshare` controls whether a user can re-share the item with someone else (creating their own share object for it) (default false).  They would be limited to whatever permissions they were originally given.  

The `keepowner` parameter controls whether new content uploaded by a user into a shared folder will be owned by that user (true - default), or the original owner of the folder (false).  Being the owner of the new content means they would be able to access it in perpetuity, create shares for it, etc.  To change this later, owners of a folder can "take ownership" of any content within the folder, using the `files ownfile` and `files ownfolder` functions.  Any permissions of a share can be edited later with `files editshare`. NOTE removing permissions from a share will NOT remove them from any re-shares.  

The `listshares --mine` function lists all shares on all items owned by you.  The `listshares` function without the flag lists all shares that you are a target of (whether by account, group, or everyone).  The `listadopted` function lists all content that you own that is contained in a folder owned by someone else.

Shares can also be set to require a password (`--spassword`), and can be set to expire after a set number of accesses (`--maxaccess`) or after a certain time (`--expires`).

### Filesystems

Users can have access to multiple filesystems.  Filesystems can either have an owner, in which case they are private to that user, or have no owner, which makes them accessible to all users.  Only administrators can create a global filesystem (no owner).

Filesystems are logically divided into the implementation and the backend "Storage" driver.  The `files getfilesystems` function lists the filesystems that the user has access to.  The `files getfilesystem` function returns metadata for a filesystem.  The "default" filesystem is the one with no name set (null) and will show up as "Default" in the folder hierarchy.  The `files editfilesystem` function edits a filesystem while `file deletefilesystem` removes a filesystem (and all of its content!).  Use `files createfilesystem` to create a filesystem.  

Filesystem types, their storage driver types, and properties like their crypto chunksize can only be set at creation time, and never changed.  FIlesystems can be set read-only via the `--readonly` flag, which can be changed at any time.  The filesystem's name can also be changed at any time with `--name`.  

#### High-level Filesystem Types

Filesystem implementation types (`--fstype`) are `native`, `nativecrypt`, and `shared`.  

* `Native` is the standard Andromeda filesystem type.  It uses the underlying storage only as a flat object storage, and all metadata including file names, folder structure, etc. is kept only in the database.  The database is the "authoritative" record of the filesystem, and Andromeda is the logical owner of all content - the storage starts empty and is "dedicated" to Andromeda.  This system is fast and simple as it does not have to sync with the underlying storage for every request, but content will only be accessible through Andromeda.
* `NativeCrypt` implements an encryption layer on top of the regular `Native` type.  This is designed for use cases where an external storage (e.g. an FTP server) is not trusted.  Andromeda uses a single master key for the entire filesystem and stores it plainly in the database, so it does not protect from any attacks relating to the Andromeda server itself.  The encryption uses libsodium's XCHACHA20POLY1305_IETF authenticated encryption, which slightly increases the size of files.  Files are divided into chunks, the size of which is configurable (only at FS creation time) from 4K to 1M, defaulting to the globally configured chunk size, which itself defaults to 128K.  Chunks are encrypted and signed with the file's ID and block number, and have 40 bytes of overhead.  Bigger chunks are potentially faster for sequential operations but slower for small/random operations. 
* `Shared` filesystems are used by Andromeda as a regular filesystem whose content is accessible outside Andromeda.  In this case the file names and etc folder structure are present on the storage and the database acts only as a way to map this information to objects.  The underlying storage is considered the authoritative record and all operations will require Andromeda to re-sync with the storage.  The intended use case for this is for making pre-existing content accessible through Andromeda - Andromeda "shares" the content with the external world.  A Shared storage does not delete its content when removed (native does!).  Despite its name, this should not be used as a way to make a filesystem shared in terms of among users. The better way to do that would be to create a `--everyone` share for a native filesystem.  

#### Filesystem Storage Drivers

The filesystem also requires an underlying storage driver for actually storing the content.  This is specified with the `--sttype` flag, and various options specific to the driver selected.  The currently supported drivers are Local, FTP, S3, SFTP, and SMB.  Each come with their own caveats.

* Local storage, of course, can only be added by administrators.
* SMB supports all functions but requires the PHP SMB (php-libsmbclient) extension.
* SFTP supports all functions via phpseclib. It supports password or private key authentication.  It also keeps track of the server's key after the first connection.  If the host key changes, Andromeda will refuse to connect.  The `--resethost` parameter can be used to reset it, and the FS metadata will show the host key.
* FTP requires the PHP FTP extension.  FTP also does not support file copy or random file writing or truncating.  It DOES support file appending, so writes to the offset equal to a file's size (or ones that overwrite the whole file) do work.
* S3 supports any S3-compatible storage, not just Amazon.  The major limitation with S3 is that objects are immutable.  Files cannot be written to or appended.  Since it's an object storage and doesn't support folders, Shared-type filesystems combined with S3 cannot use folders (native can). S3 also takes an import_chunksize parameter (defaults to the global RW size) which determines the size of the read/write chunks used for importing files (not much reason to change this).

As the external storages can all store external authentication credentials in the database, the `--fieldcrypt` param allows encrypting these credentials in the database using the [Account encryption service](https://github.com/lightray22/andromeda-server/wiki/Accounts-App#account-cryptography).  FTP/SMB/SFTP use it for username/password while S3 uses it for accesskey/secretkey.  SFTP also uses it for the private key and private key password.  This will only work if your account has encryption enabled.  This will also prevent sharing any content out of the storage to other users (or via link), since they won't have the key to read the authentication information.

## Administration

### Global Config

The `files getconfig` and `files setconfig` function are used to get/set global files config.

### Stats, Limits, Config
