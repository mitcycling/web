# Deployment

cycling.mit.edu is hosted in an Athena locker from `/mit/cycling-club/web_scripts`.
The site is deployed from a git remote accessed via SSH at `kerb@athena.dialup.mit.edu:/mit/cycling-club/website.git` with the following `post-receive` hook:

```
#!/bin/sh
GITDIR=/mit/cycling-club/website.git
WWWDIR=/mit/cycling-club/web_scripts
rm -rf $WWWDIR/*
git --work-tree=${WWWDIR} --git-dir=${GITDIR} checkout -f main
```

The Athena filesystem can only be accessed interactively, which requires that the web officer manually `git push` the latest build of the site to the hosting server.

## First-time setup

Before you publish the site the first time, you need to clone the history from the Athena remote:

```
PUBLISHDIR=/path/to/publish/dir # where you keep your local copy of the built website
git clone kerb@athena.dialup.mit.edu:/mit/cycling-club/website.git $PUBLISHDIR # requires authentication
```

## Subsequent updates

On publishing updates to the site, first synchronize with the remote and then follow the steps to build the Hugo site with good hygiene from within the repo

```
cd $PUBLISHDIR
git pull # requires authentication
cd $REPODIR
rm -rf $PUBLISHDIR/*
hugo --minify --baseURL="https://cycling.mit.edu" --destination=$PUBLISHDIR
cd $PUBLISHDIR
git add .
git commit -m 'message'
git push # requires authentication
```

This workflow differs from the `deploy.sh` script for Github pages hosts because we don't overwrite the remote so that we keep the file transfers to a minimum because 
Athena does not have a fast filesystem.