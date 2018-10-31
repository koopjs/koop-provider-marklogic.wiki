# Data Sources Array
Data sources may now be specified as an array of either views or SPARQL queries. Note that the original method of specifying the view(s) is still valid.
## Specification
The dataSources element should be at the top-level of a layer definition in the Service Descriptor. This should be used in place of the "schema", "view" and "joins" elements. It should be an array of objects describing each view or SPARQL query. The first of which should NOT contain a "joinOn" element, but each subsequent view/query must have a "joinOn" element.
## Examples
### - Single View
      "dataSources" : [
        {
          "source" : "view",
          "schema": "GDeltGKG",
          "view" : "Article"
        }
      ]
### - Single SPARQL
      "dataSources" : [
        {
          "source" : "sparql",
          "query" : "select ?OBJECTID ?sparql_url ?DocId WHERE { ?OBJECTID <http://marklogic.com/objectid> ?sparql_url . ?OBJECTID <http://marklogic.com/uri> ?DocId }",
          "fields" : {
            "OBJECTID" : { "scalarType" : "long" },
            "sparql_url" : { "scalarType" : "string" },
            "DocId" : { "scalarType" : "string" }
          }
        }
      ]
### - View + SPARQL
      "dataSources" : [
        {
          "source" : "view",
          "schema": "GDeltGKG",
          "view" : "Article"
        },
        {
          "source" : "sparql",
          "query" : "select ?OBJECT_ID ?sparql_url WHERE { ?OBJECT_ID <http://marklogic.com/objectid> ?sparql_url . }",
          "joinOn" : {
            "left" : "OBJECTID",
            "right" : "OBJECT_ID"
          },
          "fields" : {
            "OBJECT_ID" : { "scalarType" : "long" },
            "sparql_url" : { "scalarType" : "string" }
          }
        }
      ]
### - SPARQL + View
      "dataSources" : [
        {
          "source" : "sparql",
          "query" : "select ?OBJECT_ID ?sparql_url ?DocId WHERE { ?OBJECT_ID <http://marklogic.com/objectid> ?sparql_url . ?OBJECT_ID <http://marklogic.com/uri> ?DocId }",
          "fields" : {
            "OBJECT_ID" : { "scalarType" : "long" },
            "sparql_url" : { "scalarType" : "string" },
            "DocId" : { "scalarType" : "string" }
          }
        },
        {
          "source": "view",
          "schema": "GDeltGKG",
          "view": "Article",
          "fields": {
            "OBJECTID": {
              "scalarType": "string"
            },
            "url": {
              "scalarType": "string"
            }
          },
          "joinOn" : {
            "left" : "OBJECT_ID",
            "right" : "OBJECTID"
          }
        }
      ]
# SPARQL Views
## Specification
## Examples
### Including as a the base view - either using the dataSources array or not.
# Add Alias Fields
An alias maybe included in field definitions. The alias will then be included in the field descriptors of the results.
## Example
# Included Fields
A subset of fields per view may be specified to limit the fields in the result set. If this element is included, only the fields listed in the array will be included in the results. If this element is not included, all fields will be included.
## Example
# Role-Based Access Control
Default roles and users are created during configuration. These roles can grant the right to read the Service Descriptors and therefore to use the service and/or the right to update the Service Descriptors. It also makes the default collection for Service Descriptors ("http://marklogic.com/feature-services") a protected collection. Please see [Security](https://github.com/koopjs/koop-provider-marklogic/wiki/Security) for more information.
## Protected Collection
## Roles
## Users
# Basic Authentication Passthrough Switch
When Basic Authentication is used to send user credentials to the NodeJS service, that information may be forwarded to the MarkLogic application server by setting the "koopMlAuthenticationForwarding" property to true in your gradle-<env>.properties file.
## Example
# MarkLogic Authentication Type Switch
The type of authorization used to connect to MarkLogic may be specified with the "koopMlAuthenticationType" property in your gradle-<env>.properties file.
## Catch
## Examples
