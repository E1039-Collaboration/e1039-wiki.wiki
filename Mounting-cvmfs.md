## Ubuntu
tested on version 14.04

### Add apt repository 
```bash
sudo apt-get install lsb-release
wget https://ecsft.cern.ch/dist/cvmfs/cvmfs-release/cvmfs-release-latest_all.deb
sudo dpkg -i cvmfs-release-latest_all.deb
rm -f cvmfs-release-latest_all.deb
sudo apt-get update
```

### Install cvmfs
```bash
sudo apt-get install cvmfs cvmfs-config-default
```

### Config
Add following lines to '/etc/cvmfs/default.local'

```bash
CVMFS_REPOSITORIES=seaquest.opensciencegrid.org
CVMFS_HTTP_PROXY=DIRECT
```

### appending this line to '/etc/auto.master'
```bash
/cvmfs /etc/auto.cvmfs
```

### Restart autofs
```bash
sudo service autofs restart
```

## Mac OS X
tested on 10.14 Mojave

### Install the CernVM-FS package by opening the .pkg file on this page:
https://cernvm.cern.ch/portal/filesystem/downloads

### Config
Add following lines to '/etc/cvmfs/default.local'

```bash
CVMFS_REPOSITORIES=seaquest.opensciencegrid.org
CVMFS_HTTP_PROXY=DIRECT
```

### Manually mount
```bash
sudo mkdir -p /cvmfs/seaquest.opensciencegrid.org
sudo mount -t cvmfs seaquest.opensciencegrid.org /cvmfs/seaquest.opensciencegrid.org
```

## Reference

 - https://cernvm.cern.ch/portal/filesystem/downloads
 - https://cernvm.cern.ch/portal/filesystem/quickstart
 - https://cdcvs.fnal.gov/redmine/projects/novaart/wiki/Using_CernVM-FS_(CVMFS)