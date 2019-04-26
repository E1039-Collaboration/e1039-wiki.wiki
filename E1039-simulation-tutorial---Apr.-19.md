## Obtain a FermiLab computing account
All the related libraries are compiled on the seaquesgpvm machines.
To access those machines, please start with [obtaining a FermiLab computing account](http://get-connected.fnal.gov/users/accounts/) if you haven't got one.

## login, setup and checkout the code

init kerberos key, `<usr>` below means your user name.
```
kinit -f <usr>@FNAL.GOV
<type your password>
```

login to a submitter node
```
ssh -Y <usr>@seaquestgpvm01.fnal.gov
```

cd to your work area
```
mkdir -p /e906/app/users/<usr>/tutorial1904
cd /e906/app/users/<usr>/tutorial1904
```

source the setup macro

```
source /e906/app/users/yuhw/setup.sh
```


check out analysis repository from github
```
git clone https://github.com/E1039-Collaboration/e1039-analysis.git
```


## How to run

Run the simulation + reconstruction macro
```
cd e1039-analysis/SimChainDev/
root -l Fun4Sim.C
```

You will see several root output files.
'trk_eval.root' contains evaluation output from the [TrkEval](https://e1039-collaboration.github.io/e1039-doc/de/d2f/classTrkEval.html) module.
This will be the input for the final plotting.

Run 'int_run.C' to view the event display:
```
root -l int_run.C
```
You should get a event display like this:
![G4 Event Display - DY](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/g4-event-display-dy.png)

To get a display for **mac OS users**, please refer to [this report](https://indico.bnl.gov/event/4046/contributions/25558/attachments/21219/28796/singularity_mac_haggerty_20181217.pdf) from **John Haggerty @ BNL**.
The **key step** for me is this:
```
defaults write org.macosforge.xquartz.X11 enable_iglx -bool true
```


## Some simple analysis

Hit reconstruction eval:
```
Truth->Draw("pos+driftDistance-truth_pos:detectorID","detectorID<31","box")
```
![hit-eval](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/tutorial1904/hit-eval.png)

Single track momentum reconstruction eval:
```
Truth->Draw("(pz-gpz)/gpz>>h(100,-0.1,0.1)","")
```
![track-eval](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/tutorial1904/track-eval.png)

Dimuon lab phi reconstruction eval:
```
Truth->Draw("dimu_phi-dimu_gphi","dimu_phi<1000")
```
![dimu-eval](https://github.com/E1039-Collaboration/e1039-wiki/blob/master/tutorial1904/dimu-eval.png)


