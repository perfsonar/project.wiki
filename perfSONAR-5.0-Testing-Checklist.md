# Toolkit

## Installing RPMS
### Action
`yum install perfsonar-toolkit`

### Things to Check
* Did the installation complete?
* Were there any error messages printed during installation even if it did complete?
* What's the CPU and memory usage look like in `top`? Is it reasonable? This can be used as a baseline for later.


## pScheduler Health
### Action
1. Run `pscheduler troubleshoot`

### Things to Check
* Did all phases complete successfully?

## OpenSearch Health
### Action
1. Lookup the credentials with following command
2. Run the command below replacing USERNAME and PASSWORD with the username and password from step1
```
curl -k ""
```
### Things to Check
* Did the above command return an HTTP 200 response with JSON similar to following?

## OpenSearch Dashboards Health
### Action
### Things to Check

## Toolkit Web UI Health
### Action
### Things to Check

## Toolkit Web UI Creating Tests
### Action
### Things to Check

## Toolkit Web UI Graphs
### Action
### Things to Check

## OpenSearch Dashboards Health
### Action
### Things to Check

## Add to Testbed Dashboard (If Applicable)
### Action
### Things to Check

	
