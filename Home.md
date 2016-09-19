Welcome to the ArgoUML wiki!

## How to obtain original SVN revisions?

To obtain correspondence between original SVN revisions and git commits add the following line into the `[remote "origin"]` section of the `.git/config` file (of the cloned repository):

    fetch = +refs/notes/*:refs/notes/*

After that run `git fetch --all`.