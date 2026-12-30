# Lab 2 submission

## Inside .git

```console
$ ls -la .git/
total 64
drwxr-xr-x  8 enormoss_cloud enormoss_cloud 4096 Dec 30 14:42 .
drwxr-xr-x  8 enormoss_cloud enormoss_cloud 4096 Dec 30 11:17 ..
-rw-r--r--  1 enormoss_cloud enormoss_cloud   43 Dec 30 11:08 COMMIT_EDITMSG
-rw-r--r--  1 enormoss_cloud enormoss_cloud  235 Dec 23 08:50 FETCH_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   29 Dec 30 11:17 HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud   41 Dec 23 08:55 ORIG_HEAD
-rw-r--r--  1 enormoss_cloud enormoss_cloud  642 Dec 30 11:08 config
-rw-r--r--  1 enormoss_cloud enormoss_cloud   73 Dec 20 12:19 description
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 30 14:42 gk
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 hooks
-rw-r--r--  1 enormoss_cloud enormoss_cloud 3307 Dec 30 14:42 index
drwxr-xr-x  2 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 info
drwxr-xr-x  3 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 logs
drwxr-xr-x 58 enormoss_cloud enormoss_cloud 4096 Dec 30 11:08 objects
-rw-r--r--  1 enormoss_cloud enormoss_cloud  112 Dec 20 12:19 packed-refs
drwxr-xr-x  5 enormoss_cloud enormoss_cloud 4096 Dec 20 12:19 refs
$ cat .git/HEAD
ref: refs/heads/feature/lab2
$ ls .git/refs/heads/
feature  main
$ ls .git/objects/ | head
00
03
0a
0c
0e
0f
13
14
15
17
$ find .git/objects -type f | wc -l
65
```

.git is where Git keeps the whole repository. HEAD contains ref: refs/heads/feature/lab2, so it points to the branch I'm on, and refs/heads/ holds one file per branch (main and the feature folder). objects/ has two-character folders named after the first characters of each object's hash, and I have 62 loose objects, each storing a commit, tree or blob. config holds repo settings such as the remote URL, and logs records how branch pointers moved.
