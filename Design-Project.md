A project is just a group of related games.  Sounds simple enough but thinks quickly get complicated.  Projects include tournaments and seasons.  Grouping projects together is challenging and outside the scope of this page.

In most cases, I have been managing project data via yaml files.  Easy enough to edit, yaml files allow for the adhoc nature of project data.  But I really need to formalize the data structure and get it into a database.

    Project
      projectId: unique but readable
      status:
      state:
      federation: AYSO, USSF, NFHS etc
      titleView:
      rules:
      service: Ties in calculators and such

    ProjectSlug
      projectId:
      slugKey:  Shortened way to lookup project, kicks kicks2016 1001 etc
      slugView: For pick list
      slugType: Just shows how quickly things can get out of control

    ProjectLevel
      projectId:
      levelId:  - Globally unique AYSOU10GCore
      levelKey: - Unique within a project, human readable, U10GCore
      levelKeyView: U-10G Core
      programId: - AYSOCore, AYSOExtra
      genderId: 
      ageId:     - U10, no real need for AYSO here as ages are the same for USSF
      divisionId:
      views: - For choice lists?

The levelKey is used by PoolTeam and RegTeam mainly for searching.  Actually had a levelKey in 2014 implemented using a yaml based repository.  Never did make a clean interface to it for querying.  Various reasons for this.

For 2016 just exploded the level fields directly into PoolTeam and RegTeam.  Worked okay but having these multiple field duplicated was always a bother.  The goal is to have a clean ProjectFinder that can be injected into other finders.

Which in turn raises the issue of dependencies.  

Do I want the GameBundle to be directly dependent on the ProjectBundle?

Should I even use different bundles?  How realistic is it to share ProjectBundle with different apps?

For 2014 I tried to use events to avoid direct dependencies.  Worked but was awkward at best. Probably want a ProjectFinderInterface which would allow adjusting the implementation.  

Project data is complex but seldom changes.  Having a project database accessed via an api on a different server is the real goal.

    ProjectLocation
      projectId
      locationId: Same physical field shared across multiple projects
      locationKey: Typically a field, Merrimack 01 but could be soccer central or a field marshal tent
      locationView:
      locationViewShort:
      role: field, station, soccer_central, parking etc
      venueKey:
      venueKeyView: etc

    ProjectVenue: Don't get carried away here
    PhysicalVenue:

For a particular project we want to customize the views for venue and fields.  At the same time, want to link then to global physical objects that remain the same from one project to another and often shared in real time between different projects.  For example, during the kicks tournament at Merrimack, there will often be state games going on at the same time.  Need to prevent conflicts.

Raises the question of how to manage physical resources.  Probably need a PhysicalBundle as well as another physical database.  More queries though it should not need to be accessed very often?  Comes back to how multiple projects sharing the same resources are organized.

    ProjectDate - Discrete dates when applicable
    ProjectAvailability: List of availability slots
    ProjectRole: Various thing people might do (referee, coach, volunteer etc
    ProjectRegistration: Options like shirt size, traveling from, hotel needed, travel with etc
    ProjectService: Controls which services are used for calculators and such
    ProjectTemplates: Templates for instructions, welcome messages, etc.  cms alert.

Lots and lots of entities.


