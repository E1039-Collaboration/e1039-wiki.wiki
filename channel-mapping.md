# How to Update Channel Mapping

The channel mapping here defines the ID relation between readout channel and detector element.  The concept of the (current) channel mapping is described in [DocDB 5497](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=5497).  This page materially explains how to update the channel mapping.

## Taiwan TDC

A readout channel is specified with [ROC, TDC, channel] and a detector element with [detector, element].
Below are all the subsystems using Taiwan TDC.
| Subsystem | Channel-Map Directory |
|----|----|
| Hodoscope | ?? |
| DP hodo   | ?? |
| Trigger   | ?? |
| Chamber   | `/data2/chambers/mapping/channel_mapping` |
| Prop Tube | ?? |

### Formats of Mapping Files
- `OrgSub`: It is the original info on the mapping of each subsystem.  It is managed by its expert, together with all past versions, change logs and applicable run ranges.  Any format is fine, which can contain extra fields such as cable ID.  
- `TsvSub`: It contains only the five fields (i.e. ROC, TDC, channel, detector, element) separated by tab.  There should be a script per subsystem that converts an `OrgSub` file to a `TsvSub` file. 
- `TsvAll`: It contains the mapping of all subsystems.  There is a script to create it by merging `TsvSub` of all subsystems.
- `DB`: It contains the identical info as `TsvAll`.  The decoder (and all other processes) accesses this, not `TsvAll`.  There is a script to create it from `TsvAll`.

### Mapping Name

`TsvAll` must be given a unique name (or ID).  It can be any string but is usually a 10-digit number as "[year][month][day][serial]".

### Update Procedure

We assume, as an example, the name of the latest mapping is `2020012301` and that of the new one is `2020113001`.

1. Create a new `OrgSub` file and convert it to `TsvSub`.  The procedure should be documented per subsystem.
1. Create a directory for the new mapping, by copying the previous one:
    ```
    cd /data2/e1039/resource/chan_map/taiwan
    cp -a 2020012301 2020113001
    ````
1. Copy the new `TsvSub` file ("cham.tsv" as example) into the directory:
    ````
    cd 2020113001
    cp -p /path/to/cham.tsv sub/
    ````
1. Edit `00readme.txt` to explain the update.
1. Create `TsvAll`: 
    ````
    ./merge.sh
    ````
1. Add a run range for the new mapping by editing `run_range.tsv`.
1. Upload the new mapping to DB, by executing "UploadChanMap.C":
    ```
    source /data2/e1039/this-e1039.sh
    cd /data2/e1039/core/default/macros/packages/geom_svc
    root -b
    .L UploadChanMap.C
    UploadChanMap("taiwan", "2020113001");
    CheckChanMap ("taiwan", 123456); // Need replace "123456" with a run number in the run range for the new mapping
    ```
    The last command outputs `check_chan_map.tsv`.  You better confirm that the new mapping appears in it.

## V1495 TDC

To be written.

## Main-DAQ Scaler

To be written. 
