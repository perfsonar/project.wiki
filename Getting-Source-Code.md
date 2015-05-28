The perfSONAR project consists of multiple components spread across multiple source code repositories.

This page captures the locations of those repositories and relevant information for obtaining copies of the source code. This includes BWCTL, OWAMP, and most of the major perl components. 

# Source Code Locations

A majority of the tools exist under the perfSONAR github organization at https://github.com/perfsonar. This includes BWCTL, OWAMP, and most of the major perl components. Projects existing outside of the github organization are noted below:


| **Name** | **Type** | **Checkout Command** | **Description** |
|:---------|:---------|:---------------------|:----------------|
| esmond   | git                 | git clone https://github.com/esnet/esmond.git  | The esmond project provides a generic way to store time series data. This project will take the role of the Measurement Archive starting in version 3.4 of the Toolkit. |
| MaDDash  | git                 |git clone https://github.com/esnet/maddash.git | The Monitoring and Debugging Dashboard (MaDDash) code that provides a "dashboard" to display measurement results. The backend job scheduler and the web interface are both found in this repository. |
| Network Diagnostic Tool (NDT) | subversion          | git clone https://github.com/ndt-project/ndt.git | The Network Diagnostic Tool (NDT) code that provides simple-to-use GUI-based and command-line tests for obtaining common network metrics. |
| perfSONAR UI (psUI) | subversion          | svn co http://svn.geant.net/GEANT/SA2/ps-visualisation-tools/perfsonar-ui-web/ | The [perfSONAR UI](psUI.md) provides a web frontend to make on demand measurements and retreive previously stored measurements. |
| Simple Lookup Service (sLS) | git          | git clone https://github.com/esnet/simple-lookup-service.git| The source code for the Simple Lookup Service (sLS). It has the ability to store and retrieve simple records via a REST API. This includes things like descriptions of perfSONAR services and the hosts on which they run.|
| Yum Repository | subversion          | svn co https://cvs3.internet2.edu/svn/software | The Internet2 hosted yum repository containing RPMs of perfSONAR, BWCTL, OWAMP and most of the other packages listed on this page. |
| Yum Repository (Web100 Kernel) | subversion          | svn co https://cvs3.internet2.edu/svn/web100_kernel | The Internet2 hosted yum repository containing RPMs for the Web100 kernel |