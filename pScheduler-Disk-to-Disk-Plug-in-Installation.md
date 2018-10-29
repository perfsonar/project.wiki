# Overview

This document describes how to install the plug-in for perfSONAR disk-to-disk tests. This includes tools for standard FTP as well as GridFTP using globus. These plug-ins currently come with the following caveats:

 * **The plug-ins in this document are not yet ready for production**. They will be released with a future version of perfSONAR but can be used for testing purposes to provide feedback to the development team in the meantime. 
 * The instructions in this document currently require a **CentOS 7** host. Debian and Ubuntu instructions will be provided at a later date
 * The process for configuring and displaying results in a MaDDash dashboard are still under development and not yet detailed in this document. 

Under those conditions the sections below walk-through the following:
 
 1. How to setup your yum repositories to use the *nightly* perfSONAR repo that contains the disk-to-disk test plugin and associated tools.
 1. Installing perfSONAR and the new plugins using Yum
 1. Configuring Globus using provided Ansible roles
 1. Commands for testing your installation
 1. Notes on the current state of pSConfig and MaDDash support

# Configuring Yum Repositories

You need to use the perfSONAR nightly yum repository to get the plug-ins. **It is NOT recommended you do this on a production host** as the nightly repository contains software still under active development. You can setup the repository with the commands below:
 
```
yum install epel-release
yum install http://software.internet2.edu/rpms/el7/x86_64/main/RPMS/perfSONAR-repo-0.8-1.noarch.rpm
yum clean all
yum install perfSONAR-repo-staging perfSONAR-repo-nightly
yum clean all
```
# Installing perfSONAR
Once the nightly repository is configured you can install perfSONAR and the associated plug-ins using the commands below:

```
yum install perfsonar-testpoint pscheduler-test-disk-to-disk pscheduler-tool-ftp pscheduler-tool-globus
```

# Configuring Globus

# Testing Installation

# Notes about pSConfig and MaDDash