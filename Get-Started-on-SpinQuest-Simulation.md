Under construction

## Obtain a Fermilab computing account
All the related libraries are compiled on the spinquestgpvm01.fnal.gov machine.
To access those machines, please start with [obtaining a Fermilab computing account](http://get-connected.fnal.gov/users/accounts/) if you haven't got one.

## Day 1 Checklists: login, setup, and checkout the code

1. init kerberos key, `<usr>` below means your user name.
    ```
    kinit -f <usr>@FNAL.GOV
    <type your password>
    ```

    login to a submitter node
    ```
    ssh -Y <usr>@spinquestgpvm01.fnal.gov
    ```

1. Source the setup macro to set up the environments

    ```
    source /e906/app/software/osg/software/e1039/this-e1039.sh
    ```

1. Checkout out analysis repository from our GitHub page

```
git clone https://github.com/E1039-Collaboration/e1039-analysis.git
```
1. Run the simulation + reconstruction macro
```
cd e1039-analysis/SimChainDev/
root -l Fun4Sim.C\(100\)
```


