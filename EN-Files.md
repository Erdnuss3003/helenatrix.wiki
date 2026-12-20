[Home](https://github.com/Erdnuss3003/helenatrix/wiki/Home) · [Deutsch](https://github.com/Erdnuss3003/helenatrix/wiki/DE-Files) · [v0.9.0.4](https://github.com/Erdnuss3003/helenatrix/tree/v0.9.0.4)

# File manager and storage

![File manager and storage](https://raw.githubusercontent.com/Erdnuss3003/helenatrix/5f28649a21b9f933df9b9e30e233ec07faba7776/docs/screenshots/files.png)

1. In Files → Manage storages add a unique stable ID such as firmware, a readable name and a description. The ID is referenced by rules and accounts; the name is shown in the selector.

2. Enter a directory **inside** the container. Use the existing /app/storage, /app/uploads or /app/ftp targets or a dedicated directory below /app/external-storage. Check that the service account can access it. A host path is not a container path.

3. Enable the storage. Read-only prevents writes; overwrite allows replacement on writable storage. A quota of 0 GiB is unlimited by storage policy, not by available disk. Save storages and rules together.

4. Select the destination above Upload. Drop a harmless file or click to select it. Check the name and size after refresh. The web form displays a 1 GB per-file limit; an upstream proxy may impose a lower one.

Before renaming, deleting or changing a path, check scheduled clients and account roots. Back up files, pause writes and verify contents at the new location. Do not assume changing a path moves data.


---

[Ports and HTTPS](https://github.com/Erdnuss3003/helenatrix/wiki/EN-Network) · [Access rules and first transfer](https://github.com/Erdnuss3003/helenatrix/wiki/EN-ACL)
