## Installing

Find the host ip using the XCP-ng host machine.

SSH into the host machine. The login will be `root`/`[password you set]`.

Install `git` with either `yum` or `apt-get`

```bash
yum install git
```
```bash
apt-get install git
```

Clone the Xen Orchestra Community Edition with this command:
```bash
git clone https://github.com/ronivay/XenOrchestraInstallerUpdater.git
```

Cd into the setup directory:
```bash
cd XenOrchestraInstallerUpdater
```

Now run the install script:
```bash
sudo ./xo-install.sh --install
```

When it's done the XO Lite portal should show a new VM called `xo-ce`.

On the host machine SSH run the command `xsconsole`. Navigate to `Virtual Machines`, `All VMs`, and take note of the `xo-ce` vm ip.

Now you can use the web interface or ssh into it with the ip.

The default gui login is `admin@admin.net`/`admin`.

The default ssh login is `xo`/`xopass`.

## Updating

To update Xen orchestra cd into the `XenOrchestraInstallerUpdater` folder and run:
```bash
sudo ./xo-install.sh --update
```
