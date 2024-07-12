# When & Where?
* 22 to 24 July
* The sprint will be online

# Participants

* Jose
* Francois
* Juan
* Jody
* Jeroen

# Sponsors

* [Geocat](https://www.geocat.net/)
* titellus

# Agenda

GeoNetwork 4 is facing challenges due to maintenance of some of the core libraries. 

On the server side, Spring 5 is maintained until the end 2024 and supports up to Java 11. To add support for Java 17+, a migration to Spring 6 has to be planned. As a consequence, this also requires updating all core libraries like Saxon, Hibernate, WRO4J, Sesame …

This is a proposal to draw a global roadmap to design GeoNetwork 5. 

Main goal of this sprint is to finalize a first draft proposal and investigate some of the technical issues to cope with.

Proposed draft agenda:
* proposal review & feature migration strategy 
* project setup review (pom, license, formatting, checkstyle)
* authentication (how to share auth between the 2 apps?)
* test (how to start GeoNetwork and Elasticsearch for test? testcontainer, mock)
* project packages (modulith or not)
* schema & schema plugins (how to move this? formatters, xslt, ...)
* tasks orchestrator (what to use?)


# Related work
  
* https://github.com/geonetwork/core-geonetwork/wiki/Geonetwork-on-Spring-6-codesprint-June-2023
* https://github.com/geonetwork/geonetwork-microservices/
* https://github.com/geonetwork/geonetwork-remoteharvester
