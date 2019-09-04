# This page is under development

## how grid works
Page 9 of [docDB#5509](https://seaquest-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=5509)

## step-by-step guide
 - Logon to a submitter node, e.g. `spinquestgpvm01.fnal.gov`

 - source macros to set up jobsub_client
```
source /e906/app/users/yuhw/setup.sh
```

 - Get kerberos ticket
```
kinit
<type your pwd>
```

 - Modify the shell scripts based on your needs:
Example macro: [here](https://github.com/E1039-Collaboration/e1039-analysis/blob/master/SimChainDev/gridsub.sh).

 - Test run the job locally
```bash
 ./gridsub.sh test-10k-2 0 2  10000  > test10k.log &

```
 - Test run small batch tests

 - Run your jobs
   - Using the job id to check job status [FIFE monitor](https://fifemon.fnal.gov/monitor/d/000000115/job-cluster-summary?refresh=5m&orgId=1)

## Tips
### How to exclude bad OSG nodes
Use the "--append_condor_requirements" option of "jobsub_submit" as follows:
```
 cmd="$cmd --append_condor_requirements='(TARGET.GLIDEIN_Site isnt \"UCSD\")'"
```
It is indeed used by default in "e1039-analysis/SimChainDev/gridsub.sh".
Valid site names are listed in [this Wiki page](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Information_about_job_submission_to_OSG_sites).
Note that the "--blacklist" option has a known defect according to the Fermilab Service Desk as of August 2019.
