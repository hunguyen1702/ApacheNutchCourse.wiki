# Prerequisites

- [Nutch 2.3.1](http://www.apache.org/dyn/closer.cgi/nutch/)
- [HBase 0.98.8-hadoop2](http://archive.apache.org/dist/hbase/hbase-0.98.8/hbase-0.98.8-hadoop2-bin.tar.gz)

# Configure & Run HBase

###### 1. Extract the downloaded file, and change to the newly-created directory.

```
$ tar xzvf hbase-<?eval ${project.version}?>-bin.tar.gz
$ cd hbase-<?eval ${project.version}?>/
```

###### 2. Edit `hbase-env.sh` file: uncommented this line and change `JAVA_HOME` to your java path

```
export JAVA_HOME=/your/java/home/path
```

###### 3. Edit conf/hbase-site.xml, which is the main HBase configuration file:

```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.cluster.distributed</name>
    <value>false</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/usr/local/zookeeper</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>hunguyen</value>
  </property>
</configuration>
```

###### 4. Edit `conf/regionservers`

```
testuser
```

###### 5. Edit `/etc/hosts`

```
[your_ip] testuser
```

###### 6. `./start-hbase.sh`

*Note: your `testuser` must have access right to `/usr/local` folder*

###### 7. Run `jps` command to check that `HMaster` is running

# Configure & Run Nutch

