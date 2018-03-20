1. remove folder in HDFS (for example, the folder is the artifact of the Hive table creation) 
hadoop dfs -rmr /path 

2. Inserting (adding) one row into Hive table 
hive> insert into cooked_pea_account partition (date='2018-01-01',hour=03) values (228918879,92017266,3445801,13671760,'481C4CC6B7A','CUSTOMER','2018-01-01 00:57:25','2018-03-15 13:33:06',2,100.0,112354305);

3. How to create Hive table 
CREATE EXTERNAL TABLE cooked_pea_account
(
   party_id           BIGINT,
   building_port_id   BIGINT,
   cpe_equipment_id   BIGINT,
   cpe_port_id        BIGINT,
   cpe_mac            STRING,
   `trigger`          STRING,
   ts_created         TIMESTAMP,
   ts_received        TIMESTAMP,
   meta_past_id       BIGINT,
   score              DOUBLE,
   root_id            BIGINT
)
PARTITIONED BY
   (`date`DATE,
    hour INT)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
           WITH SERDEPROPERTIES ('colelction.delim' = '\u0002',
                                 'field.delim' = '\u0001',
                                 'mapkey.delim' = '\u0003',
                                 'serialization.format' = '\u0001')
STORED AS
   INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat'
   OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat';
