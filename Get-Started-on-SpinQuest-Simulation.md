Under construction

## Obtain a Fermilab computing account
All the related libraries are compiled on the spinquestgpvm01.fnal.gov machine.
To access those machines, please start with [obtaining a Fermilab computing account](http://get-connected.fnal.gov/users/accounts/) if you haven't got one.

## Day 1 Checklists: login, setup, and checkout the code

init kerberos key, `<usr>` below means your user name.
```
kinit -f <usr>@FNAL.GOV
<type your password>
```

login to a submitter node
```
ssh -Y <usr>@spinquestgpvm01.fnal.gov
```