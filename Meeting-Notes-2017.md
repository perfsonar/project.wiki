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
