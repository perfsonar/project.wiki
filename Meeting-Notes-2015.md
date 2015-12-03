# December 3, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Soraya, Mark, Shawn, Dan, Michael, Ivan, Hakan, Antoine, Scott, Eric, Sowmya
  * Apologies: Szymon, Brian

## Agenda Topics
  * 3.5.1 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * MQ Technology (Shawn)
  * Update on scheduler prototype (Mark)

## Notes
  * 3.5.1 Project Planning
    * New GUI
      * Role and access control getting finished up
      * May have to push out new regular_testing backend
      * Michael went through issue tracker on graph and toolkit and updated things
    * Unit testing
      * Finished LS Registration Daemon, work on meshconfig and regular_testing next
    * Build system
      * Working on debian repos
    * Testbed
      * Working on cleaning-up orange
    * Debian
      * Debian 7 packages ported to Debian 8
      * MaDDash packages ready for Debian 7 and 8
      * Esmond for debian 7, will be for debian 8 once we merge djrf-api branch
    * OPPD
      * Needs some beta testing with implementation
      * Need OPPD to store measurements
  * MQ Technology (Shawn)
    * Curious if perfsonar will be using an MQ technology in the future
    * IU uses RabbitMQ
    * LS played with ActiveMQ and RabbitMQ
    * RabbitMQ seems to be the group consensus
  * Update on scheduler prototype (Mark)
    * Mark showed scheduler being able to take a task, give it to scheduler and actually run job
    * no resource negotiation yes, that will be in protocol doc 
 
# Novemeber 19, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Mark, Ivan, Soraya, Eric, Michael, Dan, Luke
  * Apologies: Andy

## Agenda Topics
  * 3.5.1 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw

    * Regular Testing GUI
        * Node role stuff progressing nicely, hopefully done end of this week
        * Need to review existing bug reports and figure out which to slot for 3.5.1

    * Unit Testing
        * Not much progress, Andy out

    * Esmond
        * Done

    * Package Cleanup
        * Looks like no progress  

    * Build System
        * No progress on final debian repositories

    * Testbed
        * Not much progress
  
    * Debian port
        * Added Debian 8 as build target in jenkins
        * Debian 8 packages hoping finished by end of week, same packages as exist now for Debian 7

    * OPPD
        * iperf3 support partially added, still being worked on

    * Smartsheet is updated so that 3.6 schedule is now pulled from the "Organize it all Sheet", changes should be made there and will be reflected automatically




# November 12, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Ivan, Mark, Brian, Dan, Michael, Luke, Valentin, Antoine, Rade, Szymon, Eric, Soraya
  * Apologies: 

## Agenda Topics
  * 3.5.1 Project Planning
    * Regular Testing GUI
     * Progressing
    * Unit Tests
     * Push back dates a bit
    * Packaging
     * Push back a few days
    * Build
     * On track
    * Debian
     * Esmond and MaDDash packages. On track. 
  * Steering group call
    * Technical roadmap has no major issues, some higher-level strategy to discuss
    * Doing survey, probably delayed until December
    * Thursday after Thanksgiving 3.6 spreadsheet will be ready
  * Debian and RPM package in sync
    * Make sure sync Debian and RedHat package release
  * BWCTL progress

# October 15, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Ivan, Soraya, Scott, Mark, Brian, Dan, Michael, Trupti, Valentin
  * Apologies: Eric,

## Agenda Topics
  * 3.5.1 Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.6 Project Planning
    * List of projects: https://docs.google.com/document/d/1EPCjIgOaaXPTHtTODqMjq6TXrqF63C7GyyqEw6Fx5K8/edit
    * Project Plan template: https://docs.google.com/document/d/1d40FAsQuatVMC4oNcH9tgCjuupL7wGAC5oqNjkf9K7M/edit?usp=sharing
  * Proximity Sensor (Ivan)
    * See attachment in Ivan's email

# October 15, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Ivan, Soraya, Scott, Mark, Brian, Dan, Michael, Trupti, Valentin
  * Apologies: Eric

## Notes
  * 3.5.1 Project Planning
    * Mostly just gearing up on projects at this point, things on track
  * 3.6 Project Planning
    * Andy shared template, comments added in doc
    * Plan is to have a few projects ready to talk about next week
    * Put docs in folder shared by brian (check your email)
  * Proximity Sensor (Ivan)
    * See attachment in Ivan's email

# October 1, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: John, Hakan, Ivan, Rade, Mark, Trupti, Brian, Michael, Luke, Shawn, Soraya
  * Apologies: Szymon

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 release recap
  * TechEx
    * homework assignments: https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit
    * agenda: https://docs.google.com/document/d/17ntOyykPwGQvAVFxMkH_aFYQlsYMXjdkYTnLxmL1dXk/edit

## Notes
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * Add LS GUI and docs heading
  * 3.5 release recap
     * ~984 hosts have updated according to GUI
     * Fixed issue related to upgrading witha n old owamp install
     * Fixed display issue of MTU and capacity on graphs
     * Looking into main page not handling v4/v6 graph links properly
     * Looking into potential MeshConfig issues
     * Looking into potential regular traceroute and ping issuer
  * TechEx
    * Agenda set
    * NetCoder BOF on Tuesday night. Accepting 5 minute lightning talks if people are interested.   
    * Thursday meeting at convention center
    * Likely do a Wednesday dinner


# September 24, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Shawn, Mark, Ivan, Soraya, Szymon, Brian, Scott, Antoine, Valentin, Dan, Sowmya
  * Apologies: Trupti

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 status
    * bwctl2 issue on Debian: https://github.com/perfsonar/bwctl/issues/25
  * Face-to-Face agenda bash
    * homework assignments: https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit
    * agenda: https://docs.google.com/document/d/17ntOyykPwGQvAVFxMkH_aFYQlsYMXjdkYTnLxmL1dXk/edit

## Notes

 * Project Planning
    * Low cost nodes
      * On track. Moving around some infrastructure. 
  * 3.5 status
    * bwctl2 issue on Debian: https://github.com/perfsonar/bwctl/issues/25
        * Suggested fix fine
    * On track for 9/28
  * Dev Dashboard
    * All issues known
  * Face-to-Face agenda bash
    * See agenda.

# September 17, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Rade, Antoine, Trupti, Valentin, Szymon, Mark, Soraya, Michael, Dan, Ivan, Brian, Rade, Shawn, Luke, Eric
  * Apologies: 

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 status
    * Should we disable the "create a sudo user" prompt if root login is allowed but only with ssh keys? (Andy)
    * Discuss requiring login with https
  * Face-to-Face agenda bash
    * homework assignments: https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit

## Notes
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 status
    * Should we disable the "create a sudo user" prompt if root login is allowed but only with ssh keys? (Andy)
      * Action: Andy will create an issue, probably 3.5.1
    * Discuss requiring login with https
      * Action: Michael will shuffle scripts so can access auth version at new url.
  * Face-to-Face agenda bash
    * homework assignments: https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit
    * Action: All should review agenda by next week

# September 10, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Antoine, Shawn, Soraya, John H., Rade, Hakan, Mark, Ivan, Valentin, Soichi, Trupti, Dan, Michael 
  * Apologies: Luke

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 status
    * Release date and letting the community know it's coming
    * Test setup
  * October face-to-face homework assignments
    * https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit

## Notes
  * Project Planning
    * Low cost nodes
      * Testing autoconfig and updating instructions
  * 3.5
    * Release email
      * Action: Write release email, send out to perfsonar-dev. It should amongst other things: 
        * Mention Debian and bundles. 
        * Link to docs on UI
        * Highlight resource usage
        * Highlight the big changes coming and their value
    * Testbed
      * Action: Andy will look at some of the issues and get help from dan and Ivan on their respective organization's hosts
  * October face-to-face homework assignments
    * See assignments in https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit
    * If you name is next to something then you will need to a) provide a cost estimate and b) highlight the value to the project. the cost estimate may be a menu of options depending on the task. 
    * Leads will start discussing some of the philosophical topics

# September 3, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Mark, Ivan, Soichi, Brian, Luke, Dan, Michael, Valentin, Sowmya, Antoine, Ivana, Trupti
  * Apologies: Rade (field work for AMRES)

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 status
  * October face-to-face homework assignments
    * https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit

## Notes
  * Project Planning
    * BWCTL
     * Mark getting started at I2, more later
    * Build/Test System
     * Looking at moving Debian repos to some more production-grade hosts
     * Antoine will remove old "endpoint" package
    * Low cost nodes
     * Brought up 3 issues with vendor. USB issue has workaround. Power issues and dead on arrival host did not have workarounds. Looking at some newer models.
     * Dan has write-up for site about 75% done.
   * 3.5.1
    * Michael started adding GUI stuff to smartsheet since that is all but decided
  * 3.5 status
   * RC2 out as of yesterday
   * Antoine to update Debian packages, will announce that and updated bundles
  * October face-to-face homework assignments
    * https://docs.google.com/document/d/1G0vae4y5K5Orqrb965bwd7bBYjhPpYQ60VJPAFqNrsk/edit
    * Action: Everyone review doc and add ideas by C.O.B. next Tuesday. Brian/Andy will clean-up Wednesday. We will review at next week's meeting.

# August 27, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Brian, Sowmya, Shawn, Rade, Szymon, Soraya, Scott, Dan, Michael, Luke, John H., Michael (from Scamper)
  * Apologies: 
  
## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * MeshConfig GUI
  * RegularTesting mock-up
  * October meeting
  * Scamper
  
## Notes
  * Project Planning
    * Central Management
    * Build/Test system
      * Waiting for word from GEANT that Debian repos are good
    * New GUI
      * Fixed some bugs this morning
      * Need to decide on /toolkit
      * Need to talk about updates docs
    * Small nodes
      * Updating scripts
      * Action: Sowmaya will update CentOS TesPoint bundle to include MeshConfig-Agent. The CentralManagement should include the JSONBuilder and GUIAgent.
      * Action: Need to talk to Antoine when he gets back about the state of 3.5 Debian RPMs
  * 3.5rc2 status
    * Michael and Andy fixed some bugs this morning
    * Action: Andy will update apache config to point new-gui at /toolkit and work with Michael as needed
    * Action: Szymon will review documentation pages and figure out what he can get done by Wednesday vs. what he needs help with.
    * Action: Andy will update docs with listing of important files. 
  * RegularTesting mock-up
    * Suggested we limit the options people have more. Maybe have a pulldown of presets with an "Other.." option that accepts custom input
    * Might be nice to have a button that provides a full listing of tests as opposed to having to click on each host (still keep host-centric as primary)
    * This is 3.5.1 or3.5 work (TBD) 
  * October meeting
    * Starting next week we need to start figuring out homework assignments for face-to-face
  * Scamper
    * Something we can explore further in the future

# August 20, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Soichi, John, Eric, Luke, Marian, Sowmya, Michael, Dan, Brian, Szymon, Shawn
  * Apologies: 

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * MeshConfig GUI
  
## Notes
  * Project Planning
    * Central Management
      * Working on docs
    * BWCTL
      * Mark Feit, new Internet2 hire, starting on Auf 31st
    * Build System
      * New EL7 repo up
      * Dan re-evaluating monitoring schedule
    * New GUI
      * Remaining 3.5 tasks should be done by Friday
    * Low cost nodes
      * Workshop success. Some shipping issues tho.
      * Investigating hardware failures
      * Will be working on docs in coming weeks
  * 3.5rc2 status
    * Reaming schanges should be done tomorrow
    * Andy has already built packages of waht is done and resolved some minor packaging issues
  * MeshConfig GUI
    * Decided to go with node.js per Soichi's plan
    * We will need to look at developing standards for choosing technologies in the future 
  
# August 13, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Trupti, Shawn, Soichi, Sowmya, Michael
  * Apologies: Szymon, Antoine, Ivan, Soraya, Luke, Brian

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * MeshConfig GUI

## Notes
  * Project Planning
    * Low attendance so did abbreviated smartsheet walkthrough
    * GUI is still on track for next week
  * MeshConfig GUI
    * Discussed a number of aspects. Still debate on whether Node.js is ok. Will discuss more next week when others are here. 
    

# August 6, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Luke, Michael, Soichi, Sowmya, Brian, Andy
  * Apologies: John H, Ivan, Dan, Antoine, Szymon

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * MeshConfig GUI (Soichi)
    * https://docs.google.com/document/d/1KR8VXFMsfTdOSsKT6SuPbwIv4XHiH0FXeomjpes71Ec/edit#heading=h.jhzv67vsp6pi
  * Regular Testing GUI (Michael)
  
## Notes
  * Project Planning
    * Central Management
      * Docs at this point. On track.
    * BWCTL
      * More or less done. On track.
    * Build/Test system
      * On track (Dan on vacation)
    * New GUI
      * NTP admin on track
      * Wireframes to be discussed later
    * Low cost nodes
      * Scott running workshop this week
  * 3.5rc2 status
    * Goal is to have everything but NTP admin by Aug 14 (next friday)
    * NTP coming week after, but can test other stuff before then
    * Should be able to still get RC out in first week of Sep. 
  * MeshConfig GUI (Soichi)
    * Soichi sent around doc
    * Maybe some open questions in general about pS and auth methods supported. Shouldn't block this effort
    * Action: Soichi, Michael and Andy are going to have some discussion on technology stack. Michael will bring to luke to talk with others about.
    * Action: Soichi will send some more open questions to list
  * Regular Testing GUI (Michael)
   * Action: Michael going to do new mock-up with ability to have multiple hosts in same test
   
# July 30, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Dan, Michael, Szymon, Ivan, Shawn, Joe B., Valentin, Andy
  * Apologies:

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * Helping UI

## Notes
  * Central Management
    * Working on docs
  * Build/test system
    * On track
  * New GUI
    * If we stick to Aug 14 can hack backend but not frontend done for NTP and auto-updates config
    * If we push a couple weeks back can have frontend for the above as well
    * Regular Testing not slated to be done until October
    * need to discuss once managers are back about what we want to do
  * Low cost nodes
    * Mostly workshop prep, on track
  * 3.5rc2 status
    * See gui discussion, need to discuss dates when we get back
  * UI help
    * Dan and Michael put together a list of UI issues that would be good to get help on and are good intros to GUI. Dan will send to list
  * Virtualization and perfSONAR
    * Shawn brought up topic. Ivan interested as well. Already a 3.6 issue. We should consider putting together a team for this at next face-to-face.
  
# July 23, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Andy, Ivan, John H., Brian, Luke, Dan, Michael, Scott, Valentin, Antoine
  * Apologies:

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc2 status
  * Testing process
## Notes
  * Project Planning
    * Central Management
      * All documentation at this point. On track
    * BWCTL
     * Nothing new, on track
    * Build/Test System
     * All testbed hosts doing auto-updates
     * Working on a few debian repo things
     * On track
    * $100 Nodes
    * On track, getting ready for demo
  * 3.5rc2 status
   * Action: Michael to put together strawman for Aug 14th
  * Testing process
   * Action: Dan with help from Andy and Antoine going to generate new test matrix and checklist(s).

# July 9, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Scott, Shawn, Hakan, Andy, Eric, Michael, Dan, Luke, Ivan, Valentin, Antoine, Brian, Joe B.
  * Apologies: Szymon

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc1
  * Security review feedback
  * SSL vulnerability

## Notes
* Project Planning
    * Central Management
     * Working on docs
     * Puppet managed node on testbed
    * BWCTL
     * On track
    * Debian
     * should have 3.5 repo up in a few days
    * Build System
     * Fixed a few things, on track
    * $100 Nodes
  * 3.5rc1
   * Number of smaller issues reported, work is in progress
  * Security review feedback
   * Consensus was to do rate limiting. No to auth.
   * Need to more generally look at rate limiting tools
   * Also talked about endpoint-less test. Action: andy create an issue
  * SSL vulnerability
   * Action: Andy to send note to leads
   
# July 2, 2015 Conference Call 3:00PM UTC/GMT/11:00AM EDT/8:00AM PDT/5:00PM CEST

  * Attendees: Dan, Michael, Andy, Brian, Sowmya, Ivan, Hakan, Scott, Szymon, Andrew, Valentin
  * Apologies: Jason, John, Luke

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc1

## Notes
  * Project Planning
    * Central Management
      * Michael has made good progress on puppet module. Andy and Michael evaluating scope of module since could be come a pretty heavy task. 
    * Debian
      * Fixing broken packages. Still issue on Ubuntu 14 that they are exploring. Hopefully just rebuilding with right Perl version.
    * Build/test system
      * Cleaned-up some build stuff
      * Ivan working on defining test verification
    * New GUI
      * Added dates for remainder of work
      * Michael will have some mock-ups in next few days of regular testing interface options
    * $100 nodes
      * Lots of discussion on OS to support in slack.
      * Lots of testing with various OSes. Hopefully by next week will have some recommendations.
      * Will look at recommendations for when no keyboard/mouse is provided and how to test
  * 3.5rc1
     * On track for Monday
  * Root SSH access
     * Discussed default on toolkit wrt to root having ssh access by default
     * Will request security review group makes some recommendations.

# June 25, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Scott, Andy, Ivan, Dan, Luke, Szymon, Shawn 
  * Apologies: Jason

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc1

## Notes
  * Project Planning
    * Central management
      * Andy working on docs still. Mas MeshConfig options almost all documented, working on a few more docs.
      * Michael out sick day, Puppet module work committed. Will send more updates later,
    * BWCTL
      * Nothing to update, in alpha testing now with everything else
    *  Debian
      * Debian port announced
      * Will look at registering debian info into LS in future update. 
    * Build system 
      * Dan got staging repo and nightly repo setup. Andy was able to populate them with all the recent alpha tags. 
    * New GUI
      * Works on current 3.5 toolkit install. Michael will send further updates when back.
    * $100 nodes
      * Scott has been out a few weeks but is back now and has updated dates
  * 3.5rc1
     * ISO sent to list early in the week
     * Dan has tested upgrade and install, they seem to work. New gui displays, test run, etc
     * Everyone encouraged to test more but so far on track for a week from Monday
  * OWAMP issues
     * Issue where OWAMP tests failing around nightly restart
     * Andy added a fix, may have helped some but appears there may still be an issue looking at http://maddash.aglt2.org/rrd
  * Leap second
     * Andy to send announcement making people aware. Should not affect perfSONAR.
# June 11, 2015 Training Conference Call **4:00PM UTC/GMT**/12:00PM EDT/9:00AM PDT/**6:00PM CEST**

  * Attendees: Jen S, Jason Z, Rick M, Scott C, Eric B, Brian T, Ben N, John H

## Agenda Topics
  * OIN Summary
  * TechX Discussion
  * Small Nodes/APAN Discussion
  * BtR Discussion
  * Upcoming Events Discussion
    * pS DeepDive in nor-cal [jason, matt, scott] (June 16/17/18)
    * TNC [brian, trupti] (June 15-19)
    * PSU CI Day [jason, Matt?] (July 22/23)
    * APAN [John/Scott] (aug 10-14)
    * RMACC [jason] - Aug 11/12/13
    * OIN in Clemson (week of August 24th)
    * Deep dive for SOX (Sept 1-3, planning meeting this week)
    * Quit/ESCC/CC-NIE (week of Sept 28th) - is this worth while?
    * Tech X?  (Did Eric Submit?)
    * OIN St. Louis (Oct 20/21)
    * OIN Texas (Dec 8/9/10)
  * AOB 

## Notes

	OIN Summary (GPN Event)
	
		Good event, had good verbal feedback.  Waiting for survey results

		pS is in the region already - so that part is covered (working w/ MORENET, KANREN and GPN already).  

	TechX Discussion

		submitted a tutorial request before deadline

			placeholder - not final

		Will this be 'auto-accepted', yes, but there isstill a question of if it can be executed.  That choice can come later.  

	Small Nodes/APAN Discussion

		John is leading on the workshop organization.  

		was an update in pS dev on software/hardware progress this week.  

		Logistics stuff
			
			room lined up, etc.

			getting the nodes there - IU installing currently, then people will be carrying on to get them there.  


		Discussion on the agenda/workflow for the training:

			installing things in the room vs. prep and doing targeted exercises

				Suggested that the amount of 'hands on' be controlled to targeted tasks.  Single day of training - don't want to get bogged down in details.  Historically this has been a challenge for people to do it all at once.  

				Just do an administrative info config + a JSON config (pre-make the JSON)

	BtR Discussion

		Rick talks about the idea - lots of topics per visit (CI, grant writing, DMZ, pS, SDN, Net+)

			Can we point people to materials - sure, they are all online:

			http://www.perfsonar.net/about/training-materials/

		Is there a stock set of slides Rick could use - yes

			http://www.perfsonar.net/about/training-materials/#High-level_perfSONAR_Overview

		Has the calendar for BtR things been updated?  John will do so

	Upcoming Events Discussion

	    pS DeepDive in nor-cal [jason, matt, scott] (June 16/17/18)

			John can't make it.  Matt, Jason, Brooklin, Scott will lead.  

			Jason working on splitting up the agenda 

	    TNC [brian, trupti] (June 15-19)

			stable as of this morning - 30 minutes of slides, some exercises on mininet.  udpmon

			udpmon on toolkit?

				question of the tool's longevity and user friendlyness

	    PSU CI Day [jason, Matt?] (July 22/23)

			Still coming together - morphing into 'other topics' more than perfSONAR, which is fine.  

			May be a 'jason only' thing if there is not much for us to do

	    APAN [John/Scott] (aug 10-14)

			See above

	    RMACC [jason] - Aug 11/12/13

			This community is taking over and doing *most* of the material for pS and DMZ, etc. (Joe Breen, Conan Moore, Pete Siemnson, Scot Colburn)

			Jason will be there, but will be more watching how things go down

	    OIN in Clemson (week of August 24th)

			Date may shift - stay tuned

	    Deep dive for SOX (Sept 1-3, planning meeting this week)

			Call on 6/11.  SOX handling logistics.  Will mimic other DeepDive events.

	    Quit/ESCC/CC-NIE (week of Sept 28th) - is this worth while?

			Reached out to organizers to see what they want.  Anticipate one perfSONAR talk, maybe not a training

	    Tech X?  (Did Eric Submit?)

			Talk on perfSONAR in the main session too? Submitted this.  Will be leads

			BoF?  PerfWG meeting may be the bof.  A special community session to complain/suggest may be worth while too

			Dev meeting on thurs

				antoine to come?  Should

				community people?

				Brian to remind on the mailing list in a couple of weeks

			video access?  Unclear
	
	    OIN St. Louis (Oct 20/21)

			TBD

	    OIN Texas (Dec 8/9/10)

			TBD

# June 11, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Dan, Michael, Luke, Scott, Sowmya, Brian, Eric, Saraya, Antoine, Ivan, Hakan, Shawn
  * Apologies: Jason (no updates), Szymon

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5rc1
  * Slack
  * Thousand Eyes
  
## Notes
  * Project Planning
    * Central Management
      * Pushed puppet module back by a week
      * Should not block release
    * BWCTL
      * No updates. At where it needs to be for 3.5rc1 release.
    * Debian port
      * Working on repo issues
    * LS scalability
      * Working on bootstrap
    * Build/test system
      * will be working with various orgs to have hosts update automatically from staging repo
    * Toolkit GUI
      * A couple more authentication things to be done end of this week
    * $100 nodes
      * Looking at running from usb drive
    * perfSONAR Bundling
      * Done 
  * 3.5rc1
    * GUI will be done this week
    * Andy will work with Dan to start tagging and building packages.
  * Slack
    * Officially decided to drop jabber
    * Will also stop commit emails from perfsonar-developer
  * Thousand Eyes and proximity service
    * Industry doing some interesting stuff
    * WLCG started using Neo4J: https://indico.cern.ch/event/382624/material/slides/3.pdf

# June 4, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Dan, Michael, Sowmya, Soraya, Brian
  * Apologies: Szymon, Antoine, Rade

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw

## Notes
  * Project Planning
    * Central Management
      * On track
    * BWCTL
      * Works with regular testing now, on track
    * LS Scalability
      * On track
    * Build system
      * On track, Dan will work with andy to make sure we use new process for RC
    * New GUI
      * On track. Michael will share live version. Also get better feel for long-term plan post-RC
    * $100 nodes
      * Scott at Nanog, more updates soon
    * Bundling
      * In testing phase, on track
 * Other stuff we talked about
   * Sowmya finalizing role information for LS
   * Group started trying Slack as Jabber replacement. Will discuss at next week's call.
   * Andy been debugging some OWAMP port range issues. Need to determine if we need to expand range or not.
   * Recapped that we decided no UDP in the future. Should possibly explore new limits that make this more feasible in the future. 

# May 28, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Brian, Luke, Dan, Michael, Andy
  * Apologies: Jason (no updates), Antoine, Rade (psUI charts improvements), Sowmya

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw

## Notes
  * Project Planning
    * Central Management
      * Andy and Michael had to shift things back a few days due to other tasks, but nothing to hold-up release
    * BWCTL
      * Andy added necessary options to integrate with regular testing. Working on adding to regular testing now and should be done next week.
      * At some point should map what we want in 2.1
    * Buld/Test System
      * On track
    * New GUI
      * On track
    * $100 Nodes
      * Ordered hosts should be here soon. Finalizing Docs and recommendations
    
## Where
Please click this URL to start or join. https://ESNet.zoom.us/j/222169727

Join from a dial-in phone:
> Dial: +1 (415) 762-9988 or +1 (646) 568-7788
> Meeting ID: 222 169 727
> International numbers available: https://ESNet.zoom.us/zoomconference

Join from a H.323/SIP room system:

> Dial: 4.34.125.155 (US East) or 4.35.64.154 (US West)
> Meeting ID: 222 169 727

For example: 222169727@4.34.125.155

# May 21, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Hakan, Luke, Dan, Michael, Soraya, Aaron, Sowmya, Antoine,Valentine, Rade, John H., Eric B. 
  * Apologies: Jason (no updates), Brian, Ivan

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.5 RC1 Scheduling
   * Issues: https://github.com/issues?utf8=✓&q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A3.5

## Notes
  * Project Planning
    * Central Management 
      * On-track
    * BWCTL
      * See late discussion
    * Debian Port
      * Working on release repo, on track
    * LS scalability
      * On track
    * Build system
      * On track
    * New GUI
      * On track for homepage by June
    * $100 Nodes
      * On track
    * Bundling
      * Working on docs, on track
  * 3.5 RC1 Scheduling
   * Big items left: BWCTL and GUI
   * BWCTL
     * Major Tasks:
       * Add interval option to BWCTL client
       * Integrate into regular testing
       * Integrate into mesh config
       * Figure out thread locking issues
     * Andy thinks you can have first 3 tasks done by next week hopefully. May push some doc tasks back.
     * BWCTL will not be default tool at first. May change depending on testing
   * GUI
     * Michael should be able to have homepage ready by mid-June
     * Admin page may not come by 3.5 final in September
   * Debian 
     * 3.4.2 RPMS to be announced at TNC. Antoine setting-up repo.
   * Andy fixed a number of issues. Others should review. 
   * Plan to have all code committed for 3.5rc1 in 3 weeks. RC1 shooting for July 7th

# May 14, 2015 Training Conference Call **4:00PM UTC/GMT**/12:00AM EDT/9:00AM PDT/**6:00PM CEST**

  * Attendees: Jason,Scott,John,Ben,Eric
  * Apologies: Trupti,Brian

## Agenda Topics

Materials Updates
Upcoming Events Discussion
    OIN in kansas city [jason] (May 27/28)
    pS DeepDive in nor-cal [jason, matt, scott] (June 16/17/18)
    TNC [brian, trupti] (June 15-19)
    PSU CI Day [jason] (July 22/23)
    RMACC [jason] - Aug 11/12/13
    OIN in Clemson (week of August 24th)
    Deep dive for SOX (Sept 22/24)?
    Quit/ESCC/CC-NIE Tutorials (week of Sept 28th) - is this worth while?
    Tech X?  (Oct 4) - is this worthwhile?
    OIN St. Louis (week of Oct 19)
    OIN Texas (Dec 8/9/10)
AOB

## Notes

    Pre-meeting discussion on perfSONAR for little nodes.  IU has a
hardware rec now - finding that CentOS 6 doesn't have support for
something that operates the USB port on this node (big problem)

        use of a different OS?  Ubuntu derivitive?  CentOS 7?

        Jason notes Scott should send somethign to dev list - since he
has no idea.  
    
    Materials Updates
    
        calendar has been updated with things below

        freshened some of the materials with new graphs

        snapshot is still stuck at march - should be this way till we
get past next oin

        archive up to date.  wlll start to remove things that are 6+
months old.  

    Upcoming Events Discussion

        OIN in kansas city [jason] (May 27/28)

            ready to go from a planning standpoint.      

        pS DeepDive in nor-cal [jason, matt, scott] (June 16/17/18)
    
            all logistics are ready on the UCSC side

            still getting the invitations out to the correct audience

            John notes he will be attending.  Jason asked him to work
w/ Matt on logistics, etc.  

        TNC [brian, trupti] (June 15-19)

            no update - but Brian and Trupti are planning.  

        PSU CI Day [jason] (July 22/23)

            not well planned yet.  KINBER/PSU thing.  Will not be a
full perfSONAR event by any means - most likely portions of a day

            Save the date for now - Jason may do alone

        RMACC [jason] - Aug 11/12/13

            FRGP is planning most of this - and will use our
materials.  Jason may go for just one day, and not present much

        OIN in Clemson (week of August 24th)

            nothing set yet - working w/ Kate Mace

        Deep dive for SOX [eric, jason] (Sept 22/24)?

            still early days.  

            Dates are not firm - but should be those listed above

            Eric wants to be involved in planning. Jason notes that
will not start for a while

            how will logistics work?

                Jason notes prior deep dives have had logistics
organized by the site - wants to keep it this way going forward too

                    Why -> less stress on our group.  We show up and
do materials.  Locals (e.g. a region, a campus) handle the reg page,
catering, local details and pay for things (keep it free).  Do not
want these to turn into a larger conference, its targeted training

                Will talk with SOX about how comfortable they are with
those things.  

        Quit/ESCC/CC-NIE Tutorials (week of Sept 28th) - is this worth
while?

            not well planned yet - unlikely that a tutorial makes
sense for this audience

        tech X?  (Oct 4) - is this worthwhile?

            Questions about the audience - is it the people who 'need'
to hear about perfSONAR?

                last year's tech x - very high level with few
engineers.  Would argue a tutorial doesn't make sense for that crowd

                changes for this year - trying to get engineers back. 
This being said - would it be 'sr.' engineers that have seen perfSONAR
talks 100 times before, or Junior engineers that would benefit from
the experience?

                    cost of reg plays into this - last time it was
$700+.  If its that expensive, a site isn't sending multiple people on
travel, and odds are they aren't sending the junior person.  Cost of
tutorial would be 'free' (e.g. no additional reg cost) - but attendees
still need to reg for conference

            Other factors that make this a challenging thing to do:

                Its on a weekend day - not desirable for presenters or
attendees

                its a long week already - sun - thurs

                Is the mixture of a social conference + tech talks +
training relevant?  Training is better done when you show up just for
training.  Will you absorb lessons when you have to contend with other
use cases?


            Actions:

                Eric will find out more about the cost, and expected
audience

                IF there is still push from above to put on a tutorial
- would recommend a 1/2 day instead of full (since it would be a pilot
if this would work).  Easier to plan, easier to deliver

                Submissions are due May 21st - only one week.  Go to
email on this.  

        OIN St. Louis (week of Oct 19)

            Not well planned yet

        OIN Texas (Dec 8/9/10)

            Not well planned yet

    AOB

        Next meeting May 28th - could cancel since its challenging for
Jason, Scott, and Eric.  Will make a call as it gets closer

# May 14, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Michael, Soraya, Rade, Shawn, Aaron, Sowmya, Antoine, Eric, Valentin
  * Apologies: Jason (no updates), Ivan, Hakan

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw

## Notes
  * Project Planning
    * Central management
      * Michael gathered more requirements for puppet module, starting to implement
      * Andy starting on docs, finished performance testing
    * BWCTL
      * Aaron doing deep dive with Dan and Andy tomorrow on code
    * Debian port
      * On track
    * LS Scalability
      * On track
    * Build/test system
      * Dan and Ivan out today, no update
    * New GUI
      * Sowmya coming on to help
    * PS UI
      * Working on some logging errors
    * $100 nodes
      * Have ordered 10 systems, working on getting them going
    * perfSONAR Bundles
      * On track
  * 3.5 RC scheduling
    * Action: Andy (and Dan once Andy bugs him) are going to take a look at the issue tracker to see what's sittinga round for 3.5
    * Action: Andy, Eric, Dan and Aaron will try to update BWCTL timeline at their BWCTL transition meeting
    * Action: Given scheduling items above and current smartsheet, will set hard target for 3.5 RC by next Thursday's meeting for discussion
   
# May 7, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Brian, Dan, Michael, Antoine, Aaron, Soraya, Ivan, Shawn, Scott C., Hakan
  * Apologies: Szymon, Jason (nothing to report)

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * Debian repository
  
## Notes
 * Central Management
   * Moved date out to 6/1
 * BWCTL
   * No update
 * Debian
   * Finishing up that work
 * LS Scalability
   * On track
 * Build/Test System
   * Hardware is in, things racked 
   * Ivan working on nagios plug-ins
 * GUI
   * Lots done, starting on regular testing
   * May pull-in Sowmya to help
 * PS UI
   * No update
   * $100 nodes 
 * Debian
   * Decided Jenkins will not sign Debian packages, leave that as manual
   * Action: Aaron will work with I2 to setup a reverse proxy to Debian and RPM repository at downloads.perfsonar.net

# April 23, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: 
  * Apologies: Andy (paternity leave), Jason (travel - no updates)

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * Global Summit meet up

## Notes

  * No meeting next week due to Global Summit
  * May 4th target for debian release, not at global summit. Maybe could talk on Tues about where things stand.

# April 9, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Andy, Brian, Aaron, Roland, Ivan, Sowmya
  * Apologies: Jason (no updates), Rade (ironing out psUI for 1.5.0 release), Antoine, Eric, John H., Dan, Michael, Luke

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * Registering "Node Type" follow-up
    * https://docs.google.com/document/d/11TbdbeDu5CJnor1ZZXF3boaGeBB0Jj0NRnbNvw2ZZ3Q/edit?usp=sharing
  * BWCTL authentication

## Notes
  * Project Planning
    * Central Management
      * Andy updated date to reflect paternity leave
    * BWCTL
      * Fixed a bunch of issues on testbed with timing
    * Debian port
      * Adding external dependencies to minor packages
    * LS Scalability
      * LS 2.0 out. I2 updated, GEANT in progress
    * Build/Test system
      * Waiting on Jeff Hagley from I2 to setup host
      * GEANT box behind a firewall. Request made to move out of security zone
      * Looking at nagios plugins for various things
      * Talking about adding interface errors on local interface. Ivan adding issue.
    * PS UI
      * Discussion on what to display as service name. Andy suggested hostname. 
    * RPM Bundles
      * Bundles almost ready for testing
  * Registering "Node Type" follow-up
    * Next step is to firm up fields. Small group will do that in a few weeks when Andy is back from paternity leave. 

# April 2, 2015 Training Conference Call 12:00PM EDT/9:00AM PDT/6:00PM CEST

  * Attendees: Jason, Scott, Trupti, Ben, Brian
  * Apologies: Eric, John

## Agenda Topics

	- Review upcoming events
		- SPAN (Clemson CC-NIE Event)
		- TNC 
		- OIN Kansas City
		- perfSONAR Deep Dive (Santa Cruz)
	- New Events?
	- Web things?
	- AOB

## Notes

	- Review upcoming events
		- SPAN (Clemson CC-NIE Event)

Jason & Matt Z attending.  Mostly k-12 and smaller universities.  Will be using basic level things. 

Will update materials website when done

		- TNC 

Goal is for 3hrs of training (not clear if this means 3hrs for all of edupert, or just 3hrs for perfSONAR topics - Trupti and Brian will figure this out)

Simulated network that SWITCH can run (mininet, shows problems, how tools work)

	Share the VMs after?  Could.  

Hands on mostly (bwctl, udpmon)

SDF meeting was held in March in Berlin - Roland presented there.  One thought that came up after this meeting was that ‘demos and training’ are valuable.  No budget for this yet - but could advertise the TNC event as being one of these - if Kurt agrees.  Trupti/Brian can follow up on that.  

	‘cap’ of the event though - want to be sure that not too many people are around, makes it harder to help in the hands on case

		- OIN Kansas City

Standard OIN event - shorter though.  Jason will be there, unclear who from Internet2.  Scott may attend as well.  May 27 and 28

		- perfSONAR Deep Dive (Santa Cruz)

Still not well planned - Jason getting details.  Somewhere around June 16th for 2.5 days.  Goals are to get perfSONAR working and debug real problems

Jason/Matt/Scott likely attendees

	- New Events?

European Commission review of GEANT (june timeframe in brussels).  Could be a place to do a demo.  

ILight regional meeting.  Jason may give a talk (not a training)

	- Web things?

Updated the snapshot

	old ones will be deleted to prevent confusion

	should add PDFs

should remove old training events after a year

CC stuff is posted - since jason didn’t hear anyone say ‘don’t do that'

# April 2, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**5:00PM CEST**

  * Attendees: Roland, John H., Dan, Michael, Rade, Brian, Aaron, Antoine, Valentin, Sowmya, Soraya
  * Apologies: Jason (no updates)

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * Releasing Debian tools early
  * Registering "Node Type" in LS
    * https://docs.google.com/document/d/11TbdbeDu5CJnor1ZZXF3boaGeBB0Jj0NRnbNvw2ZZ3Q/edit?usp=sharing
  * BWCTL authentication

## Notes

  * Project Planning
    * Central Management
      * Pushed back a week
    * Node Autoconfig
      * Task complete
      * Docs will be written as part of Central management task
    * BWCTL 
      * Ready for testing with regular_testing
      * Will deploy on testbed
    * Debian port
      * Setting up repo
      * Anotoine will write draft release management doc
    * sLS Scalability
      * Writing docs currently 
    * Build system
      * Test mesh looking better
      * will configure to use sLS
      * On track
    * New GUI
      * Some mock-ups later this week
    * pSUI
      * Testing 1.5, hopefully will have out in next week
      * will send access instructions to testing instance
    * $100 nodes
      * On track
      * IU group really interested in deploying this
  * Releasing Debian tools early
    * Covered in Antoine's update mostly
    * Need to discuss if ready to answer questions
  * Registering "Node Type" in LS
    * https://docs.google.com/document/d/11TbdbeDu5CJnor1ZZXF3boaGeBB0Jj0NRnbNvw2ZZ3Q/edit?usp=sharing
    * Brian will update document with comments
  * BWCTL authentication
    * Antoine will send mail. Ran out of time.

# March 26, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**4:00PM CET**

  * Attendees: Andy, Hakan, Aaron, Brian, Sowmya, Soraya, John H., Dan
  * Apologies: Jason (no updates), Antoine

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.4.2 postgame report
  * BWCTL authentication
  * ESCC feedback
  * Testbed
     
## Notes
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * Central Management
     * Puppet on-track
     * MA test starts next week (pushed back a couple days)
     * Overall on-track
    * Auto-config
     * Alpha RPM out
     * Working on legacy support, having some fun for NTP
     * Next step is to test new server with old client on testbed
     * Overall on-track
    * LS Scalability
     * Fixed bug with IPv6
     * New RPM built
     * Overall on-track
    * Jenkins
     * Moved stuff to GitHub
     * Overall on-track
    * New GUI
     * Sent out wire diagram
     * Overall on-track
    * psUI
     * Rade not on, overall on-track
    * $100 Nodes
     * testing going well, on-track
  * 3.4.2 postgame report
    * Small MeshConfig bug if you had old options in your file, Aaron already fixed
    * Andy will likely upload new RPM of esmond with fix for standalone esmond (does not affect Toolkits)
  * BWCTL authentication
    * Move to next week
  * ESCC feedback
    * Suggestions
     * Temporary install
     * OSX image for BWCTL
     * Cloud to Cloud testing
       * Things like AWS use NATs, this complicates things
       * BWCTL needs to do conversion internally on server
       * BWCTL clients needs option to know its external address as well
       * OWAMP might be harder
       * NDT WebSockets update
         * Google dev has patch, can get 1Gbps in one direction, 6-7Gbps in another. This is dues to websockets details
  * Testbed
    * Lots of orange, Dan noted Debian host's CPU is getting blasted. Andy has not looked at ESnet hosts in awhile.
  
# March 19, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**4:00PM CET**

  * Attendees: Andy, Shawn, Aaron, Luke, Michael, Dan, Antoine, Brian 
  * Apologies: 

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * OpenSSL bug
  * 3.4.2
   * Issues: https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3Aperfsonar+milestone%3A3.4.2
   * Dashboard: http://maddash.aglt2.org/maddash-webui/index.cgi?dashboard=perfSONAR%20Testbed
  * GitHub Migration
    * perfSONAR Organization: https://github.com/perfsonar
    * New Wiki:  https://github.com/perfsonar/project/wiki
    * Issues:  https://github.com/issues?q=is%3Aopen+is%3Aissue+user%3Aperfsonar
     * Project-wide tracker: https://github.com/perfsonar/project/issues

## Notes
 * Project Planning
   * Central Management
     * Pushed back dates a few days. 
     * Michael has puppet testbed mostly-up
     * andy had topush back MA testing because he had other studd
   * Autoconfig 
     * Finished LS reg tasks
     * One task remaining and hope to have done Tuesday
   * Bwctl
     * Tracking down odd bug with logging slowing tests. 
   * Debian
     * Github working, not much else to report. Things on track.
   * LS Scalability
     * on track according to sheet
   * Build/Test system
     * on track
     * more hosts added to mesh
     * working on repo layout
   * New GUI
     * on track
     * Working with usability expert, developing user stories
     * Working on getting NTP into esmond
   * PS UI
     * 1.4.1 rc out today
     * Hopefully have final tomorrow
   * $100 Hardware tests
     * Testing hardware, getting 1GB on a few  
   * Bundling
     * No updates, on track
 * OpenSSL bug
   * Initial assessment is that we shouldn't be affected by High stuff
   * Will re-convene at the end of the day. Hopefully redhat has announcement by then. Aaron will make sure something gets sent out (Brian and Andy in all day meeting)
 * 3.4.2
   * Will add issues to:
     * Write FAQ on cassandra settings for below spec hosts
     * Add memory of host to index.cgi JSON 
     * Add warning to toolkit spec if below memory spec to toolkit page.
   * Once the above is done we will see how the testbed does.
 * GitHub
   * Group agreed that tomorrow is flag day. We should start updating links and add messages to google code page.

# March 12, 2015 Conference Call **3:00PM UTC/GMT**/11:00AM EDT/8:00AM PDT/**4:00PM CET**

  * Attendees: Andy, Eric, Brian, Dan, Michael, Ivana, Sowmya, Valentin, Luke, John H., Palo, Antoine, Shawn , Scott Chevalier, Soraya, Aaron, Szymon
  * Apologies: Jason (at OIN)

## Agenda Topics
  * owamp as a service supporting tool (Ivana Golub)
    * Action: Will continue discussion on email
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.4.2


## Notes
  * owamp as a service supporting tool (Ivana Golub)
    * Action: Will continue discussion on email
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.4.2
    * Central Management
      * Puppet work progressing. Michael updated dates and fleshed-out tasks more.
      * MeshConfig GUI moved this summer
      * Esmond profiling moved back to next week
    * AutoConfig
      * hopefully done next week
    * BWCTL
      * need to update Release
    * Debian on track
    * sLS on track
    * test Config on track
      * Initial mesh up and running
    * UI on track
    * PS UI
      * Announced 1.4.1 to mailing list
    * $100 nodes on track
    * Bundling
      * working on endpoint bundle
  * 3.4.2
    * Closer on regular testing
    * Full install DVD still not working
    * Andy to update release notes with JSON::XS changes

# March 5, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Brian, Dan, Michael, Soraya, Eric, Ivan, Antoine, Valentin, Sowmya, Aaron
  * Apologies: Jason (on a plane), Szymon, Hakan

## Agenda Topics
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
  * 3.4.2
  * New UI
  * Test mesh


## Notes
  * Project Planning
    * Smartsheet: https://app.smartsheet.com/b/home?lx=KcuwC5QaC5XMBGBsBD6dqw
    * Central Management
      * starting up next week. End date has not changed yet. There are risks with the GUI and we have started using buffer time.
    * Auto Config
      * Hopefully finishing up next week
    * BWCTL
      * Pushing back alpha a few days
    * Debian
      * Released some test packages.
    * LS Scalability
      * Working on transitioning cache to production
    * Build
      * Have some hardware commitments, Dan setup mesh
      * Ivan has some questions about restarts
    * GUI
      * Mock-up sent
    * PS UI
      * Will update Rade's contact info
    * $100 nodes
      * Progressing
    * Bundling
      * on track
  * 3.4.2
    * Debugging issue with regular testing. Hopeful getting close to a solution. May be related to owamp restarts
  * Full DVD still giving problems
  * New UI
    * Range of topics covered from placement of services to how we do logins.
    * Also some notes about how to better add some traceroute tools.

# February 19, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: John H., Aaron, Dan, Michael, Ivan, Hakan, Eric, Brian, Andy, Antoine
  * Apologies: Jason (nothing to report)

## Agenda Topics
  * Project Planning
  * 3.4.2

## Notes
  * Project Planning
  * 3.4.2
    * Full install still being problematic, don't need to hold-up RC tho
    * Fixed a bunch of stuff
      * Regular testing and mesh config yielding duplicate tests
      * Added script to clean-up after regular testing
      * Fixed auto-updates, call to post script during new install was mishandling parameters.
      * Fixed fail2ban issue where it started sending emails
      * Michael added errors to BWCTL graphs
      * Andy testing NetInstall, if people give him go ahead by end of tomorrow, will do release Monday
  * Test Mesh
    * Will be testing Debian and CentOS together
    * Will need mesh config, dashboard etc.
    * Dan will have google doc up detailing test, and will work on getting existing nodes from IU and ESnet working
    * Will add sLS maybe in a couple months, first step is to get mesh working

# February 19 2015 pS Doc Conference Call, 12pm EST

## Attendees

```
	Jason (ESnet)
	Hans (NSRC)
	John (Internet2)
	Dale (NSRC)
	Eric (Internet2)
	Brian (ESnet)
	Ben (GRNOC)
	Trupti (GEANT)
```

## Agenda Topics

```
	Review current web presence (https://www.perfsonar.net/about/training-materials/ - Jason)
	Review Roadmap (attached - Jason)
	Calendar Project (John)
	Additional Training Opportunities (All)
	AOB
```

## Notes

```
	Dale will be at APAN/APRICOT.  Talking about perfSONAR a little bit in some sessions.  

		John will talk about engineering and testbeds.  Meeting with SINET people.  

	Review current web presence (https://www.perfsonar.net/about/training-materials/)

		out there and live, Brian sent to community lists

		eric comments - characterizing the audience is good - we can do that in the future too

		brian - approachable overview?

			see the top of the page

		say something about the branding of the slides on the main page (e.g. not strip things)

			creative commons licence, etc. (title page of the presentations)

		creative commons adoption - run it by perfSONAR steering (don't involve legal) - https://creativecommons.org/licenses/

			managers make a recommendation to adopt CCL

	Review Roadmap (attached - Jason)

		Review of the current one
		
		get it posted to the web

			sub section of the current roadmap + link to the training area

		Eric: to dale - let us know if things are missing (Hervey being out has hampered things - but that will get back soon)

			Hans: bouncing around the idea of more analysis and understanding of the results (more theory than practice). People need to understand what they are seeing

			'being able to explain a graph' - do it as a video, etc.

		Eric: add a deck that wasn't presented, but available

			TODO on what we would like see happen in a region/campus/country 'aftermath'  

			review what is up there - there is something that is close.  

		surveys - are we doing anyting to measure the effects of a workshop?

			immediate + 6/months

	Calendar Project (John)

		John has a google calendar started (BtR site visits, things we talked about, OIN)

			in his personal GMail account

			people should send gmail accounts to john

			public/private events, etc

		can we embed that in the perfSONAR web site (CMS)

	Additional Training Opportunities (All)




		Feb 26/27, Atlanta GA, Southern Partnership in Advanced Networking Workshop 1: South Carolina and Georgia (Clemson CC-NIE)

			John and Jason attending - will be using existing materials (beginner audience) but shortened to fit 4 hrs

		KINBER Webinar (Mar 4) - Jason, will be more DMZ than perfSONAR

		GPN Webinar (Mar 13) - Jason, perfSONAR topics

		GEANT Events:

			GN3+ Symposium (March?)

				Roland - will use existing pS materials and maybe a demo

			STF (March?)

				Roland - will use existing pS materials and maybe a demo

			Trupti will send a report to the list after the events on feedback.  

		Mar 18/18, Pittsburg PA, OIN

			Jason and others

		Mar 24 ESCC, Berkeley CA

			Brian will be talking about perfSONAR security only

		May 26/27/28, Kansas City MO, OIN

			Jason and others

		TNC

			Talk accepted on converged perfSONAR.  

			Dale notes there are some extra slots at the event - working with organizers to do something on emerging regions

		Deep Dive (Santa Cruz) - details emerging (June)

			Jason + maybe John/Matt
		
		NSRC Events (summer)

			Kenya

			Phillipines

		APAN (summer)

			John was approached.  No details yet.

			Dale: malasya - MYREN - associated training NSRC/pS thing (not clear yet)

			challenging to do a '2 day' event at APAN.  Do want to consider leave behind though

			Try to get the barriers to upgrading” from the locals - not important, no resources, lazy, etc,

	AOB

		poll for next call - apan is the next week and march is challenging

		hervey will be back soon from recovery.  
```

## Actions

```
	Jason to talk with Andy about NAGIOS documentation

	Jason to talk with configuration group about documentation

	John to get access to a perfSONAR node from Internet2 so he can do demos

	Jason to think about a policy document that goes with the responsibilities of running a dashboard


	Everyone to send John gmail identities for google calendar sharing

	Jason to find out about embedding a calendar in the CMS for perfSONAR

	Jason to update and post roadmap to web site with corrections from today

		Add in a ‘theory’ item

	Jason to create a generic survey in Google Docs for use at events as well as a general QA doc that can be used by presenters.  

	Brian and Eric to work on CC license adoption w/ perfSONAR Steering

	Jason to update doc page to have a disclaimer about branding.  

	Eric to review current regional slide deck to see if this fits the mark for his ‘aftermath’ thought. 

	NSRC & IU International to determine why some NRENs haven’t upgraded to 3.3 yet.  If there is something the project can do to change the language in our notices, we can do that.  

	All will self assign to the roadmap, or we will start assigning

	Jason will start to fill in ‘notes’ and pacing instructions for slides.  
```

# February 12, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Brian, Sowmya, Roland, Hakan, Eric, Luke, Dan, Michael, Andy, Soraya, Ivan, Valentin
  * Apologies: Jason (no updates to report, FWIW), Szymon, Rade (nothing new), Antoine

## Agenda Topics
  * Project Planning
  * 3.4.2
  * VM Discussion
  * Small Node Poll results
## Notes
  * Project Planning
    * Auto config started and on track.
    * BWCTL on track
    * MaDDash on track
      * Andy will add option to list other links in menu
    * Debian port - see antoine email
    * LS scalability
      * Sowmya ready for others to test, will send instructions
      * Eric looking at IU managed sLS and Singapore node
    * Build and Test system
      * Toolkit now building, working on ISOs
      * Have test platform commitments, proceeding with next steps
    * New GUI
      * Usability person lined-up, will start working with them
    * $100 Nodes
      * Survey complete. Discussion later.
    * Bundling
      * Sowmya has iptables and sysctl package
  * 3.4.2
    * Aaron, Dan, Andy all looking at full install issues. Will skip for rc if not ready by Tuesday.
    * NTP servers is non-blocking issue
  * VM Discussion
    * Group agreed document a good start
  * Small Node Poll results
    * Many interesting results. People seem more interested in more slightly capable nodes.

# February 5 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Hakan, Brian, Valentin, Jason, Rade, Antoine, Sowmya, Aaron, Eric, Michael, Dan, Luke, Shawn, Ivan
  * Apologies: Szymon

## Agenda Topics
  * Project Planning
  * 3.4.2
  * Running perfSONAR on a VM

## Notes
  * Project Planning
    * General comment that projects slip by few days. So far end dates seem OK, but need to keep our eye on it.
    * Action: Eric will contact Soraya about adding expected and actual finish dates or similar
  * 3.4.2
    * Pushed back a few remaining issues as they were non-critical
    * We are ready to build, Andy will do that today and tomorrow
    * Eric brought up question of whether we should make 3.4.2 known earlier. Group decided RC announcement serves that purpose, and we don't always know what will be in it until the end. May revisit in future.
  * Running perfSONAR on a VM
    * I2 trying to determine what subset of data is useful
    * Lots of questions about what is safe to expose, what is useful to expose
    * Antoine noted this also came up at last workshop. Another approach was to certify VM environments that run well.

# February 5 2015 pS Doc Conference Call, 12pm EST

## Attendees

```
	Trupti (GEANT)
	Jason (ESnet)
	John (Internet2)
	Brian (ESnet)
	Eric (Internet2)
	Jen (Indiana)
```

## Agenda Topics

```
	0) Agenda Bash
	1) Update on upcoming training sessions. (Even very tentative).
	2) Update on development of training materials (roadmap).
	3) Feedback from trainers on tools. (Any feature requests from recent training sessions?)
	3) Strategic discussion on where we want to target training.
```

## Notes

```
	Who runs these meetings? TBD.  Eric will today, maybe jason later

		Won't be an hour, won't be all the time

		Purpose - talk about training events, so we can coordinate.  Talk about materials, so we can share

	Preliminary comments:

		Materials will live online: http://www.perfsonar.net/about/training-materials/

		Existing set of training materials finished early Jan that included:

			Basic to intermediate levels of instruction (hands on expected) in how to get things running

			Use cases

			regional collaboration
		
			maddash

		Why aren't these up there now?  Two reasons:

			1) need to make a content neutral (e.g. no event metadata) versions that incorporate some of the changes.  Consider these 'living' documents

			2) need to carve out an area for past event materials (box/google folder?  just static links?  not sure yet)

				After each event, the static (dead) documents life here until time stops

		'Hiding' material vs deleting it

			Some discussion on if events just take the basic set of slides - and then 'hide' things that are not needed.  

			Some concern about if that would cause confusion.  Will research it.  

	Lets talk events:

		Feb 26/27, Atlanta GA, Southern Partnership in Advanced Networking Workshop 1: South Carolina and Georgia (Clemson CC-NIE)

			John and Jason attending - will be using existing materials (beginner audience) but shortened to fit 4 hrs

		Mar 18/18, Pittsburg PA, OIN

			Jason and others

			OIN likes using 'OIN' branded materials.  There are two ways we can address this:

				1) make it so the conversion from pS to OIN is easy (not hard in PPT)

				2) Get permission to just use perfSONAR branded materials from the overlords

		Mar 24 ESCC, Berkeley CA

			Brian will be talking about perfSONAR security only

		May 26/27/28, Kansas City MO, OIN

			Jason and others

		GLIF?  Doesn't make much sense

		I2GS?  Also hard to do this one due to the length of the event and not the right crowd

		TERRENA?  Trupti didn't know what was planned, but can ask.
		
		NSRC Events (summer)

			Kenya

			Phillipines

		APAN (summer)

			John was approached.  No details yet

		Tech X - If there is a tutorials track? Eric will ask 

		BTR Events

			John will send what he has planned

		SC15 - want to avoid

	Calendar?
		Want to be careful with this - we need a public/private view

			Public - for events that are confirmed

			Private - for things that are not confirmed and/or closed off (OINs)

		Jason envisions a google calander:

			Integrate with the web site - we are all owners

			We can add things as we need to, and make them 'private' so that the public view doesn't reveal the info

		John will investigate

	Topics that need materials still

		NAGIOS (advanced and basic)

			Need to also generate documentation for pS project as a part of this

		Configuration managers (CFEngine, Puppet, etc)

			Work with IU folks that are doing this for pS

		perfSONAR-UI

			EU side of house needs to work on this one

		pS for different actors

			viewpoint of a CIO, commercial entity, etc..  Talk about ROIs and all that other stuff that these parties care about.  

	Timeline doc

		Needs to be revised to add new people

		Move the priority of actors things (immediate use)

		assign people to other tasks

		slip things in march/feb to later (busy couple of months)

	Other things learned from previous 2 events:

		Timing and pacing need to be worked on (especially for those that are not familiar)

			add in bumpers to the slides to pause the action 

		Notes for each slide - since not everyone is Jason

		Each presenter needs access to a 'live' machine to do demos.  IU people can access IU machines, ditto for ESnet.  Internet2 folks don't have access to observatory anymore.  John needs to find a host he can log into to do demos.  

	Feedback from attendees

		How do we get feedback to the project?

		Jason has taken notes, then transcribes them and sends to dev list (Release manager can yay/nay them)

		We need a permanent survey mechaism - send to group immediately after each event and poke them once or twice for answers

			Survey monkey?  IU/Internet2 have accounts - ESnet doesn't

			Google docs are easy to manage too and may be prefered

		John to investigate - then we can make general questions as a group

	Jason @ Quilt

		not a perfsonar talk - more about engagement

		'what about setting up dashboards'

			it will be mentioned, its not the focus though

			not the right crowd to talk policy - that comes later
```

## Actions

```
	Jason to see how to handle OIN vs. pS materials

	Eric to find out if there is a tutorial track at tech x

	Jason to experiment with slide hiding and PDF output

	Trupti to ask Roland/Domenico about TERRENA activities

	John to send BTR events that are planned

	John to investigate a google calendar for tracking

	Jason to update timeline document

	Jason to talk with Andy about NAGIOS documentation

	Jason to talk with configuration group about documentation

	John to get access to a perfSONAR node from Internet2 so he can do demos

	John to investigate survey monkey

	Jason to think about a policy document that goes with the responsibilities of running a dashboard
```

# January 29, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Ivan, Brian, Dan, Michael, Hakan, Szymon, Eric, Valentin
  * Apologies: Roland (on the road, presenting perfSONAR to MD-VPN), Rade and Antoine (on the road, the same meeting as Roland), Aaron (Sick Day), Jason & John (@ perfSONAR Deep Dive)

## Agenda Topics
  * Project Planning
  * 3.4.2
  * Automation Discussion (Ivan)

## Notes
  * Project Planning
    * Things mostly on track.
    * Dan needs hardware commitments soon. Not currently a problem but may be in the future.
    * Action: Michael working to identify usability group and will update timelines if needed
    * Action: Andy will add MaDDash testing and release
    * Acion; Sowmya will check packaging dates
  * 3.4.2
    * Action: Look at issue tracker and have stuff done by next week's call.
  * Automation Discussion (Ivan)
    * IU volunteered to host Nagios
    * Internet2 and ESnet will provide some test hosts
    * Lots of details to be worked out still, but broader picture coming together

# January 22, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Aaron, Roland, Szymon, Antoine, Ivan, Rade, Sowmya, Valentin
  * Apologies: Jason, Brian, Eric, Luke

## Agenda Topics and Notes
  * Project Planning
    * MaDDash
      * MaDDash 1.2 ready. Finished docs right before call.
      * Moved dates back on last few items that don't affect MaDDash code 2 days (didn't account for MLK and some other interruptions)
    * Debian
      * Working on esmond, Andy will work with Valentin to get around issues
    * Build System
      * Ivan will give presentation next week on automation. See slides in email.
    * UI re-design
      * Dates are up-to-date
    * pS UI
      * Updated spreadsheet, sending 1.4 release announcement
      * Working on esmond integration next
    * $100 nodes
      * Sent survey out
  * 3.4.2 release?
    * Group thinks its may be a good idea, lets hammer down details over next week and try with new build system.

# January 15, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Eric, Soraya, Von, Dan, Michael, Luke, Aaron, Brian, Rade, Shawn, Syzmon, Antoine, John H.
  * Apologies: Jason

## Agenda Topics
  * Security Assessment Discussion (Von Welch and Barton Miller)
  * Project Planning

## Notes
  * Security Assessment Discussion (Von Welch and Barton Miller)
    * Von on grant to help NSF on cybersecurity
    * Large software development project, but want to minimize work required to keep secure and up-to-date for users
  * Have standard software dev concerns, some of the "appliance" concerns are new ground
  * If box gets compromised, people may not want to lose data
  * Some deployments centrally managed and closely monitored by OSG
  * Main goal is to keep security admins at end sites happy
  * Next steps: Von will evaluate it and get back with suggestions. There might be multiple subprojects:
    1. Software dev best practices
    1. Keeping appliances safe
    1. Walkthrough of vulnerability handling
  * Project Planning
    * Reviewed spreadsheet
    * Aaron will fill out BWCTL
    * Rade will fill-out PS UI
    * Dan may push out some dates on hardware
  * Stale node
    * Can ask lookup service what versions are
    * Would like to know how much a host is used potentially. Ideas included having bwctl report when a test is run to a central server or getting info on regular tests from MAs
    * Andy complained about using the word "value" and trying to equate that with "staleness" or "how many tests are being run"
  * MaDDash
    * Eric shared that at I2 interested in a way to better visualize sparse meshes. Andy agrees that it would be a good thing to look at in 2.0

# January 8, 2015 Conference Call 4:00PM GMT/11:00AM EST/8:00AM PST/5:00PM CET

  * Attendees: Andy, Kurt, Roland, John, Ivan, Jason, Aaron, Brian, Joe B., Eric, Soraya, Luke, Dan, Michael, Sowmya
  * Apologise: Szymon

## Agenda Topics and Notes
  * GN4 Multi-domain Monitoring Task
  * Project Planning
    * Reviewed road map
    * Comments about some of biz model working
    * Debian might be ready by 3.5
    * Eric will add some wording about risks
    * Some questions about 6mos cadence between 3.6 and 3.7 need to change
    * Action: Project leads should update spreadsheet before weekly meetig. Soraya will setup reminder.
  * TBD