This sprint will focus on making the first release of GeoNetwork based on Elasticsearch. The version will be named 3.99.0. See https://github.com/geonetwork/core-geonetwork/pull/2830

# Where?

* Remote
* Discussion on https://gitter.im/geonetwork/core-geonetwork
* Working place https://github.com/geonetwork/core-geonetwork/tree/es

# When?

Monday 20 to Wednesday 22 April 2020

# Who?

* Jose Garcia
* Francois Prunayre
* Arnaud De Groof
* Pierre Mauduit
* Anyone else ?

# Agenda

* Testing & listing missing functionalities (define roadmap for next steps - All)
* Build & deploy
  * [ ] Docker composition for easy deployment (Pierre)
  * [ ] Prefix for module https://github.com/geonetwork/core-geonetwork/pull/4310 (Jose)
* Search
  * [ ] CSW / Checks (Jose)
  * [ ] ES / Index / Temporal coverage using date range type (see https://www.elastic.co/guide/en/elasticsearch/reference/current/range.html) (Francois)
  * [ ] ES / suggestion / current filter apply (Francois)
  * [x] ES / sort / Most recent (to easily find latest created) (Francois)
* Index
  * [ ] Performance improvement : only update fields when no need to reindex all the records (eg. privileges, category, rating, ...)
* UI
  * [ ] UI / Check configuration for facets (Arnaud)
  * [ ] Style / Search / Facet / Long value not truncated properly (eg. in contact) / relates to .text-ellipsis  (Arnaud)
  * [ ] Style / Search / Results / Button with long links not truncated (Arnaud)
  * [ ] UI / Check association - service/dataset/parent/source/... (Arnaud)
  * [ ] Dashboard / Restore and improve KB dashboards (Arnaud)
* If we have time ...
  * [ ] Cleaning & removal of deprecated stuffs (Jose & Francois)
* [ ] Documentation for installation (All)
* [ ] Release a GeoNetwork 3.99.0


# Work summary


## Questions

* Transifex / How to have resources for 2 versions?
* Search / Response / Remove op* ?
* CSW / results_with_summary drop, displayinfo drop?
* CFV to rename branch `es` to `3.99.x` ?
* Docker: how does the process to generate and publish images onto the docker official library work ?


## Bugs

* [ ] 


##  Future work

Roadmap:
* Level 3 ...
* Harvester / ArcSDE / Set thumbnail using FileStore (Jeeves service removed)



# Funding

The following organizations have provided funding or in-kind contributions towards this activity.

* [EEA](https://sdi.eea.europa.eu/)
* [Metawal](http://metawal.wallonie.be/)
* [titellus](https://titellus.net/)
* [Ifremer](https://sextant.ifremer.fr/)
* [camptocamp](https://www.camptocamp.com/)
* [GeoCat](https://www.geocat.net)
* [Spacebel](https://www.spacebel.be/)

If you are interested in financially supporting this activity via OSGeo: [PayPal Donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=LDTWEL3XKUVU8&source=url) or [Sponsorship](https://www.osgeo.org/about/how-to-become-a-sponsor/) is appropriate. The OSGeo treasurer can provide invoice for your records.
