This sprint will focus on making the first release of GeoNetwork based on Elasticsearch. The version will be named 3.99.0. See https://github.com/geonetwork/core-geonetwork/pull/2830

# Where?

* Remote
* Discussion on https://gitter.im/geonetwork/core-geonetwork

# When?

Monday 20 to Wednesday 22 April 2020

# Who?

* Jose Garcia
* Francois Prunayre
* Arnaud De Groof
* Pierre Mauduit
* Anyone else ?

# Agenda

* Docker composition for easy deployment
* Documentation for installation
* Testing & listing missing functionalities (define roadmap for next steps)
* Improvements
  * ES / Index / Temporal coverage using date range type (see https://www.elastic.co/guide/en/elasticsearch/reference/current/range.html)
  * ES / suggestion / current filter apply
  * ES / sort / Most recent (to easily find latest created)
  * Performance improvement : only update fields when no need to reindex all the records (eg. privileges, category, rating, ...)
* Release a GeoNetwork 3.99.0


# Work summary

## Questions

* Transifex / How to have resources for 2 versions?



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
