# Slow Control System

This page overviews the user-level components of the E1039 slow control system.  Each component is explained in details separately, hopefully.

## List of Monitored Variables

Reference?

## Online (i.e. Real-Time) Monitor

E1039 uses [CS-Studio](https://controlsystemstudio.org/) to display the real-time values of monitored variables.

* Information for shift crew?
* Information for subsystem expert?


## Alarm Monitor

E1039 uses [EPICS Alarm Handler](https://epics.anl.gov/extensions/alh/) to issue alarms.

* Information for shift crew?
* Information for subsystem expert?


## Offline Analysis

Offline analyses of the slow control variables can/should read TSV files, which preserve precise readout times of monitored variables.
Web-browser-based UI is available in the [data-summary page](https://e906-gat1.fnal.gov/data-summary/e1039/):
* [ACNET](https://e906-gat1.fnal.gov/data-summary/e1039/slow-cont-acnet.php)
* [Hodo HV](https://e906-gat1.fnal.gov/data-summary/e1039/slow-cont-hodohv.php)
* [Cham HV](https://e906-gat1.fnal.gov/data-summary/e1039/slow-cont-chamhv.php)
* [Hall Env](https://e906-gat1.fnal.gov/data-summary/e1039/slow-cont-hallenv.php)

These are under development.
Improvement in UI and similar pages for the other subsystems will be made.


## Information for Slow-Control Expert

* MEDM?

## Reference

Wanted.

