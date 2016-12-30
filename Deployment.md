
## System Requirements

* JRE 1.8+
* [Apache Hadoop](http://hadoop.apache.org) 2.X
* [Apache Hive](http://hive.apache.org) 0.14+
* [Apache Drill](http://drill.apache.org) 1.8+. You can visit [http://drill.apache.org/docs/](http://drill.apache.org/docs/) to learn how to deploy and use it.
* [Apache Zookeeper](http://zookeeper.apache.org). We use v3.4.8, consider using an adaptable version.
* [Apache Kafka](http://kafka.apache.org) 0.8.0+. *Optional*. Used for realtime ingestion.

## 

## Deploy c++ libs

* Copy all cpp libs `indexr-<version>/lib/*` to `/usr/local/lib/` on all cluster nodes, including those nodes where you may run Hive or **indexr-tool** scripts.

* Edit `${HADOOP_HOME}/etc/hadoop/mapred-site.xml`, add `/usr/local/lib` to `LD_LIBRARY_PATH` in `mapred.child.env` parameter. e.g.

```
<property>
        <name>mapred.child.env</name>
        <value>LD_LIBRARY_PATH=/usr/local/lib</value>
</property>
```

* Edit `${HADOOP_HOME}/etc/hadoop/hadoop-env.sh`, add `/usr/local/lib` to `LD_LIBRARY_PATH`. e.g.

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```

## Setup Hive IndexR plugin

* Copy IndexR Hive aux jars `indexr-<version>/indexr-hive/aux/*` to Hive's `HIVE_AUX_JARS_PATH`. `HIVE_AUX_JARS_PATH` can be set in `${HIVE_HOME}/conf/hive-env.sh`.
* Restart HiveServer2 if you have.
* Now you should be able to create an IndexR hive tale via Hive console. e.g.

```
CREATE TABLE `test`(
  `time` bigint,
  `d1` string,
  `m1` int,
  `m2` bigint,
  `m3` float,
  `m4` double
)
PARTITIONED by (dt string)
ROW FORMAT SERDE                                                           
  'io.indexr.hive.IndexRSerde'
STORED AS 
  INPUTFORMAT 'io.indexr.hive.IndexRInputFormat'
  OUTPUTFORMAT 'io.indexr.hive.IndexROutputFormat'
LOCATION
  '/indexr/segment/test'
;

insert overwrite table test partition (dt='0') values (20160708,'mac',100,192444,1.55,-331.43555);
select * from test limit 10;
select d1, sum(m1), sum(m4) from test group by d1 limit 10;
```

## Deploy indexr-tool

**indexr-tool** is a tool box to manage IndexR. It only need to deploy on one node, usaully your manage node.

* Copy `indexr-<version>/indexr-tool` to a path, like `/usr/local/indexr-tool`
* Copy `${HADOOP_CONF}/core-site.xml` and `${HADOOP_CONF}/hdfs-site.xml` to `conf` folder.
* Modify configurations in `conf` folder.

```
env.sh
indexr.config.properties
log4j.xml
```

## Setup Drill plugin

* Copy all files in `indexr-<version>/indexr-drill/*` to Drill installation home dir `${DRILL_HOME}/`, for example, `/usr/local/drill`. Do it on all Drill nodes in cluster.
* Copy `drill-indexr-storage-<version>.jar` to `${DRILL_HOME}/jars/`.
* Modify configuration `${DRILL_HOME}/conf/indexr.config.properties`. It should be keep in sync with **indexr-tool**'s and all Drillbit nodes.
* Modify `${DRILL_HOME}/conf/drill-env.sh`, add `/usr/local/lib` to `LD_LIBRARY_PATH`. e.g.

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```
* Synchronize `${DRILL_HOME}/conf` to all Drillbit nodes and restart them.

* Go to Drill Web Console, create an new Storage call **indexr**, and input the follow text, click **Create**.

```
{
  "type": "indexr",
  "enabled": true
}
```

**Node that** IndexR plugin can only create one storage in a Drill cluster, so you should always use the name **indexr**

* Now you can create an IndexR table and enjoy.

Create IndexR table by **indexr-tool**

```shell
cd ${INDEXR-TOOL_HOME}
bin/tools.sh -settb -t test -c example/test_schema.json
```

Do some query via Drill console

```shell
cd ${DRILL_HOME}
bin/drill-conf
0: jdbc:drill:> select * from indexr.test limit 10;
```