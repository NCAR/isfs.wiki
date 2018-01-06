Splitting out the nc_server subtree is complicated by the rename of the
nc_server directory to nc-server, so I had to split each separately into their own branches and then
play the changes in one branch on top of the other.

    git subtree split --prefix=src/nc-server -b split-nc-server
    git tag rename-nc-server d336534e96ff1265aba2a527c92369c15fb868db
    git checkout rename-nc-server~1
    git subtree split --prefix=src/nc_server -b split-nc_server
    (cd .. && mkdir nc_server.git && cd nc_server.git && git init --bare)
    git remote add nc_server file:///home/granger/code/nc_server.git
    git push nc_server split-nc_server:master
    git push nc_server split-nc-server
    cd ../
    git clone file:///home/granger/code/nc_server.git
    cd nc_server

The contents of the directory also changed when the directory was renamed,
so I manually applied the difference between the end of the nc_server branch
(HEAD) and the first commit of nc-server branch (d336534e96f), the one which
renamed nc_server.

    git diff HEAD d336534e96f | patch
    git commit -m'Renamed nc_server to nc-server (debian)' .

Then I used cherry-pick to apply the rest of the changes on the nc-server
branch:

    git cherry-pick `git rev-list --reverse d336534e96f..origin/split-nc-server`

The master branch is now a complete history of the nc_server directory from
the isfs repo.  I verified that a recursive diff between the master HEAD of
of the isfs repo and the nc_server repo do not show any differences.

The nc-server objects in the isfs repository history are not so critical to
remove as the large cockpit objects, but there's no reason not to purge them
while purging cockpit.
