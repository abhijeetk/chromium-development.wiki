* **Ubuntu VirtualBox in Fullscreen Mode**
```
sudo apt-get install virtualbox-guest-additions-iso
sudo apt-get install virtualbox-guest-dkms
sudo dpkg-reconfigure virtualbox-guest-dkms
```

* **Enabling clipboard**
```
sudo apt-get update
sudo apt-get install virtualbox-guest-x11
```
If it asks you about keeping a file or installing the new one, select the new one.
```
sudo VBoxClient --clipboard
```