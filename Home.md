# Welcome to the E1039 software wiki!

You can search for words in this Wiki page by entering the words like "in:body your search words" in the top right box.

## Getting Started

If you are new to the E1039 software, you might first follow [this page](https://github.com/E1039-Collaboration/e1039-wiki/wiki/first-simulation) to go through the generation and analysis of simulated events.  You might then go through the key documents listed below.  They are probably too much for you at present, but should be useful in future if you remember these documents exist.


## Standard E1039 Software Environment

The standard version of the E1039 software framework is available on all E1039 servers.
It includes ROOT, GEANT4, LHAPDF, PYTHIA8 and E1039-specific programs.
You can use them _by writing the following commands in your `~/.bashrc` file_ or manually executing them;
```
if [ -e /exp/seaquest/app/software/osg/software/e1039/this-e1039.sh ] ; then 
    source /exp/seaquest/app/software/osg/software/e1039/this-e1039.sh
elif [ -e /data2/e1039/this-e1039.sh ] ; then
    source /data2/e1039/this-e1039.sh
fi
```

## Key Documents

If a topic is listed here, everyone who works on the topic is expected to first read the document linked.

* Software framework for E1039 data: Fun4All
    - [E1039 Fun4All Simulation/Analysis Tutorial](https://seaquest-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=8450)
* Structure and meaning of E906/E1039 data variables
    - [Run/spill/event data](/E1039-Collaboration/e1039-wiki/wiki/data-variables)
    - [Reconstructed data](/E1039-Collaboration/e1039-wiki/wiki/event-reconstruction)
* Online data handling
    - [Slow control of target](https://wiki.shanti.virginia.edu/display/General/Slow+Controls+Software)
    - [Slow control system](/E1039-Collaboration/e1039-wiki/wiki/slow-control-system) &mdash; except the target-related devices
    - [Global Status Monitor](/E1039-Collaboration/e1039-wiki/wiki/global-status-monitor)
* [Online analysis](https://github.com/E1039-Collaboration/e1039-analysis/tree/master/AnaRealDst) = Analysis of real data
    - [AnaRealDst](https://github.com/E1039-Collaboration/e1039-analysis/tree/master/AnaRealDst) --- An example of analysis codes for real data
    - [Online Monitor for Main DAQ Data](https://github.com/E1039-Collaboration/e1039-wiki/wiki/main-daq-online-monitor)
* Offline analysis = Generation & analysis of simulated data
    - [Get Started](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Get-Started-on-SpinQuest-Simulation)
    - [Analysis code](https://github.com/E1039-Collaboration/e1039-analysis/tree/master/SimChainDev)
    - [[Offline version of e1039-core|e1039-core-offline]]
    - [[How to use CVMFS directory|cvmfs-usage]]
* [Job submission to grid](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Submit-jobs-to-the-grid)
    - [Data file on GRID](https://github.com/E1039-Collaboration/e1039-wiki/wiki/data-file-on-grid)
    - [Usage of Disk Storage](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)
* Installation and update of E1039 software framework
    - E1039 resource
    - [Offline share directory](https://github.com/E1039-Collaboration/e1039-wiki/wiki/e1039-share-offline)
    - [Offline core directory](https://github.com/E1039-Collaboration/e1039-wiki/wiki/e1039-core-offline)


## Quick links
* [E1039 simulation tutorial 2019-04](https://github.com/E1039-Collaboration/e1039-wiki/wiki/E1039-simulation-tutorial--201904)
* [How to run event display](https://github.com/E1039-Collaboration/e1039-wiki/wiki/How-to-run-event-display)
* [Fun4All Tutorial at the E1039 Collaboration Meeting - 2018-11](https://github.com/E1039-Collaboration/e1039-tutorial/tree/master/cm1811)
* Fun4All framework and simulation introduction [pdf](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/fun4all-tutorial.pdf)
* GitHub workflow [pdf](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/github-tutorial.pdf)
* [Work with GitHub](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Work-with-GitHub)
* [Build your own module](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Build-your-own-module)
* [E1039 Doxygen](https://e1039-collaboration.github.io/e1039-doc/index.html)
* [E1039 Github](https://github.com/E1039-Collaboration)
* [Geant4.10.1 User Guides](http://geant4-userdoc.web.cern.ch/geant4-userdoc/UsersGuides/ForApplicationDeveloper/BackupVersions/V10.1/html/index.html)
* [Slow Controls](https://wiki.shanti.virginia.edu/display/General/Slow+Controls+Software)
* [Mounting cvmfs](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Mounting-cvmfs)
* [To-Do List](https://github.com/E1039-Collaboration/e1039-wiki/wiki/To-Do-List)
