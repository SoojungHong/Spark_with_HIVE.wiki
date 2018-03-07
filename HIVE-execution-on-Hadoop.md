
1. go to hive and execute from hadoop in usr\bin\hive 
hive> show databases;
hive> show tables in file_formats;

2. inserting into hive table
https://stackoverflow.com/questions/11053567/inserting-data-into-hive-table

3. How to fix (StackOverflow) 
https://stackoverflow.com/questions/29648179/run-hivefromspark-example-with-master-yarn-cluster


4. 
Add the datanucleus jars using --jars option when you submit and also add hive-site.xml to the driver-classpath so that spark can read hive configuration.

--jars spark/lib_managed/jars/datanucleus-api-jdo-3.2.6.jar,spark/lib_managed/jars/datanucleus-rdbms-3.2.9.jar,spark/lib_managed/jars/datanucleus-core-3.2.10.jar,spark/mysql-connector-java-5.0.8-bin.jar --files hive/conf/hive-site.xml


--jars spark/lib_managed/jars/c,spark/lib_managed/jars/datanucleus-rdbms-3.2.9.jar,spark/lib_managed/jars/datanucleus-core-3.2.10.jar,spark/mysql-connector-java-5.0.8-bin.jar --files hive/conf/hive-site.xml


-----

./usr/share/cmf/common_jars/datanucleus-api-jdo-3.2.6.jar
./usr/share/cmf/common_jars/datanucleus-core-3.2.10.jar
./usr/share/cmf/common_jars/datanucleus-rdbms-3.2.9.jar

Internal Clouder shared lib > 
datanucleus-api-jdo-3.2.6.jar
datanucleus-rdbms-3.2.9.jar
datanucleus-core-3.2.10.jar

(solution) 
spark-shell --jars /usr/share/cmf/common_jars/datanucleus-api-jdo-3.2.6.jar,/usr/share/cmf/common_jars/datanucleus-rdbms-3.2.9.jar,/usr/share/cmf/common_jars/datanucleus-core-3.2.10.jar,/usr/share/cmf/common_jars/mysql-connector-java-5.0.8-bin.jar --files /etc/hive/conf/hive-site.xml

spark-shell --jars /usr/share/cmf/common_jars/datanucleus-api-jdo-3.2.6.jar,/usr/share/cmf/common_jars/datanucleus-rdbms-3.2.9.jar,/usr/share/cmf/common_jars/datanucleus-core-3.2.10.jar,/usr/share/java/mysql-connector-java.jar --files /etc/hive/conf/hive-site.xml

/usr/share/java/mysql-connector-java.jar




