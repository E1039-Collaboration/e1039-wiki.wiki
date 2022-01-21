testing WIP do not use yet

# Data Monitoring tools for detector experts

## Official Manuals:

Epics:

https://epics.anl.gov/

Archiver:

https://slacmshankar.github.io/epicsarchiver_docs/userguide.html

Cs-Studio:

http://controlsystemstudio.org/

https://epics.anl.gov/docs/USPAS2014/1-Monday/CSS_2_First_Steps.pdf


 Data inherited from EPICS  and stored as tsv files:

  /data2/e1039_data/slowcontrol_data/

As of 10/23/2020 the following six groups are being saved (and also archived)

    Chambers: spill_XXXXXXXX_ChamHv.tsv

    Slow control Life scripts:  spill_XXXXXXXX_ReadSlowCont.tsv

    Acnet spill_XXXXXXXX_Acnet.tsv

    Hall enviroment  spill_XXXXXXXX_HallEnv.tsv

    Hodoscopes  spill_XXXXXXXXX_HodoHv.tsv

    Dark Photon Hodoscopes spill_XXXXXXXX_DPhodo.tsv


Monitoring Data with CS-Studio:


    1. Log in to e1039gat1

    2. Once in the shell execute: 

       
    3. cd  to the directory /data2/e1039/daq/slowcontrols/epics/css_projects/CSS
    4. launch the program  from the terminal:   ./cs-studio &

    5. From here one needs to chose a space, it is advisable to **use one's own personal space dedicated to detector monitoring** and plot making. 

    6. A welcome window will pop-up, close it

![](https://confluence.its.virginia.edu/download/attachments/44663060/selectSpaceKei.png?version=1&modificationDate=1603734791000&api=v2)
