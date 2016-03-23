Apt/Package errors
------------------
Seems apt based systems are quite sensitive to not having updated metadata.  If you have any problems, make sure to update everything:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get --purge autoremove
```
Then try running Maverick again.