Ability to specify which files will be synched.

One example:
- I have a Rust project in the dir I wish to sync
- I want to follow the `.gitignore` rules, such that, target dir is not synced
- like that I can work on the same project from multiple machines which would make syncing of target dir not only ineficient but also possibly incompatible if I use different OSs

We could have a local dir `ignore` where FUSE will keep ignored files and other synced files will be accessed via the network or local cache.