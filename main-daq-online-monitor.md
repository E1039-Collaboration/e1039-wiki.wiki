# Online Monitor (OnlMon) for Main DAQ Data


This page explains the procedure for modifying/adding a component of the OnlMon Subsystem module.

## Prerequisite 

The OnlMon system is based on the Fun4All framework for the event processing.
If you have never used the Fun4All macro and the `SubsysReco` module, please first try `e1039-analysis/AnaRealDst` for example.
You should be able to modify one of the modules (like `AnaHodoHit`), rebuild the source code and execute `Fun4All.C`.

The code structure of the whole OnlMon system is explained in [e1039-core/online/onlmonserver/README.md](https://github.com/E1039-Collaboration/e1039-core/blob/master/online/onlmonserver/README.md).
Please take a look at the first two sections:
 * OnlMon Client
 * Development of OnlMon-Client Class by Subsystem Group


## Preparation

You first fork or synchronize the latest version of the `E1039-Collaboration/e1039-core` GitHub repository.
You will modify or add a class under `e1039-core/online/onlmonserver/`, test it and create a pull request.

You then login to `e1039gat1` and clone your forked repository at `~/e1039/git/yours/e1039-core` for example.
It should be better that you create a branch for development (`devel_onlmon`) as follows;

```
ssh e1039gat1.fnal.gov
cd e1039/git/yours
git clone git@github.com:yours/e1039-core.git
cd e1039-core
git checkout -b devel_onlmon
```


## Modification or Addition of OnlMon Client




Below is the recommended procedure for updating the OnlMon code.

1. Make a new branch on GitHub and modify it.
1. Run a test, as instructed below.
1. Make a pull request with a short description of code modification and test result.
1. Ask the online-software coordinator to review and accept the pull request.
1. Let the online-software coordinator compile the updated code in the official directory.
1. Confirm that the updated code works fine on one or two incoming runs.

## Test Procedure

When a client class is updated, it has to be tested before merged into the master branch.
First of all you set up the shell environment by sourcing `this-e1039.sh` in your install directory.
The test procedure varies with the location of update.

### When only the Drawing Style of Histograms is Updated

It is rather simple because the official process of the OnlMon server can be used.
You can start the OnlMon viewer in your working directory to draw the histograms.
```
root /path/to/e1039-core/online/macros/OnlMon4MainDaq.C
```

### When the Number or Filling Condition of Histograms is Updated

In this case you have to run the OnlMon server, which is a part of the decoding process,
because it creates and fills histograms.
If you use run 1000 for test, you execute the following command:
```
/path/to/e1039-core/script/exec-decoder.sh 1000
```
It runs in a special (development) mode so as not to overwrite the outputs made by the official decoding process.
The OnlMon plots saved as PNG file will appear in `/data2/e1039/onlmon/plots-devel`.
You need not execute the OnlMon viewer.