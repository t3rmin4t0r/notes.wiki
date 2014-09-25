In the last 2 years, I have heard a lot of customer requirements that are downright ordinary.

Below is a list of these ordinary requirements that are often unvoiced, because they are taken for granted.

1. Handle a concurrent ETL pipeline into the same data warehouse 
   * ETL in new partitions, while a query is running
   * ETL can be de-prioritized against the rest of the workload
   * All completed ETL is available (stats, partition visibility etc)

In real production clusters, you don't load up ~1Tb of data once and query the exact same data-set. Nearly every few hours at least, you get new data to insert.

