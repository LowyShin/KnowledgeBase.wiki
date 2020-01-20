## Introduce

Schema-free SQL Query Engine for Hadoop, NoSQL and Cloud Storage, Files(CSV, TSV, Text), RDBMS.

It can be join cross data platform on apache drill.

Official : https://drill.apache.org/

## Install 

### Linux

* Download Drill
  * http://apache.mirrors.hoobly.com/drill/drill-1.17.0/apache-drill-1.17.0.tar.gz
* Run drill-embedded
  * `./drill-embedded`

### Windows

* Install JDK
  * https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
  * Set JAVA_HOME to Windows system environment
* Download Drill
  * http://apache.mirrors.hoobly.com/drill/drill-1.17.0/apache-drill-1.17.0.tar.gz
  * Unzip `tar -xzf apache-drill-1.17.0.tar.gz`
  * Run create working directory on cmd prompt
```cmd
mkdir "%userprofile%\drill"
mkdir "%userprofile%\drill\udf"
mkdir "%userprofile%\drill\udf\registry"
mkdir "%userprofile%\drill\udf\tmp"
mkdir "%userprofile%\drill\udf\staging"
takeown /R /F "%userprofile%\drill"
```
* Run drill-embedded
  * Double click `drill-embedded.bat`



## Links

* Apache Arrow(PyArrow)を使って簡単かつ高速にParquetファイルに変換する
  * https://dev.classmethod.jp/business/bigdata/20190614-apache-arrow-parquet/