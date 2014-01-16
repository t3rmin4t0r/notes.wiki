# cpuset and LXC

Today, my machine was overheating out of control because of a query that was running on an LXC container locally.

To avoid killing a task which has been running for ~2 hours, I tried to free up some cpus from the LXC instance.

In the ubuntu machine outside

`sudo mkdir -p /dev/cpuset`

`sudo mount -t cpuset none /dev/cpuset`

`echo "3-7" | sudo tee /dev/cpuset/lxc/<lxc-host>/cpuset.cpus`


And this brought down my cpu temperatures to below 60 c in a few minutes.


## memory 

`/sys/fs/cgroup/memory/lxc/name_of_running_container/memory.max_usage_in_bytes`

or in the container config 

`lxc.cgroup.memory.limit_in_bytes = 2560M`

