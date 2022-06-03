# SSH with Kerberos Authentication

## Linux

```
cd /etc
sudo mv krb5.conf krb5.conf.org
sudo wget https://authentication.fnal.gov/krb5conf/SL7/krb5.conf
kinit your_Kerberos_name
klist
```

```
ssh your_Kerberos_name@e1039gat1.fnal.gov
hostname
exit
```

## MacOS


## Windows

`MIT Kerberos for Windows` and `PuTTY` by following [this FNAL page](https://fermi.servicenowservices.com/kb_view.do?sysparm_article=KB0011316).

PuTTY alone does not support the graphical environment.
If you want to use it, you should install `Xming` for example.
