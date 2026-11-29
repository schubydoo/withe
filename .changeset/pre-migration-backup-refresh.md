---
default: patch
---
Refresh the pre-migration backup on every start. SQLite's `VACUUM INTO` refuses to overwrite an existing file, so after the first start the supervisor logged "could not back up before migrating: output file already exists" and kept the first backup forever, and every later migration ran without a fresh copy. The supervisor now writes the copy under a temporary name and renames it over the old backup, so the old backup stays in place until the new one is complete.
