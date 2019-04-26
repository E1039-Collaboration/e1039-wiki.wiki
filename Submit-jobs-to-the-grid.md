# This page is under development

 - Logon to a submitter node, e.g. seaquestgpvm01 or seaquestgpvm02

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
Example macro: [here](https://github.com/E1039-Collaboration/e1039-analysis/blob/master/TrkDev/gridrun.sh).

 - Test run the job locally

 - Test run small batch tests

 - Run your jobs