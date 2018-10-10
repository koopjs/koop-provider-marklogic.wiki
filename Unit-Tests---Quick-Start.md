# Unit test steps for the Koop Provider MarkLogic.

1. ./gradlew -PenvironmentName=unittest mlDeploy
1. ./gradlew -PenvironmentName=unittest installConnector
1. ./gradlew -PfsConfig=test -PenvironmentName=example installServices
1. ./gradlew -PenvironmentName=unittest loadExampleData
1. ./gradlew -PenvironmentName=unittest --rerun-tasks configureKoopFromProperties
1. ./gradlew -PenvironmentName=unittest runKoop