The files app provides the cloud filesystem implementation.  It includes general file/folder management, with byte-level read/write access.  It allows any number of filesystems that can be either global or user-private, and run on a number of backend storage drivers, possibly with server-side encryption.  It includes social features including file/folder likes and comments, granular sharing of content via public links or to users or group, and granular statistics (e.g. bandwidth) gathering and limits.

## User Functions

### General Filesystem

Andromeda functions as a hybrid object/traditional storage.  Everything is generally referenced by its object ID, but the traditional folder hierarchy still exists.  Files and folders collectively are often referred to as "items".  The folder hierarchy is defined by all items (other than the root folder) having a "parent".  All items have an optional "description field" and keep track of accessed, created and modified dates. They also keep track of download count and bandwidth usage.   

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

Both files and folders can be shared, either by link, or to specified users or entire groups, or to everyone on the server.  To create a share, user `files sharefile` and `files sharefolder`.  When creating a link-type share, a share ID and key will be returned.  To access the item using the share, add them to the `sid` and `skey` parameters in the request.  The `files shareinfo` function returns the item that you would be accessing with the given `sid` and `skey`.  The `files deleteshare` function deletes a share.

Shares also support a few granular permissions for each.  When creating a share, the following permissions can be set. `read` controls whether a user can read a file or list the folder (default true).  `upload` controls whether a user can overwrite a file or add content to a folder (default false).  `modify` controls whether a user can write to, rename, move, or delete a file or folder (default false).  `social` controls whether a user is allowed to like an item or create comments (default true).  `reshare` controls whether a user can re-share the item with someone else (creating their own share object for it) (default false).  They would be limited to whatever permissions they were originally given.  

The `keepowner` parameter controls whether new content uploaded by a user into a shared folder will be owned by that user (true - default), or the original owner of the folder (false).  Being the owner of the new content means they would be able to access it in perpetuity, create shares for it, etc.  To change this later, owners of a folder can "take ownership" of any content within the folder, using the `files ownfile` and `files ownfolder` functions.  Any permissions of a share can be edited later with `files editshare`. NOTE removing permissions from a share will NOT remove them from any re-shares.  

The `listshares --mine` function lists all shares on all items owned by you.  The `listshares` function without the flag lists all shares that you are a target of (whether by account, group, or everyone).  The `listadopted` function lists all content that you own that is contained in a folder owned by someone else.

Shares can also be set to require a password (`--spassword`), and can be set to expire after a set number of accesses (`--maxaccess`) or after a certain time (`--expires`).

## Administration

### Filesystems

### Global Config

### Stats, Limits, Config
