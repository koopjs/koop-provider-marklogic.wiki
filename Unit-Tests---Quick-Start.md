# Unit test steps for the Koop Provider MarkLogic.

## Master branch

1. cp -r example/ config
1. ./gradlew -PenvironmentName=example mlDeploy
1. ./gradlew -PenvironmentName=example installConnector
1. ./gradlew -PfsConfig=example -PenvironmentName=example installServices
1. ./gradlew -PenvironmentName=example loadExampleData
1. ./gradlew -PenvironmentName=example loadGeoLocationData
1. ./gradlew -PenvironmentName=example loadZipCodeBoundaryData
1. ./gradlew -PenvironmentName=example configureKoop runKoop

## unittest brnach

1. ./gradlew -PenvironmentName=unittest mlDeploy
1. ./gradlew -PenvironmentName=unittest installConnector
1. ./gradlew -PfsConfig=test -PenvironmentName=unittest installServices
1. ./gradlew -PenvironmentName=unittest loadExampleData
1. ./gradlew -PenvironmentName=example loadGeoLocationData
1. ./gradlew -PenvironmentName=example loadZipCodeBoundaryData
1. ./gradlew -PenvironmentName=unittest configureKoop runKoop