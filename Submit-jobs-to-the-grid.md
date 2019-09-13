# How Grid Works
Page 9 of [docDB#5509](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=5509)

# Environment Setup

 - Logon to a submitter node, e.g. `spinquestgpvm01.fnal.gov` or `gpvm02`.  On other computers the following steps won't work.
 - Source the setup script as follows.  It sets up a bunch of shell variables and commands for job submission.  There are many similar scripts for this purpose, but this one will be our officially-maintained version.
    ```
    source /e906/app/software/script/setup-jobsub-spinquest.sh
    ```
 - You can add the following line to your ".bashrc" in order to auto-source the setup script.
    ```
    test ${HOSTNAME:0:13} = 'spinquestgpvm' && source /e906/app/software/script/setup-jobsub-spinquest.sh
    ```
 - You can source "setup-jobsub-seaquest.sh" in the identical directory to select the SeaQuest jobsub environment.

# Basic Procedure

You could learn the Grid usage by trying the following procedure.

1. Set up the environment as described above.
1. Get a Kerberos ticket
    ```
    kinit
    <type your pwd>
    ```
1. Modify the shell scripts based on your needs:
Example macro: [here](https://github.com/E1039-Collaboration/e1039-analysis/blob/master/SimChainDev/gridsub.sh).
1. Test run the job locally
    ```bash
    ./gridsub.sh test-10k 0 2 10000 >test-local.log
    ```
1. Test run small batch tests
    ```bash
    ./gridsub.sh test-10k 1 2 10000 >test-grid.log
    ```
    - You can run `jobsub_q --user=$USER` (or its alias `jobsub_q_mine`) to check the status of your jobs.
1. Run your jobs
    - Using the job id to check job status [FIFE monitor](https://fifemon.fnal.gov/monitor/d/000000115/job-cluster-summary?refresh=5m&orgId=1)

# Tips
## How to exclude bad OSG nodes
Use the "--append_condor_requirements" option of "jobsub_submit" as follows:
```
 cmd="$cmd --append_condor_requirements='(TARGET.GLIDEIN_Site isnt \"UCSD\")'"
```
It is indeed used by default in "e1039-analysis/SimChainDev/gridsub.sh".
Valid site names are listed in [this Wiki page](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Information_about_job_submission_to_OSG_sites).
Note that the "--blacklist" option has a known defect according to the Fermilab Service Desk as of August 2019.
