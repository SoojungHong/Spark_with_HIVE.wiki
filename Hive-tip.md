1. remove folder in HDFS (for example, the folder is the artifact of the Hive table creation) 
hadoop dfs -rmr /path 

2. Inserting (adding) one row into Hive table 
hive> insert into cooked_pea_account partition (date='2018-01-01',hour=03) values (228918879,92017266,3445801,13671760,'481C4CC6B7A','CUSTOMER','2018-01-01 00:57:25','2018-03-15 13:33:06',2,100.0,112354305);
