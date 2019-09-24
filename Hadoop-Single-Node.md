 # Hadoop Single Node Installation on Ubuntu #
 - - - -
 ### Prerequisite : ###
 * Ubuntu Already 
 * Lastet Java Development Kit (JDK)
 * Hadoop 2.9.2
 - - - -
 ### Installation ###
 #### Java ####
1. Updating Packages<br>
Before begin the installation we need update the current packages installed. <br>
`sudo apt-get update`
2. Install default-java on Ubuntu <br>
`sudo apt-get install default-jdk`<br>
After JAVA was installed, check java is working, type `java --version` on terminal<br>
![Screenshot from 2019-09-24 09-55-08](https://user-images.githubusercontent.com/42179395/65479134-83e8d880-deb6-11e9-981d-eb2c6efa262c.png)

### Hadoop
1. Create User <br>
If you want to install hadoop not in your primary account, you can create a user for hadoop installation,but I recommend you to install hadoop on your primary user account.<br>
create a new user for hadoop environment<br>
`sudo adduser hadoop`<br>
add superuser action for hadoop user<br>
`sudo adduser hadoop sudo`<br> 
After creating the user, you can change your account <br>
`su - hadoop` <br>
![Screenshot from 2019-09-24 10-46-26](https://user-images.githubusercontent.com/42179395/65479689-a0861000-deb8-11e9-812a-058e7388c0b9.png)

2. SSH Installation<br>
SSH or Secure Shell is a program in linux that can do remote on terminal with securely. So, user can run or control program on another computer. We need SSH on Multi Node Hadoop, so hadoop can working parallel with other.<br>
`sudo apt-get install openssh-server`<br>
After installing ssh, we generate keypair(public key cryptography has pair key, public key and private key), type this on your terminal:<br>
`ssh-keygen -t rsa -P ""`<br>
After generate ssh keypair, continue to authorized the keys that was created<br>
`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

3. Hadoop Download<br>
Hadoop can downloaded from [apache site](https://hadoop.apache.org/releases.html)
Here, I use hadoop 2.9.2 version that was installed on my computer. You can get hadoop 2.9.2 version by use `wget` on your terminal. <br>
`wget https://www-us.apache.org/dist/hadoop/common/hadoop-2.9.2/hadoop-2.9.2.tar.gz` <br>
After your download was finish, go to your hadoop download directory by using `cd [your directory download]` <br>
Next, extract your hadoop 2.9.2 <br>
`sudo tar xzf hadoop-2.9.2.tar.gz`<br>
Next, move your hadoop extraction to folder `/usr/local`<br>
`sudo mv hadoop-2.9.2 /usr/local/hadoop/hadoop`<br>
Now your hadoop folder installation was moved to folder /usr/local/hadoop/hadoop

4. Environment Configuration<br>
After you extract and move your hadoop folder to /usr/local/hadoop/hadoop, next you need to configure your hadoop environment in your `~/.bashrc`<br>
`sudo nano ~/.bashrc`<br>
Add this line:<br>
```java 
   #JAVA ENV VARIABLES
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
   export PATH=$PATH:JAVA_HOME/bin
```
```java
   #HADOOP ENV VARIABLES
   export HADOOP_HOME=/usr/local/hadoop/hadoop
   export HADOOP_MAPRED_HOME=$HADOOP_HOME
   export HADOOP_COMMON_HOME=$HADOOP_HOME
   export HADOOP_HDFS_HOME=$HADOOP_HOME
   export YARN_HOME=$HADOOP_HOME
   export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
   export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
   export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib"
```
And save your configuration<br>
Activating your configuration, type `source ~/.bashrc` on your terminal.<br>
After activating your `.bashrc`, check your hadoop environment<br>
Type `hadoop version` on your terminal

5. Hadoop Configuration<br>
Go to your hadoop configuration directory, `cd $HADOOP_HOME/etc/hadoop`<br>
*Edit your hadoop-env.sh<br>
Add java directory on your JAVA_HOME on hadoop-env.sh<br>
* Edit your core-site.xml<br>
```html
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```
* Edit your yarn-site.xml<br>
```html
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-service.mapreduce.shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
</configuration>
```
* Edit your mapred-site.xml
```html
<configuration>
  <property> 
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```
* Create Folder namenode and datanode
This folder will store your metadata on namenode and your data on datanode, so you need to create it first then continue to configure hdfs-site.xml
```
   sudo mkdir -p /usr/local/hadoop/datastorage/namenode
   sudo mkdir -p /usr/local/hadoop/datastorage/datanode
   sudo chown hadoop -R /usr/local/hadoop/datastorage/
   sudo chgrp hadoop -R /usr/local/hadoop/datastorage/
```
* Edit your hdfs-site.xml
```html
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>file:///usr/local/hadoop/datastorage/namenode</value>
  </property>
  <property>
    <name>dfs.namenode.data.dir</name>
    <value>file:///usr/local/hadoop/datastorage/datanode</value>
  </property>
</configuration>
```
6. Formating HDFS <br>
After finish with your configuration, next step is to format your Hadoop Distributed File System. Do this step just once time, if you do this step after saving your data, you will lose your in your HDFS. Type this on your terminal to format your HDFS: <br>
`hdfs namenode -format`

7. Starting Hadoop
Next, you can activate hadoop service that is hdfs and mapreduce, type this on your terminal<br>
```
   start-dfs.sh
   start-yarn.sh
```
To check the process working correctly, type:<br>
`jps`<br>
and you will get display like this,<br>
![Screenshot from 2019-09-24 12-49-29](https://user-images.githubusercontent.com/42179395/65484659-ca93fe00-dec9-11e9-967d-2a2c7c676e5b.png)<br>
There are 5 process on Hadoop service, NameNode, DataNode, ResourceManager, NodeManager, SecondaryNameNode.

7. Monitoring Hadoop from Web Interface
You can monitoring your hadoop from web based interface,open your web browser and go to this address:<br>
To view active nodes and process<br>
`localhost:8088`<br>
To view active datanodes<br>
`localhost:50070`

8. Stopping Hadoop
```
   stop-dfs.sh
   stop-yarn.sh
```