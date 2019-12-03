# Online Part

Managed by Kenichi.
Details of each item are described in [DocDB 6851](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=6851).

## Mandatory by the start of beam time
1. Documentation for shifter & subsystem expert
    - ~~Decoder commands for a shifter~~
    - ~~OnlMon subsystem code for expert~~
    - Analysis code
1. ~~Record IDs of parameter sets onto DST~~
1. ~~Enable everyone (e.g. shifter) to run & kill the decoder process~~
1. ~~Decide how to handle the info from spill counter, slow control, Scaler DAQ & Beam DAQ~~
    - Main DAQ receives spill ID from `spillcounter.py` (as done in E906).
    - Main DAQ does _not_ receive any info from slow control, Scaler DAQ nor Beam DAQ.  All info is accessible in the analysis level via the e1039-core package.
1. ~~Bring up the system-status watcher~~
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
* By the end of the year 2019.

## Urgent Tasks
* ~~Implement E1039 Vertex Generator~~ (Abinash)
* Set up the correct target geometry (?)
* Update the insensitive subsystem for E1039 (Abinash)
* Remove from the tracker the trigger-road matching and create a calibrator for it. (Kenichi)
    - Other functions to be factored out??

## Future Tasks
* Import E906 Physics Generator (work in progress, Abinash) 
* Optimize cuts for the new target position
* Implement a finite efficiency and resolution into the digitizer
* Implement a Minimum Bias generator (which needs a faster version with filters, eg. Event filtering)
* Improve the running speed of the tracking
* Detector Alignment 
