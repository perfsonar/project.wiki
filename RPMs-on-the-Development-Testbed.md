# **THIS PAGE IS STILL UNDER CONSTRUCTION**

# Overview

This page describes the strategy for building and deploying RPMs for the perfSONAR Development Testbed. This page is targeted at perfSONAR developers and should not be used by those looking to deploy perfSONAR in production.

# Development Yum Repositories

The perfSONAR development team has multiple yum repositories available depending on the stage of development and version of the software you wish to test. There are two broad categories of yum repositories available:

* **nightly** repositories contain nightly builds of actively developed versions of the software. Testbed hosts will primarily use a repository in this category as it will contain changes as they are developed.  
* **staging** repositories contain software right before release. This includes betas and the location from which the production repository will get the RPMs when it is time for the final release.

Within each of these categories you can further decide which version you want to deploy. For convenience, a development host will generally use one of the following two *nightly* repositories:

* **nightly-patch**

* **nightly-minor**


# Building All Packages

# Nightly Builds

# Building Individual Packages

# Fast-tracking Security Updates
