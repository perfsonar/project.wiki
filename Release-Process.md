# Release Procedure and Tools

## Overview

When it is time to perform a release the following procedure must be followed:

1. Identify which git repositories contain changes in this release using the `prepare-release` command. **If a repository does not contain changes from the previous release then it will NOT be tagged and built.**
1. Create pull requests and merge each release branch with updates into *master*
1. Tag each master branch according the tagging naming conventions defined in this document
1. Create pull requests and merge each release branch with updates into any open future release branches.
1. Run the `finalize-release` command to close all release branches for the given version (including those that have no changes) and to create the required future release branches.

The sections that follow explore these steps in greater detail.

## Installing the Tools

If you have not done so already, you should install the *perfsonar-dev-tools* from GitHub that contain a set of utilities for performing release actions. You can clone these tools with the following command:

```
git clone https://github.com/perfsonar/perfsonar-dev-tools
```

You may have everything you need at this point and can skip to preparing the release. The downloaded repository does however contain a [Vagrant](http://vagrantup.com) environment for running the scripts. **Using the vagrant environment is optional** as the tools should run on any system with Git and a shell including Mac and Windows (using the Git bash shell). You can access the Vagrant environment with the following commands:

```
cd perfsonar-dev-tools
vagrant up
vagrant ssh
```
Once logged-in to the vagrant environment, you will need to configure git with your access credentials so you can push to the repository( e.g. add you username and password to `/home/vagrant/.netrc`). All the scripts in the remainder of this document can be found in the shared directory `/vagrant/bin`.

## Identify repositories changed in the release

In this step you will use a script to identify which projects changed from the previous release and need to be merged and tagged. The script does not make any changes to the repository, it simply compares the provided release branch name to *master*. Below assumes you are preparing version X.Y.Z and using the vagrant environment, so if not using vagrant your path may be slightly different:

```
/vagrant/bin/prepare-release X.Y.Z
```
    
The output should contain a list of repositories that have been updated. 

## Merging Release Branches
Now begins the manual portion of the process where you visit each listed project to create a pull request to merge into *master* AND any already open future release branches. It is critical you complete the pull requests and  merge prior to finalizing the release as a failure to do so will result in the merger of files that indicate the branch is closed (which we do not want).

## Tagging master
Once merged you should go to each *master* branch where a merge occurred and tag according to the naming conventions. For example:
    
```
git tag vX.Y.Z
```


## Finalizing the release
Once everything has been merged and tagged, we can now close the existing release branches and create the new ones. This can be done with a single command below:
 
```
/vagrant/bin/finalize-release X.Y.Z
```

The command will iterate through each project, create a BRANCH-CLOSED file and create the next release branches as necessary. This will always include the next patch release and may include the next minor release if the branch does not already exist. If you have made it this far, congratulations you have successfully released the perfSONAR source code!  

## Optional: Enforcing closed-state on Client

See the perfsonar-dev-tools [README](https://github.com/perfsonar/perfsonar-dev-tools/blob/master/README.md) for information on how to install client-side git hooks on your local machine. These are not strictly required but do prevent accidental commits to a closed branch.

## Optional: Enforcing closed-state on GitHub

We may make this a requirement at some point, but to make sure the closed state gets enforced you may perform the following manual steps (if we are able to automate this in the future, it will likely become a hard requirement)


 1. Log into GitHub using an administrator account.
 1. Go to the repository that is to be closed.
 1. Select the `Settings` tab.
 1. Select `Branches` in the left-side pane.
 1. Click `Add Rule`.
 1. Apply the rule to the name of the branch being closed (e.g., `9.1`).  Note that wildcards are possible, so the number of rules can be kept down by using them.  (E.g., if all of the 9.x releases are closed, a single `9*` rule would cover all of them.)
 1. Select `Include administrators`.
 1. Select `Restrict who can push to matching branches`.  Put only the release administrator, `arlake228` on the list.
 1. Click `Add`.  Note that the change may take a few minutes to take effect.

## build docker images

 1. In the perfsolnar-testpoint and perfsonar-tools GitHub repos create a new tag with the version
 1. In docker manually trigger a build for latest