Welcome to the cleanframes wiki!

`cleanframes` is a library that resolves transformations for all parameters defined in a case class.

The core class is a type-class ```Cleaner```.

Library provides:
* basics transformations for primitives (catalyst friendly)
* API for plain scala functions that will be resolved as [Spark UDFs](https://docs.databricks.com/spark/latest/spark-sql/udf-scala.html)

Refer to package `cleanframes.instances` to see all instancse provided with the library.