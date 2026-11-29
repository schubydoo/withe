---
default: patch
---
Refresh the pre-migration backup on every start. SQLite's `VACUUM INTO` refuses to overwrite an existing file. After the first start, the supervisor logged "could not back up before migrating: output file already exists" and kept the first backup forever. Every later migration ran without a fresh copy. The supervisor now writes the copy under a temporary name, syncs it to disk, and renames it over the old backup. The old backup stays in place until the new one is on disk.
