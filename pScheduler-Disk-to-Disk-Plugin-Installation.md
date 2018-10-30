# Overview

This document describes how to install the plug-in for perfSONAR disk-to-disk tests. This includes tools for standard FTP as well as GridFTP using Globus. Please keep the following in mind when reading this document:

 * **The plug-ins in this document are not yet ready for production**. They will be released with a future version of perfSONAR. The intent of these instructions is for those wishing test and/or demo the tools in non-production environments. 
 * The instructions in this document currently require a **CentOS 7** host. Debian and Ubuntu instructions will be provided at a later date
 * The process for configuring and displaying results in a MaDDash dashboard are still under development and not yet detailed in this document. 

With the conditions above in mind, the sections below walk-through the following:
 
 1. How to setup your yum repositories to use the *nightly* perfSONAR repo that contains the disk-to-disk test plugin and associated tools.
 1. Installing perfSONAR and the new plugins using yum
 1. Configuring Globus using provided Ansible roles
 1. Commands for performing disk-to-disk transfers with pScheduler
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

**Note: Due to a bug currently in the nightly branch, you also need to replace the default limits file with the following commands**

```
wget "https://raw.githubusercontent.com/perfsonar/toolkit/release-4.0.2/etc/default_service_configs/pscheduler_limits.conf"
cp pscheduler_limits.conf /etc/pscheduler/limits.conf
```


# Configuring Globus

The perfSONAR project has a set of Ansible rules that help you install and configure [Globus](https://www.globus.org/). It will handle pointing at the Globus yum repos, install required RPMs and make necessary edits to the Globus configuration. First, make sure you have git and ansible installed on your system:

```
yum install ansible git
```
Next checkout the ansible rules and run the playbook:

```
git clone https://github.com/nathanShepherd/Playbook-setup-globus-server.git
cd Playbook-setup-globus-server
ansible-playbook main.yml --user root --ask-pass
```

The last command will ask for three inputs:

  1. At the first prompt requesting an SSH password, just hit enter.
  1. Enter a name for your Globus endpoint. It is just an identifier used by Globus, the hostname is good choice if you need an idea for a name.
  1. Enter whether you want the host to be published publicly by Globus. Your answer will not affect your ability to test with pScheduler.

After the prompts you will need to wait for the playbook to finish setup. 

Next, you will need to get a Globus ID if you do not already have one. You can get one by visiting http://globusid.org. After you have a Globus ID run the following commands and enter your Globus ID when prompted (NOTE: you do not need to include the *@globusid.org* portion of the username at the prompt):

```
globus-connect-server-setup
```
After the command completes, you can verify Globus is running by looking at the process list and verifying you see at least one Globus process:

```
ps auxw | grep globus
```
Next you can verify that you can perform a simple transfer with the `globus-url-copy` command directly with the following command:

```
globus-url-copy -vb -fast ftp://sunn-dtn.es.net:2811/data1/10M.dat file:///tmp/manual-test.out
```

Assuming all of the above work as expected, you are now ready to try transfers with pScheduler.

# Running Disk-to-Disk Transfers with pScheduler

Running a transfer with the Globus tool:

**GridFTP Test:**

```
pscheduler task --tool globus disk-to-disk --source ftp://sunn-dtn.es.net:2811/data1/10M.dat --dest file:///tmp/test.out --timeout PT10S
```
*Note: See https://fasterdata.es.net/performance-testing/DTNs/ for a list of GridFtp servers that can be used for testing*

**Standard FTP Test**:

```
pscheduler task --tool ftp disk-to-disk --source ftp://speedtest.tele2.net/1KB.zip --dest /tmp/test.out --timeout PT5S
```

*Note: See `pscheduler task disk-to-disk --help` for a full list of options*

# Notes about pSConfig and MaDDash

You can add `disk-to-disk` tests to a pSConfig template. There is a lot of flexibility in how you define your tests, but one example can be found here: https://raw.githubusercontent.com/perfsonar/perfsonar-dev-mesh/master/psconfig/gridftp.json

Currently the process for displaying in MaDDash is under development. More instruction on that process will be supplied at a later date.
