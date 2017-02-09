# February 9, 2017 Conference Call 4:00PM UTC/GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Dan, Michael, Luke, Hakan, Ivan, Antoine, Scott, John, Mark, Brian, Ed, Matt, Syzmon, Sowmya
  * Apologies: Andy

## Agenda Topics
  * 4.0 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * 4.0rc3 Issues: https://github.com/issues?page=1&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0rc3&utf8=%E2%9C%93
    * 4.0 Issues: https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0
  * Dashboard Walkthrough

  * Test plan
    * Jetstream / large test meshes (Luke)
    * Update toolkit testing checklist (Szymon)
      * https://docs.google.com/document/d/1qpE2Y9hodc25XsH9dYh4NsE6KQ5syzPDUkg7CdOrXPU/edit?usp=sharing
    * Define “parameter space” to test for each testing tool (Andy)
      * https://docs.google.com/document/d/1moqNerKUkqROYFFxn3RKhI7PiaHWtCKnhq8w6khgWOA/edit?usp=sharing
    * Small-node test plan (Scott C., Dan)     
    * Create plan for performance evaluation (Dan)
  * Graph Walkthrough


## Notes

  * 4.0 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
         - skipped
    * 4.0rc3 Issues: https://github.com/issues?page=1&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0rc3&utf8=%E2%9C%93
         - a number of the graph issues should't be considered blockers
         - need to verify if the toolkit issues are actually done, need more testing?
         for pscheduler issues
         - believe bwctl + pscheduler can occassionally overlap on ports for throughput, still need to change pscheduler port
         - a number of these have gone away and should be closed
         - still working on runs not starting at the same time, major item right now, Mark needs to make ticket on this
         - noticed issues on traceroute dashboard, seems to be related to tracepath taking too long in some cases
         - limits issue uncovered with Mark and Scott's testbed related to ipv6 and "bogons" in limits file
    * 4.0 Issues: https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0
  * Dashboard Walkthrough
         - added nuttcp mesh, seems to be working as far as running the tests go but is not archiving correctly and so dashboard shows all bad
         - udp tests having issues with German host (Dan to work with Ivan to resolve, think it's declared wrong in test config)
         - udp tests also having issues with ps deb 4.0 to ps deb 3.5, looks like the "could not decode JSON" error from bad version of iperf, Dan + Antoine to follow up
         - trace mesh showing consistent issues with qalab host, looks to be a timeout issue with tracepath, should set up a second mesh that is using traceroute instead of tracepath
         - owamp mesh looking good except for a few issues with german host. Mark to double check on the randslip changes to see if that is impacting, otherwise may need Andy to take a look at test

  * Test plan
    * Jetstream / large test meshes (Luke)
         - Nothing to report on this week         
    * Update toolkit testing checklist (Szymon)
      * https://docs.google.com/document/d/1qpE2Y9hodc25XsH9dYh4NsE6KQ5syzPDUkg7CdOrXPU/edit?usp=sharing
      - has been put into the wiki
      - looking for help on the command line tools
      - probably ready to start going through this, maybe next week make another cut of rc3 packages and have some people (John?) start going through them to see how well they're going
    * Define “parameter space” to test for each testing tool (Andy)
      * https://docs.google.com/document/d/1moqNerKUkqROYFFxn3RKhI7PiaHWtCKnhq8w6khgWOA/edit?usp=sharing
    * Small-node test plan (Scott C., Dan)     
      - has been working with Mark to go through and fix a few things (hostname issue with IPv6 address, problem with limits file)
      - still need to get hosts into ganglia (waiting on Dan for this)
    * Create plan for performance evaluation (Dan)
      - have ganglia up and running
      - still need to add small nodes, want to start tracking things like package versions
  * Graph Walkthrough
      - fixed negative latency representation
      - next actions:
           - clean up mouse hover "flicker" issue
           - urls not updating when toggling values
           - looking for feedback on latency representation
      - possible issues when changing throughput test parameters


## Where
Please click this URL to start or join. https://ESNet.zoom.us/j/222169727

Join from a dial-in phone:
> Dial: +1 (415) 762-9988 or +1 (646) 568-7788
> Meeting ID: 222 169 727
> International numbers available: https://ESNet.zoom.us/zoomconference

Join from a H.323/SIP room system:

> Dial: 162.255.36.11 (US East) or 162.255.37.11 (US West)
> Meeting ID: 222 169 727

For example: 222169727@162.255.36.11
