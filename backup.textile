import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
import org.apache.spark.SparkConf
import org.apache.spark.sql.functions._

object SimpleApp {

  def main(args: Array[String]) {

    val conf = new SparkConf().setAppName("Simple Application")
    val sc = new SparkContext(conf)
    val sqlContext = new org.apache.spark.sql.hive.HiveContext(sc)
    import sqlContext.implicits._

    val readStart = System.nanoTime()
    // The results of SQL queries are themselves DataFrames and support all normal functions.
    //val sqlDF = sqlContext.sql("SELECT * FROM customers")
    //val sqlDF = sqlContext.sql("SELECT * FROM hfc_modem") //Elapsed Time : Reading 256661784 took 21 in second
    val sqlDF = sqlContext.sql("SELECT * FROM post39")
    val readEnd = System.nanoTime()
    println("============= Elapsed Time : " + "Reading " + sqlDF.count() + " took " + (readEnd - readStart)/ 1000000000 + " in second")
    sqlDF.show()

    //concatenate x1, x2, x3 and write it to post40
    val writeStart = System.nanoTime()
    sqlDF.select(sqlDF.col("x1"), sqlDF.col("x2")).write.mode("overwrite").saveAsTable("peas");
    val writeEnd = System.nanoTime() //============= Elapsed Time : Writing 20000000 took 13 in second
    println("============= Elapsed Time : " + "Writing " + sqlDF.count() + " took " + (writeEnd - writeStart)/ 1000000000 + " in second")

    val df = sqlContext.sql("SELECT * FROM peas")
    df.show()

  }

}



