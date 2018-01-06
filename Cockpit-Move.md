# Split subtree

Cockpit does not have any directory renames, so it is a simpler subtree than
nc-server.  However, in order to keep `src/java` in the hierarchy for the
final cockpit repo, it will have to be subtree added into a new cockpit repo
in the right subdirectory.

    cd isfs
    git subtree split --prefix=src/java -b cockpit
    cd ..
    mkdir cockpit
    cd cockpit
    git init
    cd ../isfs
    git remote add cockpit file:///home/granger/code/cockpit
    git push cockpit cockpit:cockpit

There needed to be at least one commit in the repo before the push would
work, so I copied the cockpit start script from `isfs/scripts` and added
that.

    cd ../cockpit
    cp ../isfs/scripts/cockpit .
    git add cockpit
    git commit
    git subtree add --prefix=java cockpit

Created a public cockpit repo on github, then verified that the cockpit
repo java and deploy directories matched what was in HEAD in the ISFS repo,
and finally pushed the cockpit repo to github:

    diff --recursive ../isfs/src/java java
    diff --recursive ../isfs/src/java/edu/ucar/nidas/apps/cockpit/deploy deploy
    ls deploy/
    git remote add origin git@github.com:ncareol/cockpit.git
    git status
    git log
    git push -u origin master

# Rewrite the history

Now all the history and space for cockpit and nc_server are still in the
isfs repo.  I'm using these references to purge the history:

 * [[https://help.github.com/articles/removing-sensitive-data-from-a-repository/]]
 * [[https://dalibornasevic.com/posts/2-permanently-remove-files-and-folders-from-git-repo]]
 * [[https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History#_removing_file_every_commit]]

I performed the following steps as a test, where the `isfs-github` clone
represented the isfs repository on `github` which would eventually be
rewritten.

I cloned **isfs-github** from github, then cloned **isfs-me** and **isfs-them** from the
local repo, using `--mirror` to get `--bare` and all refs.

    git clone --mirror git@github.com:ncareol/isfs.git isfs-github
    git clone --mirror file:///home/granger/code/isfs-github isfs-me
    git clone file:///home/granger/code/isfs-github isfs-them

Here's the disk space before any changes:

    [granger@piglet code]$ du -shc isfs-*
    190M    isfs-github
    190M    isfs-me
    307M    isfs-them
    1.1G    total

Do as suggested by the github reference:

    cd isfs-me
    git filter-branch --force --index-filter 'git rm -r --cached --ignore-unmatch src/java'  --prune-empty --tag-name-filter cat -- --all

Then update the origin, which in this test case is isfs-github.  The github article suggested `git push origin --force --all`, but that causes an
error that `--all` is incompatible with `--mirror`.  Apparently `--mirror` sets a config setting on the repo:

    [granger@piglet isfs-me]$ git config --list | grep mirror
    remote.origin.mirror=true

And that makes `--all` unnecessary.  The `--force` does not seem to make any
difference.  Likewise for the `--tags` command, since `--mirror` apparently
implies `--tags`.

    git push origin --force --all
    git push origin --force --tags

In the end all I needed was this:

    git push origin

# Update local repos

No change in the disk space.  I note that isfs-them is 100MB larger than the
others because it is a checkout rather than just a bare mirror.

    git clone file:///home/granger/code/isfs-github isfs-clone-after-filter

The cloned-after-filter repo is much smaller because it does not grab the
unreferenced objects.

    [granger@piglet code]$ du -shc isfs-*
    1.4M    isfs-clone-after-filter
    190M    isfs-github
    192M    isfs-me
    307M    isfs-them
    1.1G    total

Fetch the upstream commits (the ones from isfs-github) into the local repo, with the forced updates of the rewritten `origin/master` history and tags, but do not merge them:

    cd isfs-them
    [granger@piglet isfs-them]$ git fetch
    remote: Counting objects: 1698, done.
    remote: Compressing objects: 100% (669/669), done.
    remote: Total 1698 (delta 971), reused 1698 (delta 971)
    Receiving objects: 100% (1698/1698), 396.25 KiB | 19.81 MiB/s, done.
    Resolving deltas: 100% (971/971), done.
    From file:///home/granger/code/isfs-github
     + bf3df55...c44d246 master                -> origin/master  (forced update)
     + 0d09677...c7c5c4a cockpit-overhaul-2016 -> origin/cockpit-overhaul-2016  (forced update)

    [granger@piglet isfs-them]$ git status
    On branch master
    Your branch and 'origin/master' have diverged,
    and have 815 and 256 different commits each, respectively.
      (use "git pull" to merge the remote branch into yours)

    nothing to commit, working tree clean

`git pull` does not work in the isfs-them repo:

    [granger@piglet isfs-them]$ git pull
    fatal: refusing to merge unrelated histories

Clearly objects have been rewritten, since the "same" commit at the head of
origin/master and master have different hashes but the same commit message:

    [granger@piglet isfs-them]$ git log -n 1 origin/master
    commit c44d2460973c1e02cf39efe5fbcc04e34e6db4bc
    Author: Gary Granger <granger@ucar.edu>
    Date:   Tue Jan 2 15:39:37 2018 -0700

	allow some isfs_env.sh settings to be overridden with a host-specific
	isfs_env_<host>.sh file

    [granger@piglet isfs-them]$ git log -n 1 master
    commit bf3df55765a715ad6aa9fad8bbc81d84f652a07a
    Author: Gary Granger <granger@ucar.edu>
    Date:   Tue Jan 2 15:39:37 2018 -0700

	allow some isfs_env.sh settings to be overridden with a host-specific
	isfs_env_<host>.sh file

So switch to the new master by moving the old one out of the way:

    [granger@piglet isfs-them]$ git branch --move master master-old
    [granger@piglet isfs-them]$ git checkout master
    Branch master set up to track remote branch master from origin.
    Switched to a new branch 'master'

Now the refs match:

    [granger@piglet isfs-them]$ git log -n 1 origin/master 
    commit c44d2460973c1e02cf39efe5fbcc04e34e6db4bc (HEAD -> master, origin/master, origin/HEAD)
    Author: Gary Granger <granger@ucar.edu>
    Date:   Tue Jan 2 15:39:37 2018 -0700

	allow some isfs_env.sh settings to be overridden with a host-specific
	isfs_env_<host>.sh file
    [granger@piglet isfs-them]$ git log -n 1 master 
    commit c44d2460973c1e02cf39efe5fbcc04e34e6db4bc (HEAD -> master, origin/master, origin/HEAD)
    Author: Gary Granger <granger@ucar.edu>
    Date:   Tue Jan 2 15:39:37 2018 -0700

	allow some isfs_env.sh settings to be overridden with a host-specific
	isfs_env_<host>.sh file

To purge the local isfs-them repo, we must delete the old master:

    git branch -D master-old

`git gc --prune=now` still has no effect on disk space.  isfs-them is 100MB
less now because 'src/java' is no longer checked out.  The github page
suggests the commands below, after waiting some time to make sure the
filter-branch had no unintended consquences:

    git for-each-ref --format='delete %(refname)' refs/original | git update-ref --stdin
    git reflog expire --expire=now --all
    git gc --prune=now

The first command does nothing, because refs/original does not exist in
isfs-them, only in isfs-me, so they must be something filter-branch created.

    [granger@piglet isfs-me]$ cat refs/original/refs/heads/master 
    bf3df55765a715ad6aa9fad8bbc81d84f652a07a

That makes sense, since the hash above matches the master-old branch in
isfs-them.  So in the isfs-me repository, it is necessary to delete those
refs so the objects on those branches become unreferenced and unreachable.

    [granger@piglet isfs-me]$ cd ../isfs-them
    [granger@piglet isfs-them]$ git reflog expire --expire=now --all
    [granger@piglet isfs-them]$ git reflog show
    [granger@piglet isfs-them]$ git gc --prune=now 
    Counting objects: 2509, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (1094/1094), done.
    Writing objects: 100% (2509/2509), done.
    Total 2509 (delta 1353), reused 2492 (delta 1349)
    [granger@piglet isfs-them]$ cd ..
    [granger@piglet code]$ du -shc isfs-*
    1.4M    isfs-clone-after-filter
    400M    isfs-docs
    190M    isfs-github
    192M    isfs-me
    125M    isfs-them
    908M    total

That didn't help as much as cloning a fresh copy.  I think tag v1.1 in
isfs-them repo was the old tag, I have to update it:

    [granger@piglet isfs-them]$ git fetch --tags
    remote: Counting objects: 1, done.
    remote: Total 1 (delta 0), reused 1 (delta 0)
    Unpacking objects: 100% (1/1), done.
    From file:///home/granger/code/isfs-github
     t [tag update]      v1.1       -> v1.1

That does it:

    [granger@piglet isfs-them]$ git gc --prune=now
    Counting objects: 1698, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (666/666), done.
    Writing objects: 100% (1698/1698), done.
    Total 1698 (delta 974), reused 1690 (delta 974)
    [granger@piglet isfs-them]$ cd ..

    [granger@piglet code]$ du -shc isfs-*
    1.4M    isfs-clone-after-filter
    190M    isfs-github
    192M    isfs-me
    1.4M    isfs-them
    784M    total

I don't know how to make sure objects are purged at github, but that doesn't
really affect us, since those objects will never be pulled, and we're not
concerned about exposing them.  I assume github garbage collects them
eventually.
