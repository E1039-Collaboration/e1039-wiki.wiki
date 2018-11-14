## Ubuntu 14.04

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

### Restart autofs
```bash
sudo service autofs restart
```


## Reference

 - https://cernvm.cern.ch/portal/filesystem/downloads
 - https://cernvm.cern.ch/portal/filesystem/quickstart
 - https://cdcvs.fnal.gov/redmine/projects/novaart/wiki/Using_CernVM-FS_(CVMFS)