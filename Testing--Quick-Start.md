# Steps to run the tests for the Koop Provider MarkLogic.

1. Ensure mlUsername and mlPassword are set correctly for your environment in gradle-test.properties.
1. ./gradlew -PenvironmentName=test mlDeploy
1. ./gradlew -PenvironmentName=test installConnector
1. ./gradlew -PenvironmentName=test installServices
1. ./gradlew -PenvironmentName=test loadTestData
1. ./gradlew -PenvironmentName=test configureKoop runKoop
1. ./gradlew -PenvironmentName=test test
