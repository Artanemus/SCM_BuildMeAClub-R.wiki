## Version Information

### V2.0.0.0

This will have major changes to the members schema. Fundamental changes that push the model towards multi-club support. This is required to prepare for the SCM-Carnival application. If you run 'summer LCM' and 'winter SCM' sessions then you will be interested in these changes. Will I write an SCM_UpdateDatabase app for this model - don't know - seems like a lot of work. What are your thoughts?

### V1.5.3.0

This version introduces **Teamed Events**. SwimClubMeet_32bit_v1.7.0.0 will be released to reveal this feature. I may implement database triggers in this version of the model. (Generally I like to handle this in the application code.)

Additional attributes (IsArchived, CreatedOn) for tables ContactNum and House.

Special attribute EnableSimpleDisqualification (ON), EnableMemberShipStr (OFF) in table SwimClub.

Table MembershipType renamed to SwimmerClass and schema change. Now parented to SwimClub. (Let you sort entrants, for heats, on classification type.)

### V1.5.2.0

This version has scheduling for events, club logos, additional house attributes, modified object permissions, FINA's disqualification codes and improved relationship names. 

SwimClubMeet_32bit_v1.5.5.2 and above will run on this version. All other SCM apps, as of 26/03/2023, will run on this version. 

NOTE: Disqualification codes will not appear in any SCM app. (SwimClubMeet_32bit_v1.6.0.0, SCM_Marshall_64bit_v.2.2.0.0, etc. are required to use extended disqualification codes. As of 02/06/23 these releases are a WIP)

### V1.5.1.1

This version fixed a few issues that 'I got wrong'🤔. Minor fixes. Mostly to do with 'BITS' assigned to 'ALLOW NULLS'. Plus some scalar functions were optimized.

SwimClubMeet_32bit_v1.5.5.2 is happy to run on this version, even though not all the DB fields are available. (It has additional routines to test for the existence of features. If they aren't found then they won't be reveal in the UI.) All other SCM apps, as of 02/06/2023, will run on this version.

### V1.5.1.0

This was the first official GitHub release of the SwimClubMeet database. The SCM project had already been running for over two years, prior to being made public on GitHub.

### V1.0.0.0

When I first wrote the application and gave it to my local swimming club the app didn't have a version number. As time went by, more clubs and schools asked if they could use the application. At this point I was handling the updating of each version with individual update scripts. V1.0.0.0 is the apps birth.  

