Welcome to the nav2016 upgrade wiki

Main Steps: 
1- Upgrade Database
2- Upgrade Application objects
3- Upgrade Data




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



