# Timeouts, slowness and issues as you scale your query?

Scaling down data usually brings down the bi-partite traffic (i.e total # of mappers X total # of reducers) and total amount of shuffle load produced by a faster engine.

Tez is faster than MRv2 and that pushes the standard configured linux machine much harder & runs at a higher network utilization.

There's no easy way to detect the following issues from any hadoop logs.

Hortonworks has a learning automation engine to constantly measure & recommend settings for your cluster as it grows - [Hortonworks SmartSense](http://hortonworks.com/info/hortonworks-smartsense/)

## Known bad hardware + kernels

Centos 6.x kernel bugs on Intel 10Gbps drivers

GRO/LRO - https://access.redhat.com/solutions/20278

## Known problem kernel features 

echo never > /sys/kernel/mm/transparent_hugepage/enabled

echo never > /sys/kernel/mm/transparent_hugepage/defrag

echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

Centos 7 with auto cgroup turned on.

$ cat /proc/self/autogroup

and your system loadavg is > the number printed by this script

https://gist.github.com/t3rmin4t0r/605cefddd32c427b7dc0

## Known JVM issues 

If you run Java in server mode, inside a LAN, the following issue is killing your DNS server

http://bugs.java.com/bugdatabase/view_bug.do?bug_id=6247501

/etc/init.d/nscd restart <-- dns fix

## Basic tuning for 10Gbps + >3 nodes

here's pretty much everything that Rajesh & I have collected over 3 years.

(fix ethX params)

```
sysctl -w "net.core.somaxconn=16384"
sysctl -w "net.core.netdev_max_backlog=20000" <— backlog before dropping packets

sysctl –w "net.core.rmem_max = 134217728"<— Max amount of read/write buffers that can be set via setSockOpt/client side

sysctl –w "net.core.wmem_max = 134217728"
sysctl –w "net.core.rmem_default = 524288" <— Default read/write buffers set by kernel
sysctl –w "net.core.wmem_default = 524288"
sysctl -w "net.ipv4.tcp_rmem="4096 65536 134217728" <— min/start/max. even if 30K connections are there in the node, 30K * 64KB ~ 2 GB?. Should be fine in machine with large RAM.
sysctl -w "net.ipv4.tcp_wmem="4096 65536 134217728"
sysctl -w "net.ipv4.ip_local_port_range ="4096 61000"
sysctl -w "net.ipv4.conf.ethX.forwarding=0" <— Change ethX to relevant nic
sysctl -w "net.ipv4.tcp_mtu_probing=1"
sysctl -w "net.ipv4.tcp_fin_timeout=4"
sysctl -w "net.ipv4.conf.lo.forwarding=0"

sysctl -w "vm.dirty_background_ratio=80"
sysctl -w "vm.dirty_ratio=80"
sysctl -w "vm.swappiness=0"
```

Now these aren't really performance options, those are a different discussion (DSack, jumbo frames, slow_start_after_idle), so email me if you've bought some fancy hardware :)