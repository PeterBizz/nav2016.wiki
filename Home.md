Welcome to the nav2016 upgrade wiki

Main Steps: 
0- Prepare your stuff
1- Upgrade Database
2- Upgrade Application objects
3- Upgrade Data

Prepare
 - [HotFix might be needed](https://mbs2.microsoft.com/Knowledgebase/KBDisplay.aspx?scid=kb;EN-US;2804640#appliesto)

Upgrade Database: 
 - Prepare
  *  Backup  / * app objects / * License / * Sync Tenants
  *  Install NAV 2016 Developer
 - Convert
  * Open NAV 2016 the old database
  * Setup instance, security running server instance :Db_Owner. 
  * Sync-NavTenant –ServerInstance <ServerInstanceName>  ( schema synchronization) 
 - After convert
  * Put add inns in add inn folder
  * recompile all objects, solve errors. 
  * upload customer License


       



Steps for the upgrade application objects.
- Get Original NAV Version Objects + VAR objects --> BASE
- Get Current Live Objects --> LIVE
- Get Delta DeltaLIVEBASE
- Get Update NAV Version Objects     UPDBASE
- Get VAR Objects for all components UPDVAR
- Create Target UPDBASE + UPDVAR   TARGET
- Merge TARGET with DELTA
- Determine Table changes
* Determine Update procedure for changed tables, use NAV Upgrade Codeunits and NAVCOMP Upgrade Process.

- Upgrade Database



