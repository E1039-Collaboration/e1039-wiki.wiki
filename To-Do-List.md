# Online Part

Managed by Kenichi.
Details of each item are described in [DocDB 6851](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=6851).

## Mandatory by the start of beam time
1. Documentation for shifter & subsystem expert
    - Decoder commands for shifter
    - ~~OnlMon subsystem code for expert~~
    - Analysis code
1. ~~Record IDs of parameter sets onto DST~~
1. Enable everyone (e.g.~shifter) to run & kill the decoder process
1. Decide how to handle the info from spill counter, slow control, Scaler DAQ & Beam DAQ
1. Bring up the system-status watcher
1. ~~Establish the procedure for updating the OnlMon subsystem code~~

## Desired
1. Decide to use the shifter log or not
1. Add more viewers to Data-Summary Page
1. Implement the special modes of OnlMon
1. Add more utility functions for analyses
1. Improve the event display


# Offline Part

## Short-Term Goal
* Construct a realistic E1039 configuration in the simulation 
* And evaluate the anticipated accuracy of our Drell-Yan asymmetry measurement
* By the end of year 2019.

## Urgent Tasks
* ~~Implement E1039 Vertex Generator~~
* Set up the correct target geometry
* Update the insensitive subsystem for E1039
* Make simulation conditions flexible in tracker and analyzer
    - Trigger condition ... using no roadset, a new roadset, etc.

## Future Tasks
* Import E906 Physics Generator
* Optimize cuts for the new target position
* Implement a finite efficiency and resolution into the digitizer
* Implement a Minimum Bias generator (which needs more faster version with filters, eg. Event filtering)
* Improve the running speed of the tracking