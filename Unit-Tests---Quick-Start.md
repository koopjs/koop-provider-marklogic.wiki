# Unit test steps for the Koop Provider MarkLogic.

1. ./gradlew -PenvironmentName=example mlDeploy
1. ./gradlew -PenvironmentName=example installConnector
1. ./gradlew -PfsConfig=example -PenvironmentName=example installServices
1. ./gradlew -PenvironmentName=example runKoop
1. ./gradlew -PenvironmentName=example loadExampleData
1. ./gradlew -PenvironmentName=example loadZipCodeBoundaryData (might not need this one, not sure yet).
