

## Reading the ADAM parquet format
Start the spark-shell and enter:

```
val sqlContext = new org.apache.spark.sql.SQLContext(sc)
val parquetFile = sqlContext.parquetFile("/adamcloud/SRR062634.adam")
```

or if using file from HDFS:

```
val parquetFile = sqlContext.parquetFile("hdfs://hdfs-namenode:9000/SRR062634b.adam")
```

### Counting the nb of records
```
parquetFile.count()
```