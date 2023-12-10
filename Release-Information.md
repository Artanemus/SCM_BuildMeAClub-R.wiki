## Version Information

## Database and application match-up

|DB version|NOTES|SwimClubMeet|Marshall|TimeKeeper|Nominate|Member|LeaderBoard|MoreReports|Carnival|
|----------|----|------------|--------|----------|--------|------|-----------|-----------|-----------|
|1.0.0.0 | Birth of app 2019 | 1.0 | | | | | |
|1.1.5.0 | GitHub release | 1.4 (1.5.5.0) | | | | | |
|1.1.5.1 | New heat navigation bar | 1.5 (1.5.5.1) | | | | | |
|1.1.5.2 | FINA codes + scheduled events| 1.6 (1.5.5.2) | | | | | |
|1.1.5.3 | Team events | 1.7 (1.5.5.3)| | | | | |
|1.1.5.4 | Report builder + import/export |  | | | | | |
|1.1.5.5 | Pool timing pad integration |  | | | | | |
|2.0 | Multi-Club & Carnival support |  | | | | | |
|


### V1.1.5.3

This version introduces **Teamed Events**. Additional attributes (IsArchived, CreatedOn) for tables ContactNum and House. Special attribute EnableSimpleDisqualification (ON), EnableMemberShipStr (OFF) in table SwimClub. Table MembershipType renamed to SwimmerClass and schema change. Now child of SwimClub. (Let you sort entrants, for heats, on classification type.) The MSSQL SwimClubMeet database model is assigned the version 1.1.5.3 in the SCMSystem table.

### V1.1.5.2

Scheduling for events, club logos, additional house attributes, modified object permissions, FINA's disqualification codes and improved relationship names. The MSSQL SwimClubMeet database model is assigned the version 1.1.5.2 in the SCMSystem table.

### V1.1.5.1

This version fixed a few issues that 'I got wrong'🤔. Minor fixes. Mostly to do with 'BITS' assigned to 'ALLOW NULLS'. Plus some scalar functions were optimized. The MSSQL SwimClubMeet database model is assigned the version 1.1.5.1 in the SCMSystem table.

### V1.1.5.0

This was the first official GitHub release of the SwimClubMeet database. The SCM project had already been running a local swimming clubs for over two years. The MSSQL SwimClubMeet database model is assigned the version 1.1.5.0 in the SCMSystem table.

### V1.0.0.0

When I first wrote the application and gave it to my local swimming club the app didn't have a version number. As time went by, more clubs and schools asked if they could use the application. At this point I was handling the updating of each version with individual update scripts. V1.0.0.0 is the apps birth.  

