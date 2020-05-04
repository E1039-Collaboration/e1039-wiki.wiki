Under construction

## Obtain a Fermilab computing account
All the related libraries are compiled on the spinquestgpvm01.fnal.gov machine.
To access those machines, please start with [obtaining a Fermilab computing account](http://get-connected.fnal.gov/users/accounts/) if you haven't got one.

## Day 1 Checklist: 

1. Login: init Kerberos key, `<usr>` below means your user name.
    ```
    kinit -f <usr>@FNAL.GOV
    <type your password>
    ```

    login to a submitter node
    ```
    ssh -Y <usr>@spinquestgpvm01.fnal.gov
    ```

1. Setup: Source the setup macro to set up the environments

    ```
    source /e906/app/software/osg/software/e1039/this-e1039.sh
    ```

1. Check out the code: Check out analysis repository `e1039-analysis` from our GitHub page

    ```
    git clone https://github.com/E1039-Collaboration/e1039-analysis.git
    ```
1. Run the simulation + reconstruction macro
    ```
    cd e1039-analysis/SimChainDev/
    root -l Fun4Sim.C\(100\)
    ```
    You will see several root output files.
    - 'trk_eval.root' contains evaluation output from the [TrkEval](https://e1039-collaboration.github.io/e1039-doc/de/d2f/classTrkEval.html) module. This output contains 4-vector information of truth and reconstructed tracks among other information.
    - 'GenFitExtrapolatorGeom.root' is the TGeo geometry file used for track fitting purpose.
    - Also contains some other output files for debugging the intermediate processes (eg. tracking, vertexing) 
## Week 1 Checklist: 
1. [GitHub tutorial](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Work-with-GitHub)
1. Fun4All and Simulation tutorials:
    - Most Recent Tutorial ([DocDB-7370 presentation](https://seaquest-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=7370&filename=E1039_simulation_17Feb2020.pdf&version=1)), ([DocDB-7373 zoom video](https://seaquest-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=7373&filename=E1039_Analysis_Tutorial.mp4&version=1))
   - [Most recent tutorial on E1039 Simulation Flow](https://seaquest-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=6974&filename=Analysis%20Meeting_Nov14.pdf&version=1)
    - Earlier Tutorials: Some useful tutorials on [Fun4All](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/fun4all-tutorial.pdf) and simulation flow presentation with zoom [video](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=5509)
1. [Build your own analysis module](https://github.com/E1039-Collaboration/e1039-wiki/wiki/Build-your-own-module)