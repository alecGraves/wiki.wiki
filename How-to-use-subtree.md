# How to use `git subtree`
## What is `git subtree`?
Subtree is used for vendoring external code into your project for building. It is an alternative to submodules which is less prone to breaking because it contains a complete copy of the source code of the submodule.

## Usage
First add and fetch the remote

    git remote add -f <remote_name> <repository_url>

Then, add the subtree (squashed into single commit)

    git subtree add --prefix=<destination_directory> <remote_name> <branch/tag> --squash

This is how you update dependencies that you have added (clean/stash all changes first):

    git subtree pull --prefix=<destination_directory> <remote_name> <branch/tag> --squash

## Warning
If you do not `--squash` the subtree'd repository, `git subtree` will merge the commit history of the dependency into your project's history. Sometimes this is useful, and other times it is unnecessary.

Related, `git subtree` can interfere with your git history and other tools in unpleasant ways, so create backups and use it cautiously.

You still need to update dependencies if necessary (e.g. for security-related software).