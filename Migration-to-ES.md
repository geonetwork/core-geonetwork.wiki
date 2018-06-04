
# Use cases to illustrate why moving to ES is a good option

* Better & more relevant searches eg. combined search in features and records, find similar documents
* Performance
* ...

# Tasks:

Dev branch https://github.com/geonetwork/core-geonetwork/tree/es

## High priority

* Removing Lucene dependency
* Adding ESClient dependency or JEST
* Create a module for search and indexing and make core depends on them
* Proxy 
    * Add user privileges to search queries
    * Add user info to search response
    * Turn off current proxy see https://github.com/geonetwork/core-geonetwork/blob/3.4.x/web/src/main/webResources/WEB-INF/web.xml#L392-L407
    * eg. https://github.com/geonetwork/core-geonetwork/blob/710d66161a1efbe8088ade1aba78f13cc64c3786/solr/solr-bridge/src/main/java/org/fao/geonet/solr/SolrHTTPProxy.java
* CSW 
    * eg. https://github.com/geonetwork/core-geonetwork/commit/a057c6259c5e43767850d95d409b827137a27324
* How to integrate ES for running tests ? to installer ?
* UI
    * Define response content ? using json object in response for some fields instead of string separated eg. links, contact


## Lower priority

* Do not fail on startup if ES is not available
* Define how to implement multilingual support
* Define which protocols must be supported
* Lucene's features to implement or not:
     * Search logger
     * XSLUtils get index fields



# Reference documents:

* Solr POC https://github.com/geonetwork/core-geonetwork/compare/3.2.x...titellus:solr?expand=1