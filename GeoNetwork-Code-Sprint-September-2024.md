# When & Where?
* 23 to 27 September
* The sprint will be on site at the GeoCat office in Bennekom,
Veenderweg 13, 6721 WD Bennekom, The Netherlands
* Discussions https://app.gitter.im/#/room/#Geonetwork-codesprint-sep-2024:gitter.im
* Meeting room https://meet.google.com/pud-qcfx-qoe


# Participants

* Francois Prunayre (in Bennekom)
* Olivia Guyot (remote)
* Géry Nicolay - Spacebel (in Bennekom)
* Jose Garcia (in Bennekom)
* Juan Luis Rodriguez Ponce (in Bennekom)
* Rosa Briones (in Bennekom)


# Sponsors

* [EEA](https://sdi.eea.europa.eu/catalogue)
* [Service Public de Wallonie - Metawal](https://metawal.wallonie.be/)
* [GeoCat](https://www.geocat.net/)
* titellus
* [Camptocamp](https://camptocamp.com/)

# Agenda / Ideas


## Monday meeting at 17h CEST
* Participants: All
* When: Monday, 17h CEST
* Google meet: https://meet.google.com/pud-qcfx-qoe
* Video: https://drive.google.com/file/d/121e5yFsmVsMh5HKtGJjicgKSvBScx8xf/view?usp=drive_link

### Agenda

* Community activities
  * Summary of last week DCAT-AP generic plugin https://github.com/geonetwork/core-geonetwork/wiki/GeoNetwork-DCAT-Code-Sprint-17-19-September-2024 (Francois - 2min)
  * Move to discourse status https://discourse.osgeo.org/ (Jody - 2min)
* Next releases https://github.com/geonetwork/core-geonetwork/milestones (Jose and Francois - 2min)
* GeoNetwork 5 (Jody and Francois - 15min)
  * idea https://github.com/geonetwork/core-geonetwork/wiki/GeoNetwork-5-evolution-roadmap-codesprint-July-2024
  * project dashboard proposal & repository
* Code sprint next meetings 

## Next meetings

### Daily standup

* When: 24-27 September (9:00-9:15 CEST)
* Meeting link: https://meet.google.com/pud-qcfx-qoe
* Minutes in the wiki

### Front end design meeting

* Participants: Robert Jan, Michel, Sander, Jose, Géry, Rosa, Francois, ?
* When: Tuesday 10h-12h CEST
* Meeting link: https://meet.google.com/pud-qcfx-qoe
* Agenda: Datahub, Usage project, New design presentation, Accessibility


### GeoNetwork helm charts session

* Participants: Juan, Joachim, Emilien?, Jeroen, Francois, Jorge
* When: Wednesday 14h30
* Meeting link: https://meet.google.com/pud-qcfx-qoe
* Agenda: 
  * Kubernetes deployment on Azure (Joachim)
  * Kubernetes deployment at EEA with Rancher (Juan)
  * Kubernetes deployment at ISRIC/WUR with Harbour and ArgoCD (Jorge)


### GN 5 technical meeting

* Participants: Jose, David, Jody, Juan, Francois, Florent, Olivia, ?
* When: Wednesday 17h
* Meeting link: https://meet.google.com/pud-qcfx-qoe
* Agenda: OGC API, Security, Spring batch & processes, Scaling ...
* Video: https://drive.google.com/file/d/1VseGJ0WrvoELRqOTj7dhxy63g5Zx4_Uj/view?usp=sharing



### PR review meeting

* Participants: Jose, Francois, Michel
* When: Monday 14h CEST
* Agenda: 
  * PR review https://github.com/geonetwork/core-geonetwork/pulls (Jose and Francois - Next week)
  * Important pull requests for PSC vote

### PSC meeting

* When: Thursday 16h CEST
* Discussion:
  * Elasticsearch version and branches https://github.com/geonetwork/core-geonetwork/pull/8337 (Francois)
* Call for vote:
  * DCAT export https://github.com/geonetwork/core-geonetwork/pull/7600
  * OpenDataSoft harvesting improvements https://github.com/geonetwork/core-geonetwork/pull/8362
  * Database harvester https://github.com/geonetwork/core-geonetwork/pull/8247
  * Multiple DOI server support https://github.com/geonetwork/core-geonetwork/pull/8098
  * Audit user changes https://github.com/geonetwork/core-geonetwork/pull/8137


### OGCAPI

* When:  Thursday after PMC meeting - 17:00 EU
* Meeting link: https://meet.google.com/pud-qcfx-qoe
* David would like to talk about some work in OGCAPI-Records (microservice project). 
   * Adding some more OGCAPI defined objects to JSON (i.e. `catalog.yaml`)
   * cf https://github.com/geonetwork/geonetwork-microservices/pull/115
   * Also, a trivial Angular front end backed by the JSON
   * David hopes to have a demo ready tuesday (canada) evening (ie wed morning EU)
   * David will post details on the gitter and hope to have a meeting 


## Actions



### GeoNetwork 5 evolution roadmap

* Proposal 
  * https://github.com/geonetwork/core-geonetwork/wiki/GeoNetwork-5-evolution-roadmap-codesprint-July-2024
  * Dedicated project roadmap 
  * Status of what has been experimented
  * Repository

* Design
* Security layer - How to forward authentication to GeoNetwork 4?
* Tasks and batch operations - EEA Use case: data ingestion and analysis for facilitating metadata authoring (Jose and Francois)
* Scaling 
  * https://github.com/geonetwork/docker-geonetwork/tree/main/4.4.5#clustering-experimental
  * How to overcome GeoNetwork 4 limitations?
* Frontend
  * Design
  * GeoNetwork web components (Gery and Francois)
* Future of https://github.com/geonetwork/geonetwork-microservices/ (and in particular OGC API Records)
* idea: Query API (to avoid hard relationship with Elasticsearch)

### Ongoing work

* New metadata editor
* OGCAPI Records microservice
* CITE Certification
* ...
