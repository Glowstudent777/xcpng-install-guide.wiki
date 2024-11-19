# Installing

## Prerequisites
- [XCP-ng Iso](https://xcp-ng.org/#easy-to-install) (I'm using v8.3)
- USB Stick
- [Rufus](https://rufus.ie/en/)

## Installation Steps
1) Download the XCP-ng iso from [here](https://xcp-ng.org/#easy-to-install) or [here](https://updates.xcp-ng.org/isos/).
2) Use Rufus to make a bootable usb drive with the XCP-ng iso.
3) Boot off of the usb drive on the host machine
4) Install XCP-ng

The default login is `root`/`[password you set]`.

# Updating

SSH into the host machine and run
```bash
yum update
```

Restart the XAPI toolstack on the host
```bash
xe-toolstack-restart
```

# Patches

In Xen Orchestra navigate to `Home > Pools` and select your host from the list.

Under Patches you will be able to install patches and reboot to apply them.