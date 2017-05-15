

#### Field Types

Try using number types, they are much more CPU, IO efficient then strings.

#### Table schema

Specify `agg` settings. You can set `grouping` to true if you want to pre-aggregation those events. And `dims` not only used for rolling up rows by dimensions, but also for sorting the rows. Sorting is good for compression and indexing. e.g. 

```
{
    "schema":{
        "columns":
        [
            {"name": "c0", "dataType": "int"},
            {"name": "c1", "dataType": "string"},
            {"name": "c2", "dataType": "int"}
        ]
    },
    "agg":{
        "grouping": true,
        "dims": [
            "c0",
            "c1"
        ],
        "metrics": [
            {"name": "c2", "agg": "sum"}
        ]
    }
```

The rows in realtime segments will be arranged like `SELECT c0, c1, sum(c2) FROM XXX GROUP BY c0, c1 ORDER BY c0, c1`. 

#### Drill settings
* Optimize Drill. The most important settings:
	* `planner.width.max_per_node` - Max scan threads per node. Set to a reasonable value to avoid big/slow queries swallowing all machine resources and influences between queries.
	* `planner.width.max_per_query` - Max scan threads per query.
	* `planner.in_subquery_threshold` - The IN condition translating to JOIN threshold. We normally set to 100.

For example, if you have 12 cores and 24 threads on each node, suggestion is first set to the values below, and then twist them with balancing between single query performance and concurrent number.

```
alter system set planner.width.max_per_node = 5
alter system set planner.width.max_per_query = 1000;
```

You can also following the official Drill document to do furter tunings. [https://drill.apache.org/docs/performance-tuning-introduction/](https://drill.apache.org/docs/performance-tuning-introduction/).

#### Hadoop Short-Circuit Local Reads and version issue.

[Short-Circuit Local Reads](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/ShortCircuitLocalReads.html) is highly recommanded in IndexR. It can minimize the hdfs client cost while doing disk IO. Normally you can see at least 35% query speed up after open Short-Circuit Local Reads.

You will need to [modify configuration](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/ShortCircuitLocalReads.html) in `hdfs-site.xml` in both Hadoop and Drill, and restart HDFS cluster and Drill cluster.

After you done with configuration, please check carefully whether Short-Circuit Local Reads is actually working or not. If don't, then you may run into Hadoop version incompatible issue. The `libhadoop.so` (see [here](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/NativeLibraries.html)) may not compatible between different hadoop versions. Drill is by default using Hadoop 2.7.1. You will need to recompile your Drill distribution with corresponding Hadoop version. Follow this [commit](https://github.com/shunfei/drill/commit/d6e64183ada9c4b533feab7509351a0f9a7b253e) to modify some Drill code and recompile it. Note that please change `hadoop.version` to your own Hadoop cluster version!

 