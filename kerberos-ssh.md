# SSH with Kerberos

The SSH connection through the Kerberos authentication is the standard method of accessing the SpinQuest computers at NM4.
You can not only use the shell environment (i.e. text terminal) to execute programs, but also create the secured tunnel to browse LAN-only webpages etc.

Your Kerberos account has to exist and be active.
If you don't remember its password, you first contact the Fermilab help desk to reset it.


## Linux

### Initial Setup

The setup procedure on Linux is straightforward, as you have to just copy the configuration file (`krb5.conf`).
The following example assumes that the `sudo` command is available, to manipulate system-level files.
If it is not available on your Linux distribution, you should use `su` to switch the user.

```
cd /etc
sudo mv krb5.conf krb5.conf.org
sudo wget https://authentication.fnal.gov/krb5conf/SL7/krb5.conf
kinit your_Kerberos_name
klist
```

If `kinit` shows any error message, you cannot ignore but resolve it somehow.
If it is successful, `klist` shows a valid ticket for `krbtgt/FNAL.GOV@FNAL.GOV`.

You then login to the gateway server, execute a test command and logout:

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
