To setup DNS for LXC installs

Edit /etc/init/lxc-net.conf to add a new domain to the DHCP server

Change 

`dnsmasq -u lxc-dnsmasq --strict-order`
to
`dnsmasq -u lxc-dnsmasq --server=/lxc/ --domain lxc --strict-order`

This will mean all your hostnames are suffixed with a .lxc domain.

To add these domains to the NetworkManager domain list, create a new config file for the NM dnsmasq `/etc/NetworkManager/dnsmasq.d/lxc.conf` which contains one line `local=/lxc/10.0.3.1`

This will redirect each DNS request ending with .lxc to the 10.0.3.1 IP address which is where the LXC dnsmasq listens on.

You can restart lxc-net or more conveniently, just reboot.