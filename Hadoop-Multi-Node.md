After you success install hadoop on single node, next we continue to install hadoop multi node. You can use virtual Box or another VMWare if you doesn't have some computer to make cluster.

If you use VirtualBox, make a clone of your ubuntu. If you have enough space, you can do `full clone`, or `linked clone` if your space not much enough. Now you have 2 VM.<br>
### Run both of the VM
* Check IP on both VM by typing `ifconfig` <br>
If both of your VM not show, first install net-tools by typing `sudo apt-get install net-tools`. Then check again your IP on both VM.
* Look at enp0s8 your IP, if your IP doesn't show, force enp0s8 interface to get an IP by typing `sudo dhclient enp0s8` on both VM.
* After you get an IP on both VM, next we rename hostname on each VM `sudo nano /etc/hostname` and rename it with i.e hadoop01.org on your master, and hadoop02.org on slaves
* Next setting your hosts and add both IP address on both VM `sudo nano /etc/hosts`<br>
![Screenshot from 2019-09-24 13-20-41](https://user-images.githubusercontent.com/42179395/65486236-206aa500-dece-11e9-9941-22179f645c4d.png)<br>
* Restart your networking to make an effect<br>
`sudo service network-manager restart` <br>
Close your terminal and open it again.
- - - -
### Add Authorized Keys
After all nodes was setting with correct networking, now we copy keypairs on one VM to another.<br>
On master node<br>
```
   su - hadoop
   ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop@hadoop02.org
```
On slave node<br>
```
   su - hadoop
   ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop@hadoop01.org
```
- - - -
### Hadoop Multi Node Configuration
Go to your hadoop configuration directory like yo do in single node,<br>
* Configure slaves
Editing this just in your master node, and replace with
```
   hadoop01.org
   hadoop02.org
```
* Configure core-site.xml<br>
```html
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://hadoop01.org:9000</value>
  </property>
```

* Configure hdfs-site.xml<br>
```html
<configuration>
   <property>
     <name>dfs.replication</name>
     <value>2</value>
   </property>
   <property>
    <name>dfs.namenode.name.dir</name>
    <value>file:///usr/local/hadoop/datastorage/namenode</value>
  </property>
  <property>
    <name>dfs.namenode.data.dir</name>
    <value>file:///usr/local/hadoop/datastorage/datanode</value>
  </property>
  <property>
     <name>dfs.permissions</name>
     <value>false</value>
   </property>
</configuration>
```

* Configure yarn-site.xml<br>
```html
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-service.mapreduce.shuffle.class</nam$
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
  <property>
    <name>yarn.resourcemanager.hostname</name>
    <value>hadoop01.org</value>
  </property>
  <property>
    <name>yarn.resourcemanager.address</name>
    <value>${yarn.resourcemanager.hostname}:8032</value>
  </property>
</configuration>
```

* Start your hadoop service on each VM, do as like in single node.