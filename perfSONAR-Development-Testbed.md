
# Overview

This page describes the strategy for deploying hosts in the perfSONAR Development Testbed. This page is targeted at perfSONAR developers and should not be used by those looking to deploy perfSONAR in production.

# Configuring CentOS Hosts

## Using Yum

The perfSONAR development team has multiple yum repositories available depending on the stage of development and version of the software you wish to test. The following repositories are available:

* **nightly-patch** - This repository contains the nightly build of the next *patch* release of the software

* **nightly-minor** - This repository contains the nightly build of the next *minor* release of the software

* **staging** - This repository contains public betas and is the location where RPMs are built before being copied to the production yum repository.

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
## Using Docker

If you would like to test a Docker deployment of the software, Docker builds that are equivalent to the available yum repositories are provided. You can install each with the commands below:

**nightly-patch**
```
docker pull perfsonar/testpoint:nightly-patch
docker run --restart on-failure:5 --privileged -d -P --net=host -v "/var/run" perfsonar/testpoint:nightly-patch
```

**nightly-minor**
```
docker pull perfsonar/testpoint:nightly-minor
docker run --restart on-failure:5 --privileged -d -P --net=host -v "/var/run" perfsonar/testpoint:nightly-minor
```

**staging**
```
docker pull perfsonar/testpoint:staging
docker run --restart on-failure:5 --privileged -d -P --net=host -v "/var/run" perfsonar/testpoint:staging
```
