### This tutorial describes how to set up CAPS within a Zeppelin notebook

#### Setup
1. Build [CAPS](https://github.com/opencypher/cypher-for-apache-spark) locally using `mvn clean install`

1. Follow the Zeppelin 0.7.3. [Quick Start](https://zeppelin.apache.org/docs/0.7.3/install/install.html) instructions. Note: The graph visualisations require version 0.8.0-SNAPSHOT, which you would have to build manually

1. Ensure that the Zeppelin server is running (`$ZEPPELIN_HOME/bin/zeppelin.sh`) and head to [http://localhost:8080](http://localhost:8080)

1. In Zeppelin click on `Notebook` -> `Import Note` and import the following [Note](https://gist.githubusercontent.com/pstutz/44b3990c6adc3f9966b5a603ede59b5d/raw/04c0cd9726c3348bbb0d1081553be9cc794976f3/zeppelin-notebook.json)

1. You should see a note called `Cypher for Apache Spark Example` in the list of notes. Click it to open the CAPS demo.

1. Add CAPS as an interpreter dependency
   - Go to the Interpreter (`anonymous` -> `Interpreter`) settings
   - Find the `spark` interpreter and click on `edit` 
   - In the `Dependencies` section, add the path to the CAPS jar file
   - Set the `zeppelin.spark.useHiveContext` setting to `false`
   - Click on `save`

1. Import the `import org.opencypher.caps.api.util.ZeppelinSupport._` package to include the Zeppelin specific functions 