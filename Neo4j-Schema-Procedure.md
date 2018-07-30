In order to use the Neo4j Property Graph Data Source, CAPS requires you to install a custom procedure within Neo4j. The procedure is used to compute the schema of a Neo4j graph on the server side.

The procedure JAR itself can be downloaded from the [GitHub releases page](https://github.com/opencypher/cypher-for-apache-spark/releases), it is named `okapi-neo4j-procedures-*.*.*-cluster.jar`

The Neo4j documentation [explains how to install a custom procedure](https://neo4j.com/docs/developer-manual/current/extending-neo4j/procedures/).

Note that you need to allow the procedure within your `neo4j.conf` file by adding:

```
# Enable schema procedure for Morpheus Neo4j loading
dbms.security.procedures.unrestricted=org.opencypher.okapi.procedures.*
```

To verify if the procedure is correctly installed you can run the following in you Neo4j browser:

`CALL org.opencypher.okapi.procedures.schema`

This should produce a tabular view of the different properties and their types.
