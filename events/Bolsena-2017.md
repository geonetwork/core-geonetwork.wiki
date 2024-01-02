## Presentations & discussions

* Releases & roadmap
  * release 3.2.2 (Jose)
  * merge in develop
  * create a branch 3.4.x
  * make 3.4.0 depending on the work done and if "stable" enough?
  * What will be the next one 3.6.x/4.0.x
* User Interface
  * Dataset centric examples of Geonetwork with good styling (https://github.com/geonetwork/core-geonetwork/pull/1867)
  * Maps & themes to guide users eg. Sweden https://www.geodata.se/geodataportalen
  * Examples of CesiumJS + GN3 (update to new versions of CesiumJS, TerrainProvider for examples)
  * UI theming using API mode (https://github.com/camptocamp/sextant-geonetwork/pull/18)
* User projects
  * geocat.ch
  * nationaalgeoregister.nl
  * sextant / Map & WPS
  * www.geodata.se/geodataportalen
* API discussion 
  * Old services removal
  * Standard services (eg. CSW, Atom) cf. https://github.com/geonetwork/core-geonetwork/pull/1900#discussion_r117707971
  * [URI strategy and content negotiation](../archive/uri-strategy-&-content-negotiation)
* Features & dev
  * Moving to ES: Indexing WFS & indexing catalogue content (https://github.com/geonetwork/core-geonetwork/pull/1966)
  * Facets using multiple values for a facet: current implementation only allows 1 item selected per facet, not very useful in cases where a metadata can have several values for a facet item, like Topic Categories. (https://github.com/geonetwork/core-geonetwork/wiki/201411HierarchicalFacetSupport)
  
  * ISO19115-3: Add to GN default schema ? No. Use https://github.com/metadata101/iso19115-3/tree/develop/src/main/plugin/iso19115-3
  * Review code quality rules for checkstyle to fix them and agree on the rules to use (Sun vs Google)
  * Testing: cucumber experience in NL ?
* Community & conferences
  * Modernize/Restyle the GeoNetwork website? (http://geonetwork-opensource.org/)
  * Workshops & presentations at FOSS4G(-EU https://europe.foss4g.org/2017/Workshops), INSPIRE conference 
  * OSGeo live updated
  * Website: Add Case Studies page to share experiences of projects using GeoNetwork. Actually we have the gallery (http://geonetwork-opensource.org/gallery/gallery.html), but thats just a list of GeoNetwork installations. 


## Work items

* Review/merge of pull requests (https://github.com/geonetwork/core-geonetwork/pulls)

* API 
  * Finish migration of pending services (harvesters, thesaurus, reports, etc). 
  * Remove old Jeeves services in develop branch.
  * Add validations for DTO and domain objects.

* Elasticsearch migration
  * WFS filter improvements https://github.com/camptocamp/sextant-geonetwork/pull/24 - heatmaps, camel processing admin console, ... ?
  * Index catalog content in ES (for making dashboard) https://github.com/geonetwork/core-geonetwork/pull/1966
  * Replace search statistics in db by ES

* Misc.
  * Remove subversion ? or improve errors on startup