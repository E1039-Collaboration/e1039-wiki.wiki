We are trying to use some specific software version for minimum verification effort purpose.
Some of them are already not quite up-to-date.
We are going to upgrade some of them in the future after verification.

## C++ compiler
The C++ compiler should support C++11 standard.

## cmake


## ROOT
Currently we are using version [5.34/36](https://root.cern.ch/content/release-53436)

## Xerces-C++
This package is needed by GEANT4 to import and export GDML files, so need to installed before.
Xerces-C++ [home page](http://xerces.apache.org/xerces-c/index.html)

[version 3.1](http://archive.apache.org/dist/xerces/c/3/sources/)

## GEANT4
Currently we are using version [10.1 patch3](https://geant4.web.cern.ch/support/download_archive?page=2)

The following options should be parsed with cmake:
* -DGEANT4_INSTALL_DATA=ON
* -DGEANT4_USE_OPENGL_X11=ON # for event display
* -DGEANT4_USE_GDML=ON # for importing and exporting GDML file

Or copy and modify the command below
```
cmake -DCMAKE_INSTALL_PREFIX=<geant4-install-path> -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_GDML=ON <geant4-source-path>
```

## gsl

version 2.1

## Eigen

version 3.2.7

## Pythia 6

version 6.4.28

## Pythia 8
version 8.2.35

## HepMC

version 2.06.09


## seaquest-offline
Please refer to the README [here](https://github.com/E1039-Collaboration/seaquest-offline/blob/master/README.md).