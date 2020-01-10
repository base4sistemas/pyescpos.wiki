You are likely to get permission errors when trying to access the USB port on Linux systems. It is usually required to create a udev rule for your device in `/etc/udev/rules.d/` with a name that ressembles the device, for example, `99-elgin-rm22.rules` for Elgin RM-22 portable thermal printer (the exact location of this file depends on your Linux distribution):

```text
# Elgin RM-22 udev rules
SUBSYSTEM="usb", ATTR{idVendor}=="20d1", ATTR{idProduct}=="7008", MODE="666"
```

You also probably have to add current user to USB devices control group. This also depends on your distribution. For example, on Fedora 28, there is a directory `/dev/usb`. List this directory to find out USB group name:

```text
$ ls -lia /dev/usb
total 0
  1225 drwxr-xr-x.  2 root root      80 jan  1 10:30 .
  1025 drwxr-xr-x. 23 root root    4720 jan  1 10:18 ..
  1226 crw-------.  1 root root 180, 96 jan  1 10:17 hiddev0
130748 crw-rw----.  1 root lp   180,  0 jan  1 10:30 lp0
```

On Fedora systems (at least on mine), USB group is known as `lp`. To add current user to the `lp` group, type:

```text
$ sudo usermod -a -G lp $USER
```

You will need to restart user session for the changes to take effect.

### References

* [PyUSB](https://github.com/pyusb/pyusb) library (see also their wiki pages)
* [Writing udev rules](http://reactivated.net/writing_udev_rules.html)
* [An introduction to Udev: The Linux subsystem for managing device events](https://opensource.com/article/18/11/udev)