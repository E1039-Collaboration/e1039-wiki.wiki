# How to Use CVMFS Directory on Grid

A set of files accessed by your grid job has to be placed on the CVMFS directory,
because all other directories are not visible (mounted) on grid.
We should keep the amount of files on CVMFS as little as possible,
because the disk space and the I/O speed of CVMFS are quite limited. 
We should place _no_ source nor build file in it. 

## User-Level Directories Used in SpinQuest

| Directory | Location |
| ---- | ---- |
| Working | `/e906/app/software/osg/users` |
| CVMFS   | `/cvmfs/seaquest.opensciencegrid.org/seaquest/users` |

## Usage

1. Create your directory under the working directory, using your account name.
1. Place your files in it.
1. Synchronize the working directory to the CVMFS directory automatically or manually.  See details in the next section.
1. Configure your grid job so as to access the files in the CVMFS (not working) directory.

## Synchronization

The CVMFS area is auto-synchronized once per day.
You can usually wait for it.

When you immediately need the CVMFS area to be updated,
you could execute the following script on `spinquestgpvm01`;
```
/e906/app/software/script/update-cvmfs-area.sh
```
To do that, your account has to be authorized to login to `oasiscfs02.fnal.gov` as `cvmfsseaquest`.
The authorization should be made by our computing administrator (Andrew).