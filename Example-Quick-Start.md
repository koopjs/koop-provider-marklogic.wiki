# Steps to setup the example database and install the connector to run against it

## Configure
Edit `gradle-example-app.properties` and set the admin username and password.
Edit `gradle-example-connector.properties` and set the admin username and password.

## Install example database

1. ./gradlew -PenvironmentName=example-app mlDeploy
1. ./gradlew -PenvironmentName=example-app loadExampleData

## Install the connector for the example database

1. ./gradlew -PenvironmentName=example-connector installConnector
1. ./gradlew -PenvironmentName=example-connector installServices
1. ./gradlew -PenvironmentName=example-connector configureKoop runKoop

## Test out the service
* See the top-level service descriptor: http://localhost:9080/marklogic/GDeltExample/FeatureServer
* See the layer 0 descriptor: http://localhost:9080/marklogic/GDeltExample/FeatureServer/0
* Query layer 0 for the first 5 features: http://localhost:9080/marklogic/GDeltExample/FeatureServer/0/query?resultRecordCount=5
* Query layer 0 for the count of features: http://localhost:9080/marklogic/GDeltExample/FeatureServer/0/query?returnCountOnly=true
* Query layer 0 for the count of features where the "domain" is "indiatimes.com": [http://localhost:9080/marklogic/GDeltExample/FeatureServer/0/query?returnCountOnly=true&where=domain='indiatimes.com'](http://localhost:9080/marklogic/GDeltExample/FeatureServer/0/query?returnCountOnly=true&where=domain='indiatimes.com')