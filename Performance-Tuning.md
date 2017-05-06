

* Try using number types, they are much more CPU, IO efficient then strings.
* Specify `agg` settings. You can set `grouping` to true if you want to pre-aggregation those events. And `dims` not only used for rolling up rows by dimensions, but also for sorting the rows. Sorting is good for compression and indexing. e.g. 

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