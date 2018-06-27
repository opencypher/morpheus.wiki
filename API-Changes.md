## 0.1.4

### CsvDataSource

* Import statement:

```scala
// From
import org.opencypher.spark.api.io.csv.CsvDataSource

// To
import org.opencypher.spark.api.GraphSources
```

* Example usage

```scala
session.registerSource(Namespace("myDataSource"), GraphSources.fs(rootPath = graphDir).csv)
```