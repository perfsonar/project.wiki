# February 2, 2017 Conference Call 4:00PM UTC/GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Scott Andy, Mark, Matt, Marcos, Dan, Luke, Ivan, Antoine, Brian, Szymon, Alex
  * Apologies: 

## Agenda Topics
  * 4.0 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * 4.0rc3 Issues: https://github.com/issues?page=1&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0rc3&utf8=%E2%9C%93
    * 4.0 Issues: https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0
  * Dashboard Walkthrough
  * Test plan
    * Jetstream (Luke)
    * Define large test meshes  (Luke)
    * Update toolkit testing checklist (Szymon)
      * https://docs.google.com/document/d/1qpE2Y9hodc25XsH9dYh4NsE6KQ5syzPDUkg7CdOrXPU/edit?usp=sharing
    * Define “parameter space” to test for each testing tool (Andy)
      * https://docs.google.com/document/d/1moqNerKUkqROYFFxn3RKhI7PiaHWtCKnhq8w6khgWOA/edit?usp=sharing
    * Small-node test plan (Scott C., Dan)	
    * Create plan for performance evaluation (Dan)
  * Graph Walkthrough
  
## Notes
  * 4.0 Project Planning
    * RC3 not going out this week
    * Andy will take out some details of announcement and send to list aboit delay
    * main issue is throughput finding timeslots, Mark is working on some fixes
  * Dashboard Walkthrough
    * Latency looks really good
    * Throughut encountering known issues
    * UDP hitting iperf3 bug
  * Test plan
    * Jetstream (Luke)
     * No updates
    * Define large test meshes  (Luke)
     * No updates
    * Update toolkit testing checklist (Szymon)
     * Sowmya reviewed
     * Szymon will move to wiki on Monday
    * Define “parameter space” to test for each testing tool (Andy)
     * Will add traceroute and ping tests to dashboard
    * Small-node test plan (Scott C., Dan)	
     * Will add some small nodes to mesh
    * Create plan for performance evaluation (Dan)
     * Ganglia running
  * Graph Walkthrough
   * Will do with michael in the next couple days

# January 19, 2017 Conference Call 4:00PM UTC/GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Mark Dan, Michael, Brian, Scott C.,Hakan, Ivan, Valentin, Matt Z., Antoine, Rade
  * Apologies: 

## Agenda Topics
  * Dashboard Walkthrough
  * 4.0 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * 4.0rc3 Issues: https://github.com/issues?page=1&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0rc3&utf8=%E2%9C%93
    * 4.0 Issues: https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0
  * Release Schedule
  * Test plan
    * Jetstream (Luke)
    * Define large test meshes  (Luke)
    * Update toolkit testing checklist (Szymon)
      * https://docs.google.com/document/d/1qpE2Y9hodc25XsH9dYh4NsE6KQ5syzPDUkg7CdOrXPU/edit?usp=sharing
    * Define “parameter space” to test for each testing tool (Andy)
      * https://docs.google.com/document/d/1moqNerKUkqROYFFxn3RKhI7PiaHWtCKnhq8w6khgWOA/edit?usp=sharing
    * Small-node test plan (Scott C., Dan)	
    * Create plan for performance evaluation (Dan)
  * Graph Walkthrough
  
## Notes
  * Dashboard Walkthrough
    * Issues all seem to be known
  * 4.0 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * 4.0rc3 Issues: https://github.com/issues?page=1&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0rc3&utf8=%E2%9C%93
    * 4.0 Issues: https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A4.0
  * Release Schedule
     * Aiming for week of Jan 30 for RC3
  * Test plan
    * More people should try GUI and go through Szymon's checklist
  * Graph Walkthrough
    * Axes updates

# January 5, 2017 Conference Call 4:00PM UTC/GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Scott, Mark, Eric, Ed, Scott C, Scott H., Szymon, Michael, Matt Z., Marcos 
  * Apologies: Dan, Luke

## Agenda Topics
  * Dashboard Walkthrough
  * Repo distribution system failure
  * Face-to-face agenda bash
    * https://docs.google.com/document/d/1SQ-AvErpGw-QtoywcUHQ2f-CMPPOZeY6yV9KQ3PhAVA/edit?usp=sharing
  * Test plan
  * Graph Walkthrough
  
## Notes

 * Dashboard Walkthrough
   * Things mostly stayed the same over vreak
   * ps-deb2 had issue with update, fixed when got back
   * perfsonar-dev IU host getting rebuilt
   * Some issue that were fixed, but broken repo didn't allow us to get them out
   # After repo update need to see what is left
 * Repo distribution system failure
    * The svn repo got too big
    * Mark trimmed about 35000 files
    * Hope to have fixed today
 * Face-to-face agenda bash
    * See google doc
 * Test plan
    * Review checklist https://docs.google.com/document/d/1qpE2Y9hodc25XsH9dYh4NsE6KQ5syzPDUkg7CdOrXPU/edit#heading=h.vvea4fb8ype0
    * Small node testing
        * OWAMP port issue
        * Security alert about poodle. Might need to move where httpd adjustments are made
 * Graphs
  * Fixed agent thing which got rid of duplicates. If you use the toolkit interface no agent filter just like before and probably doesn't make sense to add one.
  * Discussed whether we should split out retransmits and loss. Matt and Brian seemed to think that made sense. Itd be nice if you could collapse graphs or drag them around (latter not a priority) 
  * Matt noted that when you its confusing tat the value you see is previous version
  * Consensus is that more useful to put retransmits in pop-up on throughput like it used to be
  * Action: Andy needs to look at owamp data and figure out why summarized rate doesn't match summarized lost and sent