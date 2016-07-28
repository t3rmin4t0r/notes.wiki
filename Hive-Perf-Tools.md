##1 – Lipwig

https://github.com/t3rmin4t0r/lipwig

This takes a hive query plan and gives something like this 

http://people.apache.org/~gopalv/q27-plan.svg

##2 - Swimlanes

https://github.com/apache/tez/tree/master/tez-tools/swimlanes

That gives you something like this to look at 

http://people.apache.org/~gopalv/query27.svg

##3 – Tez analyzers 

https://github.com/apache/tez/tree/master/tez-tools/analyzers

This has a short-form version of the full swimlane, tracking merely the critical path of a slow job

https://issues.apache.org/jira/secure/attachment/12751186/criticalPath.jpg

And several other analyzers like the total # of unique keys per-reducers vs total # of rows (for skew detection) etc.

This would be a place which would be easy to contribute more to these for the Azure scenario (more counters, automatic analysis etc).

##4 – Tez log parser for PIG

https://github.com/apache/tez/tree/master/tez-tools/tez-tfile-parser

This gives raw line-by-line access to the logs aggregated by Tez (or well, any YARN application) 

We use it to debug network hiccups on very large clusters.

http://www.slideshare.net/t3rmin4t0r/tez8-ui-walkthrough/23

##5 – yarnlocaltop

https://github.com/cartershanklin/structor/blob/master/modules/yarnlocaltop_client/src/yarnlocaltop/INSTALL

Carter's toolkit for pulling JVM info out for Tez workloads. This gives per-function sampling with a very high error bar.

##6 - perf–map-agent 

Multi-day explanation needed :)

Read the "Java" section for http://www.brendangregg.com/perf.html

I have got a private fork which I haven't finished contributing back

https://github.com/t3rmin4t0r/perf-map-agent/tree/jitdump

This is how I locate SIMD misses in the Hive vectorization and bugs like this one.

https://issues.apache.org/jira/browse/HADOOP-10694

JDK8u65+ has Backtrace handling for perf top, if you use -XX:+PreserveFramePointer.

That gives you a stacked area chart that neatly transitions from the Jvm -> JNI + OS functions.

http://www.brendangregg.com/FlameGraphs/cpu-mixedmode-vertx.svg

This is useful if you're working on the IO latency sensitive apps like the NameNode or HBase.

##7 – jmh + profasm

Perf top isn't a great idea for modify+test loops, because it needs a human interactive session to find hotspots & sometimes a full deploy for each change.

JMH is the thing for microbenchmarking 

On linux, assuming you've installed Kenai's hsdis .so files, you can run your microbenchmarks with 

java –jar target/benchmarks.jar –prof perfasm

You might get something like this (in this case, it shows the independent byte reads wasting 64 bit registers & going data-dependent on the rdx during the addition).

		                  ││                                                ; - org.notmysock.benchmark.generated.DoubleBench_testIntLongVersion_jmhTest::testIntLongVersion_avgt_jmhStub@1)
		  4.54%    4.53%  ││  0x00007fd3ad47daa8: movzbq 0x17(%r12,%r10,8),%r11
		  0.01%    0.01%  ││  0x00007fd3ad47daae: movzbq 0x10(%r12,%r10,8),%rdx
		  0.58%    0.59%  ││  0x00007fd3ad47dab4: movzbq 0x16(%r12,%r10,8),%r8
		  0.12%    0.13%  ││  0x00007fd3ad47daba: movzbl 0x11(%r12,%r10,8),%ecx
		  5.23%    4.92%  ││  0x00007fd3ad47dac0: movzbq 0x15(%r12,%r10,8),%r9
		  0.02%    0.03%  ││  0x00007fd3ad47dac6: movzbq 0x14(%r12,%r10,8),%rbx
		  1.83%    2.04%  ││  0x00007fd3ad47dacc: movzbq 0x13(%r12,%r10,8),%rdi
		  0.32%    0.28%  ││  0x00007fd3ad47dad2: movzbl 0x12(%r12,%r10,8),%r10d
		  4.34%    4.57%  ││  0x00007fd3ad47dad8: shl    $0x38,%r11
		  0.02%    0.03%  ││  0x00007fd3ad47dadc: shl    $0x10,%r10d
		  4.09%    4.09%  ││  0x00007fd3ad47dae0: shl    $0x18,%rdi
		  0.54%    0.44%  ││  0x00007fd3ad47dae4: movslq %r10d,%r10
		  4.56%    2.81%  ││  0x00007fd3ad47dae7: shl    $0x20,%rbx
		  0.19%    0.13%  ││  0x00007fd3ad47daeb: shl    $0x28,%r9
		  0.53%    0.37%  ││  0x00007fd3ad47daef: shl    $0x8,%ecx
		  0.52%    0.33%  ││  0x00007fd3ad47daf2: shl    $0x30,%r8
		  3.93%    1.97%  ││  0x00007fd3ad47daf6: movslq %ecx,%rcx
		  0.48%    0.26%  ││  0x00007fd3ad47daf9: add    %rcx,%rdx
		  1.58%    0.96%  ││  0x00007fd3ad47dafc: add    %r10,%rdx
		  1.98%    1.12%  ││  0x00007fd3ad47daff: add    %rdi,%rdx
		  4.24%    2.61%  ││  0x00007fd3ad47db02: add    %rbx,%rdx
		  4.33%    2.95%  ││  0x00007fd3ad47db05: add    %r9,%rdx
		  4.81%    4.38%  ││  0x00007fd3ad47db08: add    %r8,%rdx
		  4.73%    5.07%  ││  0x00007fd3ad47db0b: add    %r11,%rdx          ;*ladd
		                  ││                                                ; - org.notmysock.benchmark.DoubleBench::testIntLongVersion@117 (line 71)
