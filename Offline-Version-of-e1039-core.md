The "official" software package for offline analyses is located in `/e906/app/software/osg/software/e1039`.  It is propagated everyone into the CVMFS area, `/cvmfs/seaquest.opensciencegrid.org/seaquest/software/e1039`.

# Usage

| Host | Command |
| ---- | ---- |
| Interactive node | `source /e906/app/software/osg/software/e1039/this-e1039.sh` |
| Job node         | `source /cvmfs/seaquest.opensciencegrid.org/seaquest/software/e1039/this-e1039.sh` |

# Version Control

Managed by the offline-software expert (Abi).
1. Decide (or be asked) to update the version when a GitHub pull request is merged.
1. Execute the following command on `spinquestgpvm01`;
    `/e906/app/software/osg/software/e1039/script/build-osg-e1039-core.sh pr.62`
    The 1st argument (`pr.62`) is a label of the new version, which should be usually the number of pull request.
1. Wait for one day so that the CVMFS area is updated.
1. Run a small job to confirm that the new version works fine.
1. Announce to E1039 ML that the default version will change, and wait for one day (or longer if someone wants).
1. Change the default version by the following command;
    `/e906/app/software/osg/software/e1039/script/build-osg-e1039-core.sh -d pr.62`