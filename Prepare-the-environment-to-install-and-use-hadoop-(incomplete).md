## 1 - Java Version
hadoop supports versions of java 8 and 11, but on the official page it indicates that version hadoop 3.3.3 supports java 11 but even so they ask to compile it with java 8 [link](https://cwiki.apache.org/confluence/display/HADOOP/Hadoop+Java+Versions)
![image](https://user-images.githubusercontent.com/85137924/162327911-1d18331e-1cbf-4c25-af3e-2ab3d472898d.png)

### How to install java 8, if required...
> sudo apt install openjdk-8-jdk  

### How to switch between java versions installed on your machine
> sudo update-alternatives --config java  

![image](https://user-images.githubusercontent.com/85137924/162328913-ff9384b1-6bad-48e6-8933-41c8ca9a1e54.png)  
and select an option  

## 2 - Download and install Hadoop
### Decompress file
> tar -xzvf hadoop-*****.tar.gz
