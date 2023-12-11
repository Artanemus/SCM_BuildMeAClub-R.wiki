## How to do a manual build of the SwimClubMeet database

***

All build scripts are help in the SCM_ERStudio BMAC_SCRIPTS folder. This is a private repository. To obtain these scripts...

#### Method 1
- Install the latest version of SCM_BuildMeAClub.
- After install, navigate to `#PROGRAMFILES#`\Artanemus\BuildMeAClub\BMAC_SCRIPTS.
- Here you will find individual folder containing SQL scripts of various SwimClubMeet database versions.

#### Method 2
- Become a tier 1 sponsor of the SCM Project and receive the latest ERStudio version and SQL scripts. 

***
#### MANUAL INSTALLATION STEPS

- Run **Miscrosoft's SQL Server Management Studio** (MSSMS). 
- Check that the SwimClubMeet database isn't already installed on MS SQLEXPRESS.  (wit: view MSSMS navigator panel.)
- In explorer, navigate to the correct sub-folder within the BMAC_SCRIPTS folder. (wit: Select the version to install.)
- NOTE: The most recent versions now have a single SQL script. Drag and drop the script onto **MSSMS** desktop. 
- Run the script by clicking the execute button.
- Done

For older versions of the database that have many SQL scripts.
- Ensure the SQL scripts are sorted alphabetically.
- Drag and drop each script individually onto **MSSMS** desktop. And then run that script.
- Repeat until all scripts have been executed. 



