# LXC & hadoop

LXC is a convenient way to install & run packages without ruining your desktop install. Install the tools you need with `sudo apt-get install lxc-utils`.

To create a new container `sudo lxc-create -n hadoop1 -t ubuntu`.

To boot into it, `sudo lxc-start -n hadoop1 -d` and to view the console use `sudo lxc-console -n hadoop1` (Ctrl+A q to exit).

The default login should be `ubuntu`:`ubuntu` & most likely it is already running an ssh daemon.

You can install anything you want inside the linux container. But it will be hidden away on a host only network which matches 10.0.3.xx - with your host machine always having 10.0.3.1 as its IP for lxcbr0.

Then you can `lxc-clone` to create a copy, though you do have to edit the `/etc/hostname` and `/etc/hosts` files before booting it up.

To communicate reliably between those nodes, you have to set up [https://github.com/t3rmin4t0r/notes/wiki/LXC-DNS-setup](DNS for LXC), when each node becomes named `<nodename>.lxc` and can communicate with each other as the IPs change over reboots.

One of the neat things about LXC over VMs is that the disk is the same for all of them, which lives in `/var/lib/lxc/<name>/rootfs` directory.

