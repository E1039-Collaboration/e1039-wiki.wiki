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