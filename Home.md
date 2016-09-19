Welcome to the ArgoUML wiki!

## Description

This repository is just a «git cloned» repository of [the original SVN one](http://argouml.tigris.org/svn/argouml) (up to revision 19961).

## How to obtain original SVN revisions?

To obtain correspondence between original SVN revisions and git commits add the following line into the `[remote "origin"]` section of the `.git/config` file (of the cloned repository):

    fetch = +refs/notes/*:refs/notes/*

After that run `git fetch --all`.

As the result, the `git log` command will show the SVN revisions as notes.