-[Data Monitoring tools for detector experts](-#data-monitoring-tools-for-detector-experts-)
   
   * [Locations and Directories of main programs](-#locations-and-directories-of-main-programs-)

   * [EPICS ALARMS](-#epics-alarms-)
   * [Archiver Basics](-#archiver-basics-)

# Data Monitoring tools for detector experts
For detector experts instructions monitoring data see:

## Locations  and Directories of main programs
Default location of all main programs is at e1039gat1 (ssh  userName-AT-e1039gat1.xxxx.xxx)
EPICS:

/data2/epics-7.0.2.2/base-7.0.2.2/
1.  Data inherited from EPICS  and stored as tsv files:

  /data2/e1039_data/slowcontrol_data/

As of 10/23/2020 the following six groups are being saved (and also archived)

    Chambers: spill_XXXXXXXX_ChamHv.tsv

    Slow control Life scripts:  spill_XXXXXXXX_ReadSlowCont.tsv

    Acnet spill_XXXXXXXX_Acnet.tsv

    Hall enviroment  spill_XXXXXXXX_HallEnv.tsv

    Hodoscopes  spill_XXXXXXXXX_HodoHv.tsv

    Dark Photon Hodoscopes spill_XXXXXXXX_DPhodo.tsv

2. Data Stored in Archiver binary format (see below under Archiver Data Storage )
EPICS - Archiver location:

/data2/epics-7.0.2.2/base-7.0.2.2/epics-extensions/archappl

## EPICS ALARMS:

Alarms are defined as deviations from thresholds provided by the system experts for each PV in a given system

The values are kept in the master spreadsheet file YYYY_MM_DD_vlist_master.ods under /data2/e1039/daq/slowcontrols/var_catalog.

These thresholds are checked whenever a PV is processed by the EPICS server. When this thresholds are not met , the EPICS server sends a broadcast message to each process that monitors the relevant PV.  The ALH, MEDM, and CSS are used as a monitoring processes.


Detailed ALARM information page is here.



## Archiver Basics
How to start  or  stop

cd /data2/epics-7.0.2.2/base-7.0.2.2/epics-extensions/archiver_appliance

export JAVA_HOME=/data2/epics-7.0.2.2/base-7.0.2.2/epics-extensions/DownloadsShared/jdk-14.0.2/

./prelim_setupArchiver.sh stop/start
How to launch browser: 

in a terminal execute:

firefox http://localhost:17665/mgmt/ui/index.html &

That should bring up a window like this below  (takes approximately 30 seconds from a remote connection ie LANL to FNAL):