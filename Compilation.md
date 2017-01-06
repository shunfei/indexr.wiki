#### Table Of Contents

* [Requirements](#requirements)
* [Source code](#source-code)
* [Build cpp libs](#build-cpp-libs)
* [Build IndexR](#build-indexr)
* [Build Drill Plugin](#build-drill-plugin)

## Requirements

* JDK 1.8+
* C++ compiler
	* Linux: GCC 4.4.7, or higher version
	* Mac: We use LLVM 7.0.0, other versions should work as well
* Maven 3.0+

## Source code

* IndexR Project - [github.com/shunfei/indexr](https://github.com/shunfei/indexr)
	
```shell
$> git clone git@github.com:shunfei/indexr.git
$> cd indexr
$> git checkout <lates-release-tag>
```

* Infobright java compression lib project - [github.com/shunfei/infobright-4.0.7](https://github.com/shunfei/infobright-4.0.7)

```shell
$> git clone git@github.com:shunfei/infobright-4.0.7.git
$> cd infobright-4.0.7
$> git checkout <lates-release-tag>
```
	
* IndexR Apache Drill plugin - [github.com/shunfei/drill](https://github.com/shunfei/drill)

```shell
$> git clone git@github.com:shunfei/drill.git
$> cd drill
# For Drill 1.8.0
$> git checkout indexr-drill-1.8.0
# For Drill 1.9.0
$> git checkout indexr-drill-1.9.0
```

Currently IndexR plugin is not yet in official Apache Drill project, and we are working into it.

## Build cpp libs

* Follow the instruction([github.com/shunfei/infobright-4.0.7](https://github.com/shunfei/infobright-4.0.7)), and generate compression libs.

* At the root path of IndexR project, create a folder `lib`, and copy the generated libs into it.

```shell
$> cd .../indexr
$> mkdir -p lib
$> cp .../infobright-4.0.7/java_lib/* lib/
$> ls lib/
```

## Build IndexR

* Go to IndexR project folder. Check the compilation environment setting.

```shell
$> cd .../indexr
$> git checkout <latest_release_tag>
$> vim script/env.sh
```

Make sure `MAVEN_PATH` point to your maven local repository path.

```shell
# local maven repo path
export MAVEN_PATH=`mvn help:evaluate -Dexpression=settings.localRepository | grep -v '\[INFO\]'`
```

* Run compilation scripts.

```shell
$> sh script/setup_all.sh
$> sh script/release_all.sh
$> ls distribution/indexr-<version>
```

Expected to list some generated folders:

```
indexr-drill/ indexr-hive/  indexr-tool/  lib/
```

They are what we need for deployment.

## Build Drill Plugin

* Go to IndexR Apache Drill project folder, and build Drill IndexR plugin.

```shell
$> cd .../drill

# For Drill 1.8.0
$> git checkout indexr-drill-1.8.0
# For Drill 1.9.0
$> git checkout indexr-drill-1.9.0

$> cd contrib/storage-indexr
$> mvn clean install -DskipTests
$> ls contrib/storage-indexr/target/drill-indexr-storage-<version>.jar 
```

`drill-indexr-storage-<version>.jar` is the jar file we need for deployment.
