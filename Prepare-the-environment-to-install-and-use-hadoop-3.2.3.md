## 1 - Java Version
hadoop supports versions of java 8 and 11, but on the official page it indicates that version hadoop 3.3.3 supports java 11 but even so they ask to compile it with java 8 [link](https://cwiki.apache.org/confluence/display/HADOOP/Hadoop+Java+Versions)
![image](https://user-images.githubusercontent.com/85137924/162327911-1d18331e-1cbf-4c25-af3e-2ab3d472898d.png)

### How to install java 8, if required...
```
sudo apt install openjdk-8-jdk  
```

### How to switch between java versions installed on your machine
```
sudo update-alternatives --config java  
```

![image](https://user-images.githubusercontent.com/85137924/162328913-ff9384b1-6bad-48e6-8933-41c8ca9a1e54.png)  
and select an option  

## 2 - Download and install Hadoop
```
wget https://downloads.apache.org/hadoop/common/hadoop-3.2.3/hadoop-3.2.3.tar.gz  
```

or direct download in the official page [hadoop download](https://downloads.apache.org/hadoop/common/)

### Decompress file
```
tar -xzvf hadoop-3.2.3.tar.gz
```

### Open .bashrc with text editor (example whit vim editor)
```
sudo vim .bashrc
```

### Paste at the end .bashrc
```
#hadoop related options
export HADOOP_HOME=/home/hdoop/hadoop-3.2.3
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/nativ"
```
Save and execute
```
source ~/.bashrc
```

### Open with text editor this file (example with vim editor)
```
sudo vim $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```
If file not exists, then change the hadoop version in the file .bashrc -> line
*export HADOOP_HOME=/home/hdoop/hadoop-x.x.x*

### Search this line JAVA_HOME  
![image](https://user-images.githubusercontent.com/85137924/163684938-0be031c3-d187-40f8-bfea-6f6781ccc1ce.png)

### And paste your path java, in my example is: */usr/lib/jvm/java-8-openjdk-amd64/bin/javac*
![image](https://user-images.githubusercontent.com/85137924/163685028-27490bf0-9ccf-49e2-9d60-ba15fd9b9229.png)
if you have your java version in another path, run this in terminal:
```
which javac | readlink -f /usr/bin/javac
```
### Open with text editor this file (vim editor)
```
sudo vim $HADOOP_HOME/etc/hadoop/core-site.xml
```
### Add this between the following two linear
![image](https://user-images.githubusercontent.com/85137924/163685219-9a50f7dd-38e2-4291-b298-47ae933f4c36.png)
```
        <property>
                <name> hadoop.tmp.dir </name>
                <value> /home/hdoop/tmpdata </value>
        </property>
        <property>
                <name> fs.default.name </name>
                <value> hdfs://127.0.0.1:9000 </value>
        </property>
```
![image](https://user-images.githubusercontent.com/85137924/163685335-571ee542-196d-478d-8cab-e9de5500360d.png)

### Open with text editor this file (vim editor)
```
sudo vim $HADOOP_HOME/etc/hadoop/hdfs-site.xml
```
### Add this between the following two linear
![image](https://user-images.githubusercontent.com/85137924/163685219-9a50f7dd-38e2-4291-b298-47ae933f4c36.png)

```
        <property>
                <name> dfs.data.dir </name>
                <value> /home/hdoop/dfsdata/namenode </value>
        </property>
        <property>
                <name> dfs.data.dir </name>
                <value> /home/hdoop/dfsdata/datanode </value>
        </property>
        <property>
                <name> dfs.replication </name>
                <value> 1 </value>
        </property>
```
![image](https://user-images.githubusercontent.com/85137924/163685516-2f2e3582-1854-45b4-84ab-e19f121fa978.png)


### Same steps for the following files...
```
sudo vim $HADOOP_HOME/etc/hadoop/mapred-site.xml
```
```
        <property>
                <name> mapreduce.framework.name </name>
                <value> yarn </value>
        </property>
```

### Same steps for the following files...
```
sudo vim $HADOOP_HOME/etc/hadoop/yarn-site.xml
```
delete the line between tags <configuration> </configuration>

```
        <property>
                <name> yarn.nodemanager.aux-services </name>
                <value> mapreduce_shuffle </value>
        </property>
        <property>
                <name> yarn.nodemanager.aux-services.mapreduce.shuffle.class </name>
                <value> org.apache.hadoop.mapred.ShuffleHandler </value>
        </property>
        <property>
                <name> yarn.resourcemanager.hostname </name>
                <value> 127.0.0.1 </value>
        </property>
        <property>
                <name> yarn.acl.enable </name>
                <value> 0 </value>
        </property>
        <property>
                <name> yarn.nodemanager.env-whitelist </name>
                <value> JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PERPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME </value>
        </property>
```


### Format name node hadoop
```
 hdfs namenode -format
```

### Init Hadoop
```
cd hadoop-3.2.3/sbin/
./start-dfs.sh
./start-yarn.sh
jps
```

### Open Hadoop in your Web navigator
```
http://localhost:9870
http://localhost:9864
http://localhost:8088
```

reference link: https://www.youtube.com/watch?v=BHF3rtylfPQ