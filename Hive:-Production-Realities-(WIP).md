In the last 2 years, I have heard a lot of customer requirements that are downright ordinary.

Below is a list of these ordinary requirements that are often unvoiced, because they are taken for granted.

I'm a performance engineer - but here are some things that outweigh performance when it comes to really running it in production.

### #1 Handle a concurrent ETL pipeline into the same data warehouse 
   * ETL in new partitions, while a query is running against old partitions
   * Most queries run against fresh partitions within minutes of insertions
   * ETL can be de-prioritized against the rest of the workload

In real production clusters, you don't load up ~1Tb of data once and query the exact same data-set. Nearly every few hours at least, you get new data to insert.

Also Infra teams frown on needing 2 clusters for ETL/query. 

This is by-far the most common reason to use Hive - ETL+JDBC/ODBC in one go.

### #2 ETL needs to be complete once a partition is in place
   * Metadata updates like Statistics should be automatic
   * New partitions are visible to existing clients
   * Adding a partition shouldn't need a full-pass for metadata collection

If your query engine needs some sort of stats, you should collect them during ETL - in production, that also counts as part of the ETL workload. You cannot wave away that cost in your system from the actual insertion pipeline - 

Hive does the right things there, with `hive.stats.autogather` and `hive.stats.dbclass=fs`. 

Even more relevantly, any query speedups by artificially updating statistics by hand or by changing cluster settings to run stats generation. Those are alright for demos, but in reality with an ETL firehose that doesn't work - the Hive implementation extrapolates from existing statistics, when a query spans cold and fresh data.

### #3 ETL+Query is what matters
   * If you can satisfy #1 and #2, then real life performance can be measured
   * Most people care about the freshness of data

Taking 2+ hours of cluster downtime to load, with manual intervention & stats tuning cannot be required for a ~10s query.

That can indeed be useful to demonstrate speed, but the reality ends up taking a huge bite out of those approaches.

### #4 Failure tolerance
   * Automatic failure tolerance is a must for large scale systems
   * Node failures should not affect running queries
   * At the very least, they shouldn't affect the next query

In this context, Hive's ACID impl is built for same minute delivery (#3) into a current partition, with repeatable read during retries (#4).

Several SQL solutions competing with hive are out of the picture already, but there's more to Hive that really helps me not lose sleep if I had a pager.

### #5 Cluster growth - can you add new machines/remove old machines
   * Machines always need maintenance (otherwise they'd have taken over - re: my nick)
   * This is a direct counter-part of #4 
   * If you can fail-over running queries, you can pull worker machines out
   * Adding new machines is more of a soft requirement - otherwise you can't put them back

Hive leaves this up to the well proven YARN implementation to do this.

In this context, blacklisting broken machines is the least the system should do - but old/new machine swaps imply that they are functional, but in need of decommission. 

### #6 Cluster growth - bigger machines or more machines?
   * For production, you should be able to upgrade a cluster simply by adding more machines (assuming #5, then see #10)
   * If your execution engine is limited by a single node's RAM, then this obviously fails
   * Usually new purchases are also faster machines (more RAM, more disk)
   * So your query platform cannot assume identical machines in all query plans
   * Does it need to fixate on the lowest-common h/w config or can it slice/dice work

Your scale of testing can't depend on whether you have 20 x 384Gb vs 60 x 128Gb machines. Sure there's more network traffic, but you can't complain about running out of memory when you scale horizontally with same aggregate RAM.

Hive uses containers of fixed size which is acceptable to YARN, so they can be redistributed across a heterogenous cluster.

### #7 Cluster age - now you have old machines and new machines
   * Old machines tend to have worse hardware (barring bad firmware on new)
   * They tend to bit-rot, throw errors and lose data that was written to disk
   * We can't have any "remove seatbelt" speedups then (disk data + checksums)
   * Tasks need retries when errors are detected and basic failure tolerance

Both Mapreduce and Tez have explicit checksums for the data that moves between machines. So does HDFS.

Because of this Hive is relatively safe from this bit-rot, but this is a performance penalty to keep your data safe.

### #8 Isolation between queries - so you have a bad query
   * Need a query kill mechanism with an inbuilt cleanup
   * Killing a query shouldn't need a cluster restart 
   * Immediately after a bad query is killed, the cluster should return to usable state

YARN does this for Hive, so that it is no different from the cleanup routines for any other MapReduce application.

And since that feature has been robust and well-tested, there will not be any orphan tasks left behind.

### #9 Rolling upgrades/Fast restarts
   * Upgrades don't need downtime - HiveServer2 is actually a client instance
   * Starting a new one is almost immediate - no state is stored/reloaded, so restart is not dependent on hcatalog size or cluster count
   * The server can't fail because there are too many partitions or tables during a restart cycle

This is particularly important in scenarios where a HiveServer2 needs a restart (like to load a new SSL cert).

The production workloads can't wait 10 minutes while it restarts or even fails because there are too many partitions in the cluster (Mithun from Y! has a post talking about nearly ~100k partitions being added per day).

### #10 "Gone Viral" scenario - ~10x data on one day
   * This is the true test of nearly everything in play here
   * Most ETL systems will handle it slower, but complete successfully
   * Adding more machines in a hurry to temporary increase capacity/throughput
 
This happens way more often than anyone predicts. 

The biggest problem is the opportunity cost - at peak load is when the PMs really want to see how the experiments are doing. Not the day to find out that it went over the RAM in the cluster and that the dashboards are empty because queries are failing.