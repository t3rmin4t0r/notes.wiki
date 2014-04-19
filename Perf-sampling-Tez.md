# Using Linux `perf` on Tez

This started as a note to explain how to profile something like terasort with the [PipelinedSorter](http://people.apache.org/~gopalv/PipelinedSorter.pdf) and look for cache misses & etc.

But I got distracted. 

First up while playing with `perf top`, I ran into some code that looked perfect for what I wanted to do. So I forked it.

https://github.com/jrudolph/perf-map-agent -> https://github.com/t3rmin4t0r/perf-map-agent

This hooks into the JVM internals using JNI, to print out the method names and memory ranges for native code produced by the JIT. The [JVMTI API](http://docs.oracle.com/javase/6/docs/platform/jvmti/jvmti.html) to access that is pretty complex, but that implementation did all the work for me. I did nothing more than change the build & format its output. You can add that to your tez mechanisms by building it against the right JDK (*important*) and referring to it at the command line.

For something like hive, I can do

`hive> set hive.tez.java.opts=-Xmx7200m -agentpath:/mnt/nfs0/gopalv/libperfmap.so;`

Unfortunately, this writes out all the debug maps as `yarn` user - which is not trusted.

But if you turn off the paranoia in the system, you can get to running `perf`.

`# echo -1 > /proc/sys/kernel/perf_event_paranoid`

This means that I can now run "perf top" as the `yarn` user (it will occasionally SEGV) and see the JIT methods by name.

![MapJoinKeyBytes::equals()](http://random.notmysock.org/MapJoinKeyBytes-perf.png)

Also ran into another great way to visualize the tree-map generate by the perf callstack samples.

https://github.com/brendangregg/FlameGraph -> https://github.com/t3rmin4t0r/FlameGraph

That was modified to handle the extra ";" left behind by the JVM in "Ljava/lang/String;.equals()Z", but otherwise is barely modified.

So when we tie all of it together, with a random container picked on a machine, we get 

`sudo -u yarn perf record -p <pid> -g -a -o /tmp/tez.perf`

`sudo -u yarn perf script -i /tmp/tez.perf | perl stackcollapse-perf.pl | perl flamegraph.pl > flame.svg`

And you end up with something like [query27-flame.svg](http://people.apache.org/~gopalv/query27-flame.svg)

That didn't tell me of anything I need to fix in Tez - except the first screenshot directly resulted in [HIVE-6924](https://issues.apache.org/jira/browse/HIVE-6924?focusedCommentId=13974440&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-13974440)