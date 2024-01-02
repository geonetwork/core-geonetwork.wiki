# Agenda for the Bolsena Code Sprint 2019

Link to the event: [Bolsena_Code_Sprint_2019](https://wiki.osgeo.org/wiki/Bolsena_Code_Sprint_2019)

## Presentations & discussions

* [GeoNetwork 3.8.0](https://github.com/geonetwork/core-geonetwork/pulls?q=is%3Aopen+is%3Apr+milestone%3A3.8.0)
* [OSGeo budget](https://wiki.osgeo.org/wiki/OSGeo_Budget_2019)
* New committers ? Antonio ?
* Java 8 and Java 11 LTS discussion along with Java 11 code sprint results
* [GeoNetwork 4.0.0 based on Elasticsearch](https://github.com/geonetwork/core-geonetwork/pull/2830)
* [ISO19115-3.2018](https://github.com/metadata101/iso19115-3.2018) as a default schema ? in version X ?
* GDPR


## Agenda

* Monday

  * Improvements for metadata workflow
  * Elastic Search prototyping: Francois, Florent, Jose
  * GeoTools 21.x upgrade: Juan Luis, Jody Garnett
  * Afternoon: Kickoff meeting

* Tuesday

  * Elastic Search prototyping: Francois, Florent, Jose
  * Afternoon Coffee Chat: Xerces Technical Debt

* Wednesday

  * Elastic Search prototyping: Francois, Florent, Jose
  * Afternoon Coffee Chat: Technical Debt RDF4J upgrade  

* Thursday

  * Elastic Search prototyping: Francois, Florent, Jose

* Friday

  * Elastic Search prototyping: Francois, Florent, Jose
  * Release GeoNetwork Release 3.8-RC: Paul, Antonio
  * Afternoon Coffee Chat: Technical Debt NGeo Upgrade to OpenLayers 5 or 6?

## Work items

* Technical Debt Accounting - write page on wiki 

  * Write up Xerces "fork" (old version required to use Java in XSLT transforms)
  * RDF4J Upgrade for Java 11
  * NGeo Angular wrapper on OpenLayers 3 upgrade

* Upgrade to GeoTools 21.x. - see search and replace list [stage 3](https://docs.google.com/spreadsheets/d/1oE6mU4jp-ZL5PebgXf-fuhtf7MY5dzSwPqpMtrzdZ94/edit#gid=2055024842) from [java 11 sprint results](http://geotoolsnews.blogspot.com/2019/01/geotools-java-11-code-sprint-results.html).
  
  * It looks like this also includes upgrade to [JTS 1.16.x](http://docs.geotools.org/stable/userguide/welcome/upgrade.html#upgrade-to-jts-1-16)
  
  * This is best done as a team activity as it pretty much ensures merge conflicts.

  * Tentative update to GT20 https://github.com/geonetwork/core-geonetwork/pull/3198

  * Use WFS-NG instead of WFS datastore in [EsWFSFeatureIndexer](https://github.com/geonetwork/core-geonetwork/blob/master/workers/wfsfeature-harvester/src/main/java/org/fao/geonet/harvester/wfsfeatures/worker/EsWFSFeatureIndexer.java) ?

  * Update: Have asked the GeoTools 21.2 release be delayed until next week so we can be sure of a smooth upgrade. So initial update can be to GeoTools 21.1 release, if we have any problems we can fix/test against 21-SNAPSHOT, and then make the 21.2 release with included fix.

* Elasticsearch migration

* Github hooks for better code (eg. indent not following .editorconfig conventions) https://gist.github.com/davetron5000/37350