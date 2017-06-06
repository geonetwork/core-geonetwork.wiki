## Presentations & discussions

* UI https://github.com/geonetwork/core-geonetwork/pull/1867
* API discussion 

  * Old services removal

  * Standard services (eg. CSW, Atom) cf. https://github.com/geonetwork/core-
geonetwork/pull/1900#discussion_r117707971

* Moving to ES: Indexing WFS & indexing catalogue content (https://github.com/geonetwork/core-geonetwork/pull/1966)
* Testing: cucumber experience in NL ?
* uri strategy and content negotiation
* ISO19115-3: Add to GN default schema ? 
* User projects

  * geocat.ch
  * nationaalgeoregister.nl

* Modernize/Restyle the GeoNetwork website? (http://geonetwork-opensource.org/)
* Dataset centric examples of Geonetwork with good styling (https://github.com/geonetwork/core-geonetwork/pull/1867)
* Examples of CesiumJS + GN3 (update to new versions of CesiumJS, TerrainProvider for examples)


## Work items

* Release of 3.2.2? and 3.4.0 ?

* API 

  * Finish migration of pending services (harvesters, thesaurus, reports, etc).
  * Add validations for DTO and domain objects.

* Remove old Jeeves services in develop branch.
* Elastic search migration
  * WFS filter improvements https://github.com/camptocamp/sextant-geonetwork/pull/24
  * Replace search statistics in db by ES

* Review code quality rules for checkstyle to fix them and agree on the rules to use (Sun vs Google)

* Remove subversion ? or improve error on startup

* Review/merge of pull requests.