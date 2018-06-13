
### Hadoop core components 
![](https://res.infoq.com/articles/Hadoop-Cluster/en/resources/71.png)

### HDFS cluster 
The HDFS cluster is comprised of a NameNode and multiple DataNodes in master-slave architecture as shown.
The NameNode is the data manager responsible for HDFS files and blocks and also the file system namespace. The information is stored persistently on the local drives as the namespace image and the edit log. The NameNode also stores non-persistent information such as location of all the blocks for a given file. The HDFS files are split into blocks to be replicated and stored on DataNodes. Each DataNode periodically syncs up with the NameNode with information on the blocks. The HDFS architecture takes care of the data storage, fault tolerance and loss prevention parts of Apache Hadoop.

![](https://res.infoq.com/articles/Hadoop-Cluster/en/resources/2.png)
