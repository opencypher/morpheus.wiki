### This tutorial describes how to set up CAPS within a Zeppelin notebook

#### Setup
1. Download the CAPS jar from ... TODO

1. Follow the Zeppelin 0.7.3. [Quick Start](https://zeppelin.apache.org/docs/0.7.3/install/install.html) instructions. Note: The graph visualisations require version 0.8.0-SNAPSHOT, which you would have to build manually.

1. Ensure that the Zeppelin server is running (`$ZEPPELIN_HOME/bin/zeppelin.sh`) and head to [http://localhost:8080](http://localhost:8080)

1. In Zeppelin click on `Notebook` -> `Import Note` and import the Note from [http://gist.....](http://gist.....)

1. Add CAPS as an interpreter dependency
   - Go to the Interpreter (`anonymous` -> `Interpreter`) settings
   - Find the `spark` interpreter and click on `edit` 
   - In the `Dependencies` section, add the path to the CAPS jar file
   - Click on `save`