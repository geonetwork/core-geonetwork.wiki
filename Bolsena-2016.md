## Presentations & discussions

#### Monday

* Proposal ready for vote/merge
 * [Solr WFS indexing](https://github.com/geonetwork/core-geonetwork/wiki/WFS-Filters-based-on-WFS-indexing-with-SOLR) (Francois)
 * [Search engines](https://github.com/geonetwork/core-geonetwork/wiki/Search-engines) (Paul)
 * [Draft](https://github.com/geonetwork/core-geonetwork/pull/1527) (Maria & Jose)
 * [Formatting](https://github.com/geonetwork/core-geonetwork/pull/1578)
 * [Remove old XSL service](https://github.com/geonetwork/core-geonetwork/pull/1480) (Francois)
 * [Remove Z39.50 server](https://github.com/geonetwork/core-geonetwork/pull/1502) (Francois)
* On going work
 * API proposal presentation (Francois & Paul)
 * Solr migration presentation (Francois)
* Discussion
 * Roadmap 3.0.x ([stats](https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/stats/timeline?dates=2006-01-21+to+2016-05-20)), 3.2 ?, 4.0 ? (All)
 * CLA - Contributor Licence Agreement ? 
 * Apply and use Checkstyle, Findbugs ? (All)
 * Metadata support in QGIS
 * Accessibility (WCAG AA) testing/support

### Sum-up discussions

* WFS indexing / CFV pending
* Search engines / Merge in GN
 * PR and link to formatter able to use remote URLs
 * Add annotations to main formatter in GN
 * Feature level pages based on Solr ?
* Draft
 * PR to improve
 * Versionning is currently not really working




## Work items

* API (Francois, Jose, anyone else ?)
* Secure AngularJS routes inside admin application
* Is this the best way to extend translations? https://github.com/geonetwork/core-geonetwork/pull/1533
* https://github.com/geonetwork/core-geonetwork/issues/1579

#### Community tools

* Clean up Pull Requests (Accept or reject. There is no try)
* Clean up Issues (are they really issues? priorize)

#### Build & test

* Wro4j:
 * Add build on maven build (Cf. https://github.com/geonetwork/core-geonetwork/tree/3.0.3-staticcache)
* Get e2eTests working / Test at the API level ?
* Review findbugs/checkstyle issues
* Compile JS at build time (https://github.com/geonetwork/core-geonetwork/tree/3.0.3-staticcache)

#### Mapviewer 

* https://github.com/geonetwork/core-geonetwork/issues/1500
* Better use of Ngeo
 * use last version of ngeo (done in wfs-solr-indexing)
 * use gmf instead of ngeo (to have more features), but gmf is not yet in debug-mode (see https://github.com/camptocamp/ngeo/issues/1264)
 * use `ngeoSyncharray` and drag and drop for layermanger see http://camptocamp.github.io/ngeo/master/examples/layerorder.html
 * move annotations to gmf draw features ? (big amount of work)
 * replace vector layer with ngeo feature overlay manager
 * replace search ? (not sure it's usefull)
 * improve main layout with some inspiration from https://camptocamp.github.io/ngeo/master/examples/contribs/gmf/apps/desktop/
 * Use `ngeoPopover` for dropdown menu
 * Use ngeo measure ?
* [SOS support](https://github.com/geonetwork/core-geonetwork/wiki/SOS-support) (Joana/Pim)