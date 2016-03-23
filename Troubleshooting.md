Apt/Package errors
------------------
Seems apt based systems are quite sensitive to not having updated metadata.  If you have any problems, make sure to update everything:
```
sudo apt-get --purge autoremove
sudo apt-get update
sudo apt-get upgrade
```

Ensure /lib/systemd/systemd-modules-load runs cleanly without any errors.  Any failures can lead to apt failures, eg:
```
Failed to find module 'lp'
Failed to find module 'ppdev'
Failed to find module 'parport_pc'
```
