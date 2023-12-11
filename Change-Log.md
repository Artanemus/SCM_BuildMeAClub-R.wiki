
Always synchronize the SCM applications to the database version being used!

See the BuildMeAClub Wiki for info on matching-up the correct SCM application with the right SCM database. [WIKI: Version Info](https://github.com/Artanemus/SCM_BuildMeAClub-R/wiki/Version-Info).

---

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

---

## Changes In Detail

### SCM_BuildMeAClub_64bit_v2.0.1.1 2023/12/10

- Universal installer for all SwimClubMeet databases for MS SQLEXPRESS.
- New button to select the version to build.
- New Sub-Folder `\BMAC_SCRIPTS\` located in application installation folder. This sub-folder contains all SQL scripts for all database versions. (As of release date.)

---

### SCM_BuildMeAClub_64bit_v1.5.3.0 2023/12/04

It builds a SCM database version **1.1.5.3** `(base1:ver1:major5:minor3)`.

- Pre-release ALPHA. (Not released to GitHub.)
- This version of the database is designed to run with SwimClubMeet v1.7.

---

### SCM_BuildMeAClub_64bit_v1.5.2.1 2023/12/01

- Created single SQL script to build database. (Verified.)
- Application build number (1) shown in UI.
- Modified license display text.
- GNU v3 license RTF file added.
- ReadMe.txt, script changes.
- This version of the database is designed to run with SwimClubMeet v1.6.

---

### SCM_BuildMeAClub_64bit_v1.5.2.0 2023/06/03

It builds a SCM database version **1.1.5.2** `(base1:ver1:major5:minor2)`.

- Additional fields added to database needed for new features.
- dbo.ContactNum : new field IsArchived.
- dbo.DisqualifyCode : new table
- dbo.DisqualifyType : new table
- dbo.HeatIndividual : new field DisqualifiedCodeID
- dbo.HeatTeam : new field DisqualifiedCodeID
- dbo.House : new field LogoType
- This version of the database is designed to run with SwimClubMeet v1.6.

---

### SCM_BuildMeAClub_64bit_v1.5.1.3 2023/11/26

- Created single SQL script to build database. (Verified.)
- Application build number (3) shown in UI.
- Modified license display text.
- GNU v3 license RTF file added.
- ReadMe.txt, script changes.
- This version of the database is designed to run with SwimClubMeet v1.5.

---

### SCM_BuildMeAClub_64bit_v1.5.1.2 2023/11/25

- Fixed missing ScheduleDT (DateTime) field in dbo.Event.
- This version of the database is designed to run with SwimClubMeet v1.5.

---

### SCM_BuildMeAClub_64bit_v1.5.1.1 2023/03/24

- Fixed onus component reserved word allocation.
- Fixed multi-login attempts. Dialogue not responding.
- This version of the database is designed to run with SwimClubMeet v1.5.

---

### SCM_BuildMeAClub_64bit_v1.5.1.0 2023/02/01

SCM_BuildMeAClub v1.5.1.0 is re-written in Pascal.

It builds a SCM database version **1.1.5.1** `(base1:ver1:major5:minor1)`.

- Fix scalar function. `dbo.IsMemberNominated.UserDefinedFunction.sql`
- Fixes SCM_Administrator, SCM_Marshall and SCM_Guest roles and permissions.
- Creates new field: `SwimClubMeet.dbo.Member.IsSwimmer` (BIT)
- This version of the database is designed to run with SwimClubMeet v1.5.

---

### SCM_BuildMeAClub_x64_v1.1.0.0 2022/06/25

The official GitHub release version of the SwimClubMeet database. SCM_BuildMeAClub v1.1 is written in C++.

It builds a SCM database version **1.1.5.0** `(base1:ver1:major5:minor0)`.

- SCM's GitHub birthday 🎂.
- This version of the database is designed to run with SwimClubMeet v1.4.

---


