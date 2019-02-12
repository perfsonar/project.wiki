# **THIS PAGE IS STILL UNDER CONSTRUCTION**

# Overview

This page describes the strategy for building and deploying RPMs for the perfSONAR Development Testbed. This page is targeted at perfSONAR developers and should not be used by those looking to deploy perfSONAR in production.

# Development Yum Repositories

The perfSONAR development team has multiple yum repositories available depending on the stage of development and version of the software you wish to test. There are two broad categories of yum repositories available:

* **nightly** repositories contain nightly builds of actively developed versions of the software. Testbed hosts will primarily use a repository in this category as it will contain changes as they are developed.  
* **staging** repositories contain software right before release. This includes betas and the location from which the production repository will get the RPMs when it is time for the final release. A handful of testbed hosts should point to these for final testing prior to a release. 

Within each of these categories you can further decide which version you want to deploy. For convenience, a development host will generally use one of the following two *nightly* repositories:

* **nightly-patch** - This repository contains the nightly build of the next *patch* release of the software

* **nightly-minor** - This repository contains the nightly build of the next *minor* release of the software

See [Versioning](https://github.com/perfsonar/project/wiki/Versioning) for more information on the meaning of patch and minor versions.

You can point your host at these repositories with the commands below (*NOTE: make sure you don't have any other perfSONAR-repo packages installed if you want to guarantee you are just getting the version specified.*)

**nightly-patch**
```
yum install https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-nightly-patch-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-key-testing-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm
```

**nightly-minor**
```
yum install https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-nightly-minor-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-key-testing-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm
```

**staging**
```
yum install https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-staging-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/x86_64/perfsonar/4.1.6/packages/perfSONAR-repo-key-testing-0.9-1.45.60ddbfa64c31657e28ad71f06a381aecb0b6f991.noarch.rpm
```

If you want to point at a specific version of the software you can create you own custom yum file that looks like the following where `VERSION` is replaced with the version you want to run:

```
[perfSONAR-VERSION]
name = perfSONAR VERSION RPM Repository
baseurl = https://perfsonar-dev3.grnoc.iu.edu/nightly/el/7/$basearch/perfsonar/VERSION
enabled = 1
```

# Building Packages

## Building All Packages

## Nightly Builds

## Building Individual Packages

## Fast-tracking Security Updates