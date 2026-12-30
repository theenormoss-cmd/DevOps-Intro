# Lab 2 submission

## Inside .git

```console
$ ls -la .git/
total 64
drwxr-xr-x  8 enormoss_cloud enormoss_cloud 4096 Dec 30 10:01 .
drwxr-xr-x  7 enormoss_cloud enormoss_cloud 4096 Dec 30 07:38 ..
-rw-r--r--  1 enormoss_cloud enormoss_cloud   33 Dec 30 10:01 COMMIT_EDITMSG
-rw-r--r--  1 enormoss_cloud enormoss_cloud  235 Dec 23 08:50 FETCH_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   29 Dec 30 07:38 HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   41 Dec 23 08:55 ORIG_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud  535 Dec 22 19:31 config
-rw-r--r--  1 enormoss_cloud enormoss_cloud   73 Dec 20 12:19 description
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 30 10:01 gk
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 hooks
-rw-r--r--  1 enormoss_cloud enormoss_cloud 3267 Dec 30 10:01 index
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 info
drwxr-xr-x  3 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 logs
drwxr-xr-x 56 enormoss_cloud enormoss_cloud 4096 Dec 30 10:01 objects
-rw-r--r--  1 enormoss_cloud enormoss_cloud  112 Dec 20 12:19 packed-refs
drwxr-xr-x  5 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 refs
$ cat .git/HEAD
ref: refs/heads/feature/lab1
$ ls .git/refs/heads/
feature
main
$ ls .git/objects/ | head
00
03
0a
0c
0e
0f
13
14
17
1a
$ find .git/objects -type f | wc -l
62
```
