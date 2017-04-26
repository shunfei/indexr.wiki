#### Table Of Contents
* [Support Data Types](#support-data-types)
* [Table Management](#table-management)
	* [Create Table In IndexR](#create-table-in-indexr)
	* [Create Table In Hive](#create-table-in-hive)
	* [Setup Realtime Ingestion](#setup-realtime-ingestion)
	* [Setup Realtime To Historical](#setup-realtime-to-historical)
	* [Update Table Schema](#update-table-schema)
	* [Drop Table](#drop-table)
* [Data Management](#data-management)
* [Query](#query)

IndexR currently works as Apache Hive file format and Apache Drill storage plugin. We create and manage IndexR tables via `indexr-tool`, do fast queries via Drill, and update partitions or run long/complex SQLs via Hive. We can also ingest streaming events via Apache Kakfa in realtime.

## Support Data Types

* `int`
* `bigint`, alias: `long`
* `float`
* `double`
* `varchar`, alias: `string`
* `date`. Format: `2017-02-17`.
* `datetime`, alias: `timestamp`. Format: `2017-02-17 12:30:03` or `2017-02-17T12:30:03`. Supports millisecond, e.g. `2017-02-17 12:30:03.214`.

*Note*: If you are using `date`, and `datetime` type, make sure that Hive and Hadoop are using the same timezone. e.g. 

* `export HADOOP_CLIENT_OPTS="-Duser.timezone=UTC"` in `hive-env.sh` file. 
* set `mapreduce.reduce.java.opts` and `mapreduce.map.java.opts` with `-Duser.timezone=UTC` in `mapred-site.xml` file.

## Table Management

### Create Table In IndexR

Assume that we are going to create an new table called `test`. Edit the schema of the table, like `test_schema.json`. And declare the table via indexr-tool.

```shell
$> cd .../indexr-tool
$> bin/tools.sh -cmd settb -t test -c test_schema.json
$> bin/tools.sh -cmd listtb

```

You can check all commands by typing `bin/tools.sh -h`. 

Go to Drill console and check whether table `test` have been created or not.

```shell
$> cd .../drill
$> bin/drill-conf
0: jdbc:drill:> use indexr;
0: jdbc:drill:> show tables;

```

Here is the content of `test_schema.json`:

```json
{
    "schema":{
        "columns":
        [
            {"name": "date", "dataType": "int"},
            {"name": "d1", "dataType": "string"},
            {"name": "m1", "dataType": "int"},
            {"name": "m2", "dataType": "bigint"},
            {"name": "m3", "dataType": "float", "default": "-0.1"},
            {"name": "m4", "dataType": "double"}
        ]
    },
    "mode": "balance",
    "sort.columns": ["date", "d1"]
}

```

* `schema` - [required] the schema of table.
	* `columns` - defines all columns of table.
	* `mode` - [optional, default `balance`. *v0.3.0+*] the segment mode. Supports:
		* `balance`: Full index, compressed. The default setting.
		* `performance`: Full index, not compressed. Faster speed, bigger size.
		* `storage`: Partial index, compressed. Slower speed, smaller size.
	* `sort.columns` - [optional, defualt not sort. *v0.3.0+*] columns which rows in a segment will sorted by. Sorting is good for indexing, compressing and even the health of your life. You should always specify it.

### Create Table In Hive

Besides table in Drill, we also need table in Hive, for table content management. 

You can use indexr-tool to generate hive table creation SQL.

```shell
$> cd .../indexr-tool
$> bin/tools.sh -cmd hivesql -t test -col dt

```

Open Hive console, create a hive table, and insert some rows.

```shell
$> cd .../hive
$> bin/hive
hive (default)> CREATE EXTERNAL TABLE IF NOT EXISTS test (
  `date` int,
  `d1` string,
  `m1` int,
  `m2` bigint,
  `m3` float,
  `m4` double
) 
PARTITIONED BY (`dt` string)
ROW FORMAT SERDE 'io.indexr.hive.IndexRSerde' 
STORED AS INPUTFORMAT 'io.indexr.hive.IndexRInputFormat' 
OUTPUTFORMAT 'io.indexr.hive.IndexROutputFormat' 
LOCATION '/indexr/segment/test' 
TBLPROPERTIES (
'indexr.segment.mode'='balance',
'indexr.sort.columns'='date,d1'
) 
;
hive (default)> insert into table test partition (dt=20160701) values(20160701,'mac',100,192444,1.55,-331.43555);
hive (default)> select * from test limit 10;
```

Some notes here.

* We highly suggest using one and only one partition column, e.g. "dt", and a none partition column with the same meaning, e.g. "date".

	Here we use `dt` as partition column, `date` as the corresponding none partition column. Partition data by date. It is not necessary but greatly convenient for IndexR to do the realtime to historical transformation by `rt2his.sh` tool.

* Specify correct FORMAT and SERDE

	```
	ROW FORMAT SERDE 
		'io.indexr.hive.IndexRSerde' 
	STORED AS 
		INPUTFORMAT 'io.indexr.hive.IndexRInputFormat' 
		OUTPUTFORMAT 'io.indexr.hive.IndexROutputFormat' 
	```
	
* Specify correct `LOCATION` path.

	Currently an IndexR hive table location is fixed in `${indexr.fs.data.root}/segment/<tableName>`. `indexr.fs.data.root` is the config option in `indexr.config.properties` file. 

* `EXTERNAL` mode is suggested if you want to update the table schema later in minimal effort.

* `TBLPROPERTIES`. 
	* `indexr.segment.mode` - [optional, default `balance`. *v0.3.0+*] the segment mode. `balance`, `performance` or `storage`.
	* `indexr.sort.columns` - [optional, default not sort. *v0.3.0+*] columns which rows in a segment will sorted by. Sorting is good for indexing, compressing and even the health of your life. You should always specify it.

After updated any data in HDFS, we should notify IndexR to follow up.

```
$> cd .../indexr-tool
$> bin/tools.sh -cmd notifysu -t test
```

Now we can go to Drill console and query those data generated by hive.

### Setup Realtime Ingestion

In many cases we want to analyze those events immediately after take place. IndexR's realtime ingestion mechanism come to help. We can make some IndexR nodes to fetch events from Kafka in realtime, and those events can be queried right after they arrive.

Edit `test_schema.json`, add the realtime setting.

```json
{
    "schema":{
        "columns":
        [
            {"name": "date", "dataType": "int"},
            {"name": "d1", "dataType": "string"},
            {"name": "m1", "dataType": "int"},
            {"name": "m2", "dataType": "bigint"},
            {"name": "m3", "dataType": "float", "default": "-0.1"},
            {"name": "m4", "dataType": "double"}
        ]
    },
    "mode": "balance",
    "sort.columns": ["date", "d1"],
    "realtime":{
        "grouping": true,
        "dims": [
            "date",
            "d1"
        ],
        "metrics": [
            {"name": "m1", "agg": "sum"},
            {"name": "m2", "agg": "min"},
            {"name": "m3", "agg": "max"},
            {"name": "m4", "agg": "first"}
        ],
        "name.alias": {
            "date": "dt",
            "m1": "m1_alias"
        },
        "tag.setting": {
            "tag.field": "_tag_",
            "accept.tags": ["a"],
            "accept.none": false
        },
        "save.period.minutes": 20,
        "upload.period.minutes": 60,
        "max.row.memory": 500000,
        "max.row.realtime": 10000000,
        "mode": "performance",
        "fetcher": {
            "type": "kafka-0.8",
            "topic": "test_topic",
            "number.empty.as.zero": false,
            "properties": {
                "zookeeper.connect": "localhost:2181",
                "zookeeper.connection.timeout.ms": "15000",
                "zookeeper.session.timeout.ms": "40000",
                "zookeeper.sync.time.ms": "5000",
                "fetch.message.max.bytes": "1048586",
                "auto.offset.reset": "largest",
                "auto.commit.enable": "true",
                "auto.commit.interval.ms": "5000",
                "group.id": "test_group"
            }
        }
    }
}


```

* `schema` - the schema of table.
	* `columns` - defines all columns of table.
* `realtime` - [optional] realtime ingestion settings. Only required when realtime ingestion is needed.
	* `grouping` - [optional, default false] rollup the events or not. If true, `dims` and `metrics` are required.

	Rollup will merge those events with the same dimensions together, works like SQL
	
	```
	select time, d1, sum(m1), min(m2), max(m3), first(m4) from table group by time, d1
	```
	
	 It can greatly reduce data size in OLAP scenario, since we don't care about indivatual event, but the whole pictures on dimension groups.
	
	* `dims` - [required if grouping is `true`] the rollup dimensions.
	* `metrics` - [required if grouping is `true`] the rollup metrics. Currently supports aggregation functions:
		* sum
		* min
		* max
		* first
		* last
	* `name.alias` - [optional, default none] you can specify alias to column name in events.
	* `tag.setting` - [optional, default accept all] a realtime table can only fetch those events with matching tags.
		* `tag.field` - the key value of tag in event
		* `accept.tags` - the tags this table accept
		* `accept.none` - accept those events without any tags or not
	* `save.period.minutes` - [optional, default 20] the frequency of saving rows in memory to disk. Normally the default setting is good enough for most cases.
	* `upload.period.minutes` - [optional, default 60] the frequency of uploading rows in realtime nodes to storage system. The longer of upload frequency, the better of the rollup, but the more delay of hive table can see.
	* `max.row.memory` - [optional, default 500000] the largest rows this realtime table keep in memory. Normally the default setting is good enough for most cases. If your nodes running on very low memory avaliable machines, consider decrease it.
	* `max.row.realtime` - [optional, default 10000000] the largest rows this realtime table keep in local node before merge them and upload. The larger of max rows, the better of rollup, but the more delay of hive table can see.
	* ~compress~ - [optional, default true] compress the segment generated by realtime ingestion or not. *This option is deprecated from v0.3.0, use `mode` instead.*
	* `mode` - [optional, default `balance`. *v0.3.0+*] the mode for the segments created by realtime ingestion. `performance` is suggested here.
	* `fetcher` - the data source setting.
		* `type` - fetcher type, currently supports `kafka-0.8`
		* `topic` - kafka topic
		* `topics` - kafka topics. If you want to fetch from multiple topics. e.g. `"topics": ["topic0", "topic1"]`. This setting will override `topic` if set.
		* `number.empty.as.zero` - [default `false`]. Sometimes you may want to parse an empty string into `zero` number, you can set this to  `true`. Otherwise it will be treated as illegal event and dropped away.
		* `properties` - kafka consumer properties. Please take attention on specifying the correct `group.id`.


Now update the table setting by indexr-tool

```shell
$> cd .../indexr-tool
$> bin/tools.sh -cmd settb -t test -c test_schema.json
$> bin/tools.sh -cmd dctb -t test
```

List current avaliable IndexR nodes.

```shell
$> bin/tools.sh -cmd listnode
hostA
hostB
hostC
hostD
```

Pick some nodes you like, e.g. `hostA,hostC`, and make them start fetching events.

```shell
$> bin/tools.sh -cmd addrtt -t test -host hostA,hostC
OK
$> bin/tools.sh -cmd rttnode -t test
hostA
hostC
```

Push some messages into Kafka topic `test_topic`, the messages are encoded in UTF-8 JSON format. example:

```json
{"_tag_": "a,b", "date": 20160702, "d1": "mac", "m1": 100, "m2": 48224, "m3": 0.76}
```

One message can contains many events, seperated by `,`.

```
{...},{...},{...}
```

Go to Drill console and check whether your events have been ingested or not.

```shell
$> cd .../drill
$> bin/drill-conf
0: jdbc:drill:> select * from test where d1 = 'mac' limit 10;
```

### Setup Realtime To Historical

When the realtime ingestion is setup, the realtime events are continuously grouped into segments and uploaded to `<table_path>/rt` folder. 

```shell
$> bin/hdfs dfs -ls -R /indexr/segment/test
/indexr/segment/test/__UPDATE__
/indexr/segment/test/dt=20160701/
/indexr/segment/test/dt=20160701/000000_0
/indexr/segment/test/rt/
/indexr/segment/test/rt/rtsg.201607021725.e06ca84e-1d65-4f37-a799-b406d01dd10e.seg
/indexr/segment/test/rt/rtsg.201607021825.fop91s73-822s-nxk1-0091-pa1dcw9s1slk.seg
```

And this could produce problems. `rt` is not a legal hive table partition path, and worse, it contains rows which could belong to different partitions. Those data cannot be managed unless we shuffle them into correct partitions. Luckily IndexR have provided a way out.

Use `rt2his.sh` in indexr-tool to do the dirty job. Here we assume HiveServer2 have been started up and serve at `jdbc:hive2://localhost:10000`.

```shell
$> cd .../indexr-tool
$> bin/rt2his.sh -hivecnn "jdbc:hive2://localhost:10000/default;auth=noSasl" -hiveuser dc -hivepwd pwd -table test -segpc \`date\`
```
params:

* -hivecnn, -hiveuser, -hivepwd: HiveServer2 jdbc conntion string, connect user and password.
* -table: the table name
* -segpc: segment partition column.

Now let's see what happen.

```shell
$> bin/hdfs dfs -ls -R /indexr/segment/test
/indexr/segment/test/__UPDATE__
/indexr/segment/test/dt=20160701/
/indexr/segment/test/dt=20160701/000000_0
/indexr/segment/test/dt=20160701/000000_1
/indexr/segment/test/dt=20160702/
/indexr/segment/test/dt=20160702/000000_0
/indexr/segment/test/rt/
/indexr/segment/test/rt2his/
```

The data in `rt` folder have been seperated and moved into `dt=20160701` and `dt=20160702`.

Here is how `rt2his.sh` work:

* Move all segments in `rt` folder into `rt2his` folder.
* Notify segment update.
* Find out all possible partition values from the rows in `rt2his` folder. Pseudo code:

```sql
select distinct(`date`) from rt2his_tmp_table;
```
* For each partition values, select rows and insert into corresponding partition. Pseudo code:

```sql
insert into table `test` partition (dt = '20160701') select * from rt2his_tmp_table where `date` = 20160701;
insert into table `test` partition (dt = '20160702') select * from rt2his_tmp_table where `date` = 20160702;
```
* Clean up old segments in `rt2his` folder.
* Notify segment update.

Normally we setup a regular interval task to run the script, e.g. run it at 1:00 AM every day.

**Note1** - During the processing of `rt2his`, it has very small chances to produce some errors like `File not found` in IndexR nodes, and queries might fail, but it should automatically recover after a very short time. So try to avoid running it during intensive period.

**Note2** - Don't run multiple `rt2his` on the same table at the same time, it will make the result unpredictable.

> If your table is not partitioned by one column partition, you can follow the process of rt2his.sh to write your own scripts.

### Update Table Schema

Use `upcol.sh` in indexr-tool.

* Stop any tasks like `rt2his` which could manipulate the data in hive table.
* Update the table schema in IndexR by editing `test_schema.json` and running script `bin/tools.sh -cmd settb -t tes -c test_schema.json`. This only effects those updated columns, queries on untouched columned should work normally.
* Update the hive table schema by `ALTER TABLE <tb> ADD COLUMNS(...)` or simply dropping the old and creating a new one if your table is in `EXTERNAL` mode.
* [optional] If your table have setup realtime ingestion, wait for those old segments to upload into storage system, i.e. `rt` folder in hive table path. The duration depends on how many realtime segments data on local IndexR nodes. Normally 20 minutes is safe enough.
* Update historical segments.
	* Add columns
	
	```shell
	$> bin/upcol.sh -add -t test -col '[{"name": "m5", "dataType": "long", "value": "100"}]'
	```
	Here `value` could be a literal value, or a SQL, e.g. `if((a > b), a + b, a / c)`. You can specify many columns.
	
	* Remove columns
	
	```shell
	$> bin/upcol.sh -del -t test -col m1,m2
	```
	* Alter columns
	
	```shell
	$> bin/upcol.sh -alt -t test -col '[{"name": "m1", "dataType": "string", "value": "cast(m1, string)"}]'
	```
	
	Those scripts run mapreduce jobs, and could take a while to complete, depends on the size of your data.

### Drop Table

* Remove all realtime ingestion nodes of the table.

```
$> bin/tools.sh -cmd rttnode -t test
test:
-----------
hostA
hostB
$> bin/tools.sh -cmd rmrtt -t test -host hostA,hostB
OK
```

* Wait for the realtime segments uploaded to HDFS. The duration depends on how many realtime segments data on local IndexR nodes. Normally 20 minutes is safe enough.

* Remove segment files on HDFS and notify segment update.

```
$> hdfs dfs -rm -r ${indexr.fs.data.root}/segment/test
$> .../indexr-tool/bin/tools.sh -cmd notifysu -t test
```

* Check if any data left behinded: `select count(*) from test`

* Remove IndexR table.

```shell
$> bin/tools.sh -cmd rmtb -t test
```

* Remove Hive table.

```shell
$> hive (default)> drop table test;
```

## Data Management

Currently you can manage partition data in hive table by hive scripts.

**Note** - After updated any data in HDFS, we should notify IndexR to follow up.

```
$> cd .../indexr-tool
$> bin/tools.sh -cmd notifysu -t <table_name>
```

## Query

You can query data by Drill or Hive.

Drill reference: [Drill Document](http://drill.apache.org/docs/)

Hive reference: [Hive User Document](https://cwiki.apache.org/confluence/display/Hive/Home#Home-UserDocumentation)
