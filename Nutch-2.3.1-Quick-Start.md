# Prerequisites

- [Nutch 2.3.1](http://www.apache.org/dyn/closer.cgi/nutch/)
- [HBase 0.98.8-hadoop2](http://archive.apache.org/dist/hbase/hbase-0.98.8/hbase-0.98.8-hadoop2-bin.tar.gz)
- [Elasticsearch 1.7](https://hub.docker.com/_/elasticsearch/)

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

###### 1. Edit `$NUTCH_HOME/conf/nutch-site.xml` file:

```
<configuration>
 <property>
    <name>http.agent.name</name>
    <value>Spider</value>
  </property>
  <property>
    <name>storage.data.store.class</name>
    <value>org.apache.gora.hbase.store.HBaseStore</value>
    <description>Default class for storing data</description>
  </property>
  <property>
    <name>plugin.includes</name>
    <value>protocol-httpclient|urlfilter-regex|parse-(text|tika|js)|index-(basic|anchor)|query-(basic|site|url)|response-(json|xml)|summary-basic|scoring-opic|urlnormalizer-(pass|regex|basic)</value>
  </property>
  <property>
    <name>db.ignore.external.links</name>
    <value>true</value>
  </property>
  <property>
    <name>parser.character.encoding.default</name>
    <value>utf-8</value>
  </property>
  <property>
    <name>http.content.limit</name>
    <value>6553600</value>
  </property>
</configuration>
```

###### 2. Edit `$NUTCH_HOME/conf/gora.properties` file:

Add this line to it:

```
gora.datastore.default=org.apache.gora.hbase.store.HBaseStore
```

###### 3. Edit `$NUTCH_HOME/conf/hbase-site.xml` file:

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
    <name>hbase.zookeeper.quorum</name>
    <value>hunguyen</value>
  </property>
</configuration>
```

###### 4. Edit `$NUTCH_HOME/ivy/ivy.xml` file:

Add these lines to it:

```
    <dependency org="org.apache.gora" name="gora-hbase" rev="0.6.1" conf="*->default" />
    <dependency org="org.apache.hbase" name="hbase-common" rev="0.98.8-hadoop2" conf="*->default" />
```

###### 5. Build Nutch:

```
ant eclipse -verbose
ant runtime
```

###### 6. Create `seed` URLs:

```
mkdir urls
cd urls
vim seed.txt
```

Add some URLs to `seed.txt` file

###### 7. Run Nutch:

```
cd $NUTCH_HOME/runtime/local/bin
./nutch inject file:///path/to/your/seed/urls/folder
./nutch generate -topN 10
./nutch fetch -all
./nutch parse -all
./nutch updatedb -all
```

# Nutch with Elasticsearch

###### 1. Change the configuration of `$NUTCH_HOME/conf/nutch-site.xml` file to:

```
<configuration>
 <property>
    <name>http.agent.name</name>
    <value>Spider</value>
  </property>
  <property>
    <name>storage.data.store.class</name>
    <value>org.apache.gora.hbase.store.HBaseStore</value>
    <description>Default class for storing data</description>
  </property>
  <property>
    <name>plugin.includes</name>
    <value>protocol-httpclient|urlfilter-regex|parse-(text|tika|js)|index-(basic|anchor)|query-(basic|site|url)|response-(json|xml)|summary-basic|scoring-opic|urlnormalizer-(pass|regex|basic)|indexer-elastic</value>
  </property>
  <property>
    <name>db.ignore.external.links</name>
    <value>true</value>
  </property>
   <property>
    <name>elastic.host</name>
    <value>elasticsearch</value>
  </property>
  <property>
    <name>elastic.port</name>
    <value>9300</value>
  </property>
  <property>
    <name>elastic.cluster</name>
    <value>elasticsearch</value>
  </property>
  <property>
    <name>elastic.index</name>
    <value>webpage</value>
  </property>
  <property>
    <name>parser.character.encoding.default</name>
    <value>utf-8</value>
  </property>
  <property>
    <name>http.content.limit</name>
    <value>6553600</value>
  </property>
    <property>
    <name>elastic.max.bulk.docs</name>
    <value>250</value>
    <description>Maximum size of the bulk in number of documents.</description>
  </property>
  <property>
    <name>elastic.max.bulk.size</name>
    <value>2500500</value>
    <description>Maximum size of the bulk in bytes.</description>
  </property>
</configuration>
```

###### 2. Run Elasticsearch (running elasticsearch with docker images version 1.7.5 is stable)

###### 3. Index data to Elasticsearch

```
cd $NUTCH_HOME/runtime/local/bin
./nutch index -all
```

# How to import Nutch project to IntelliJ

###### 1. Open IntelliJ

###### 2. Choose `Import Project` -> Choose Nutch folder

###### 3. Choose `Type` is `Eclipse`

###### 4. Choose  `File --> Project Structure`

###### 5. Choose `Libraries --> + --> Java`. Select all libs in `build/lib` folder --> `OK` --> `OK`

###### 6. In `Project Structure` settings. Choose `Modules --> Paths --> Inherit project compile output path --> OK`

# Writing Nutch Plugin

In writing a plugin, you're actually providing one or more *extensions* of the existing *extension-points*. 

- The core Nutch *extension-points* are themselves defined in a plugin, the NutchExtensionPoints plugin (`$NUTCH_HOME/src/plugin/nutch-extensionpoints/plugin.xml`). 

- Each *extension-point* defines an interface that must be implemented by the extension.

Each plugin source directory contains:

- A plugin.xml file that tells Nutch about the plugin.
- A build.xml file that tells ant how to build the plugin.
- A ivy.xml file that describes any dependencies required by the plugin. These are subsequently managed by Apache Ivy.
- The source code of the plugin.

**Note**:

- *Configure `nutch-site.xml` in `$NUTCH_HOME/out/production/{project-name}` like in `$NUTCH_HOME/conf/nutch-site.xml` file*
- *Configure `gora.properties` in `$NUTCH_HOME/out/production/{project-name}` the data store you want to use. One of the following choice*

```
org.apache.gora.hbase.store.HBaseStore
org.apache.gora.cassandra.store.CassandraStore
org.apache.gora.accumulo.store.AccumuloStore
org.apache.gora.avro.store.AvroStore
org.apache.gora.avro.store.DataFileAvroStore
```

- *Define `plugin` folder location in `nutch-site.xml` in `$NUTCH_HOME/out/production/{project-name}`*. Example

```
  <property>
    <name>plugin.folders</name>
    <value>your/plugin/folder</value>
    <description>Directories where nutch plugins are located.  Each
      element may be a relative or absolute path.  If absolute, it is used
      as is.  If relative, it is searched for on the classpath.</description>
  </property>
```

- *Replace configurations in `$NUTCH_HOME/conf/log4j.properties` to `log4j.properties` in `out` folder for logging to file when you dev Nutch with IntelliJ*

- **All your hostname must define with a ip address**

- *If some dependencies cannot be downloaded from `maven repositories` you can fix `ivysettings.xml` file like this*

```
<ivysettings>

 <!--
   Licensed to the Apache Software Foundation (ASF) under one or more
   contributor license agreements.  See the NOTICE file distributed with
   this work for additional information regarding copyright ownership.
   The ASF licenses this file to You under the Apache License, Version 2.0
   (the "License"); you may not use this file except in compliance with
   the License.  You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

  <!-- you can override this property to use mirrors
          http://repo1.maven.org/maven2/
          http://mirrors.dotsrc.org/maven2
          http://ftp.ggi-project.org/pub/packages/maven2
          http://mirrors.sunsite.dk/maven2
          http://public.planetmirror.com/pub/maven2
          http://ibiblio.lsu.edu/main/pub/packages/maven2
          http://www.ibiblio.net/pub/packages/maven2
  -->
  <property name="jcenter.bintray.com" 
    value="http://jcenter.bintray.com/" 
    override="false"/>
  <property name="oss.sonatype.org" 
    value="http://oss.sonatype.org/content/repositories/releases/" 
    override="false"/>
  <property name="repo.maven.org"
    value="http://repo1.maven.org/maven2/"
    override="false"/>
  <property name="repository.apache.org"
    value="https://repository.apache.org/content/repositories/snapshots/"
    override="false"/>
  <property name="maven2.pattern"
    value="[organisation]/[module]/[revision]/[module]-[revision]"/>
  <property name="maven2.pattern.ext"
    value="${maven2.pattern}.[ext]"/>
  <!-- pull in the local repository -->
  <include url="${ivy.default.conf.dir}/ivyconf-local.xml"/>
  <settings defaultResolver="default"/>
  <resolvers>
    <ibiblio name="jcenter"
      root="${jcenter.bintray.com}"
      pattern="${maven2.pattern.ext}"
      m2compatible="true"
      />
    <ibiblio name="maven2"
      root="${repo.maven.org}"
      pattern="${maven2.pattern.ext}"
      m2compatible="true"
      />
    <ibiblio name="apache-snapshot"
      root="${repository.apache.org}"
      changingPattern=".*-SNAPSHOT"
      m2compatible="true"
      />
    <ibiblio name="restlet"
      root="http://maven.restlet.org"
      pattern="${maven2.pattern.ext}"
      m2compatible="true"
      />
     <ibiblio name="sonatype"
      root="${oss.sonatype.org}"
      pattern="${maven2.pattern.ext}"
      m2compatible="true"
      />
     
    <chain name="default" dual="true">
      <resolver ref="local"/>
      <resolver ref="jcenter"/>
      <resolver ref="maven2"/>
      <resolver ref="sonatype"/>
      <resolver ref="apache-snapshot"/>
    </chain>
    <chain name="internal">
      <resolver ref="local"/>
    </chain>
    <chain name="external">
      <resolver ref="jcenter"/>
      <resolver ref="maven2"/>
      <resolver ref="sonatype"/>
    </chain>
    <chain name="external-and-snapshots">
      <resolver ref="jcenter"/>
      <resolver ref="maven2"/>
      <resolver ref="apache-snapshot"/>
      <resolver ref="sonatype"/>
    </chain>
    <chain name="restletchain">
      <resolver ref="restlet"/>
    </chain>
  </resolvers>
  <modules>

    <!--
    This forces a requirement for other nutch-artifacts to be built locally
    rather than look for them online.
    -->
    <module organisation="org.apache.nutch" name=".*" resolver="internal"/>
    <module organisation="org.restlet" name=".*" resolver="restletchain"/>
    <module organisation="org.restlet.jse" name=".*" resolver="restletchain"/>
  </modules>
</ivysettings>
```

### References

- [Nutch Wiki](http://wiki.apache.org/nutch/#Tutorials)
- [Nutch Plugin Tutorial](https://florianhartl.com/nutch-plugin-tutorial.html)
- [About Nutch Plugin](http://wiki.apache.org/nutch/AboutPlugins)
- [Run Nutch in Eclipse](https://wiki.apache.org/nutch/RunNutchInEclipse)
