### This tutorial describes how to set up CAPS within a Zeppelin notebook

#### Setup
1. Install [CAPS](https://github.com/opencypher/cypher-for-apache-spark) into your local maven repository using `mvn clean install`

1. Follow the Zeppelin 0.7.3. [Quick Start](https://zeppelin.apache.org/docs/0.7.3/install/install.html) instructions. Note: The graph visualisations require version 0.8.0-SNAPSHOT, which you would have to build manually

1. Ensure that the Zeppelin server is running (`$ZEPPELIN_HOME/bin/zeppelin.sh`) and head to [http://localhost:8080](http://localhost:8080)

1. In Zeppelin click on `Notebook` -> `Import Note` and import the following [Note](https://gist.githubusercontent.com/DarthMax/e1997a639eb94896a84c7689621ceef1/raw/6df3e76040806e1413ca8f10d3f57de0a7553bde/zeppelin-notebook.json)

1. You should see a note called `Cypher for Apache Spark Example` in the list of notes. Click it to open the CAPS demo.

1. This note imports the CAPS package and makes it available inside Zeppelin's Spark environment. It then demonstrates the basic usage of CAPS and it's Zeppelin integration

Below you see a screenshot of running a Cypher query with CAPS running in a Zeppelin notebook:
![CAPS Zeppelin Screenshot](https://raw.githubusercontent.com/opencypher/cypher-for-apache-spark/290dc8fcc6538ddb6160f0f194a77eb084d46fb7/doc/images/zeppelin_screenshot.png)
