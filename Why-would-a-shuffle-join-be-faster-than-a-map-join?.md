# Why would a shuffle join be faster than a map join in Hive?

Scale is not an easy thing to measure. The process of scaling "up" a measurement is like measuring the tides in a swimming pool - significant things at scale show up below the baselines.

Let's take a simple 100:1 join condition, with no compression in the mix, on a single rack of 40 nodes with full bandwidth available & perfect scheduling for all the tasks.

That's a 100Gb x 1Gb join - according to common sense, this is a trivial scenario, because you can broadcast the 1Gb to every node and get only 39Gb moving over the wire for this to execute, while shuffling 101Gb would be too much.

But the regular broadcast fails entirely if not every listener is active at the time of the broadcast - a pure broadcast model can't work unless all the consumers are already up. That does not work for Hive, since holding up all tasks till all of them are up is wasted CPU across the cluster - the answer obviously is for each node to download the file on its own time-frame.

This means that the node generating the 1Gb chunk has to transmit this data outbound to all 40 nodes in the rack. The minimum time for this operation is 39 seconds, at the perfect ~1.2 GBytes/s bandwidth that one node has outbound.

However, the 101Gb shuffle looks slightly different, because there are 40 GBytes/s of outbound bandwidth available at that time.

Even given that it might halve the bandwidth in some cases, a 101Gb cross-shuffle only takes 5 seconds at minimum.

When the costs of compressing/serializing the 100Gb are far lower than the shared network cost, it becomes clear that for a 100:1 join ratio, on a big enough network the shuffle join beats the broadcast join by a significant margin.

Therefore, the shuffle-join is paradoxically better performing in a weaker network, than a broadcast join, in this scenario.

There are ways around the broadcast-join bottleneck, but nearly all of them involve additional overheads for the simpler cases.