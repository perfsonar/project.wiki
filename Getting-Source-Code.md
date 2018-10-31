The perfSONAR project consists of multiple components spread across multiple source code repositories.

This page captures the locations of those repositories and relevant information for obtaining copies of the source code. This includes BWCTL, OWAMP, and most of the major perl components. 

# Source Code Locations

A majority of the tools exist under the perfSONAR github organization at https://github.com/perfsonar. This includes BWCTL, OWAMP, and most of the major perl components. Projects existing outside of the github organization are noted below:


| **Name** | **Type** | **Checkout Command** | **Description** |
|:---------|:---------|:---------------------|:----------------|
| Simple Lookup Service (sLS) | git          | git clone https://github.com/esnet/simple-lookup-service.git| The source code for the Simple Lookup Service (sLS). It has the ability to store and retrieve simple records via a REST API. This includes things like descriptions of perfSONAR services and the hosts on which they run.|