# Double and Decimal Encoding (ORC)

Subset of TPC-DS 10Tb data

```
create table store_sales_decimal stored as orc as
select cast(ss_list_price as decimal(38,20)) as ss_list_price, 
ss_quantity, 
cast(ss_coupon_amt as decimal(38,20)) as ss_coupon_amt,
cast(ss_wholesale_cost as decimal(38,20)) as ss_wholesale_cost
from tpcds_bin_partitioned_orc_10000.store_sales;

create table store_sales_double stored as orc as 
select ss_list_price,
ss_quantity,
ss_coupon_amt,
ss_wholesale_cost
from  tpcds_bin_partitioned_orc_10000.store_sales; 

create table store_sales_fixedcent stored as orc as 
select cast(ss_list_price*100 as bigint),
ss_quantity,
cast(ss_coupon_amt*100 as bigint),
cast(ss_wholesale_cost*100 as bigint)
from  tpcds_bin_partitioned_orc_10000.store_sales; 

create table store_sales_smalldec stored as orc as 
select cast(ss_list_price as decimal(7,2)) as ss_list_price, 
ss_quantity, 
cast(ss_coupon_amt as decimal(7,2)) as ss_coupon_amt,
cast(ss_wholesale_cost as decimal(7,2)) as ss_wholesale_cost
from tpcds_bin_partitioned_orc_10000.store_sales;

set hive.exec.orc.compression.strategy=COMPRESSION;
create table store_sales_double_compression stored as orc as 
select ss_list_price,
ss_quantity,
ss_coupon_amt,
ss_wholesale_cost
from  tpcds_bin_partitioned_orc_10000.store_sales;
```

When checking data sizes

```
161.0 G  /apps/hive/warehouse/testing.db/store_sales_decimal
227.9 G  /apps/hive/warehouse/testing.db/store_sales_double
141.4 G  /apps/hive/warehouse/testing.db/store_sales_fixedcent
161.0 G  /apps/hive/warehouse/testing.db/store_sales_smalldec
201.5 G  /apps/hive/warehouse/testing.db/store_sales_double_compression
```

In LLAP cache usage for a full scan.

```
DATA_MISS_DECIMAL=172.62GB
CACHE_ALLOC_DECIMAL=243.38GB
DATA_MISS_DOUBLE=244.47GB 
CACHE_ALLOC_DOUBLE= 699.47GB
```

## Fast and Efficient Compression of Floating-Point Data (paper)

https://www.researchgate.net/publication/6715625_Fast_and_Efficient_Compression_of_Floating-Point_Data

## FPC paper 

http://ieeexplore.ieee.org/document/4148768/

## FPC impl by Facebok Intern (for ORC)

https://issues.apache.org/jira/browse/ORC-15

## Akumuli compressor for doubles

https://github.com/akumuli/Akumuli/blob/master/libakumuli/storage_engine/compression.cpp#L278